# A job that can't destroy its own source

[Back to the Immigration Compliance Platform](../README.md)

## Context

The frontend's page scripts are minified for production. An existing script did this:

1. Copy `page.js` to `page-max.js`, as the readable backup.
2. Minify `page.js` in place.

The request was to run it **every hour** as a scheduled job.

## The catch

Run once, that's fine. Run twice, and on the second run `page.js` is *already minified*, so step 1 copies minified code over `page-max.js`. **The readable source is gone.** On an hourly schedule, that happens within an hour of every upload.

## What I built instead

The minify job remembers what it wrote last time, so it can tell three situations apart:

| Situation | What happens |
|---|---|
| A readable `page.js` was uploaded | It's kept as `page-max.js`, then replaced with the minified version |
| `page.js` hasn't changed since the job wrote it | Left alone |
| `page.js` is *already minified* (by the old script, or uploaded by mistake) | Neither file is touched |

**Spotting "already minified" reliably took two attempts.** My first check looked for very long lines. In testing it let an already-minified file through, because this minifier keeps line breaks. It overwrote the backup, which is exactly the failure I was guarding against.

The final check combines two tests:
- Is the file *exactly* the minified form of its backup?
- For larger files: does minifying it again barely shrink it?

**Other safeguards:**
- **Atomic writes.** Files are written to a temporary file and swapped in, so a page never loads a half-written script.
- **Fail safe.** If minifying fails, both files are left as they were and the job's log says why.
- **Clear setup errors.** If the library or a folder is missing, the job says exactly which path it expected.

## Testing

I tested four consecutive runs:
1. First run after the old script.
2. Nothing changed.
3. A minified file uploaded by mistake.
4. An edited readable file uploaded.

The backup held its readable source every time.

## What this shows

Asking "what happens on the *second* run?", and letting a test that fails change the design.
