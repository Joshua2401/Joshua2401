# JoshHub Classroom

Exam preparation for standardised tests such as JAMB: timed tests, a study mode and a managed question bank.

<img src="../../assets/classroom-test.png" alt="A timed physics test with a question, four options, a countdown and a question map" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **My role** | Design and build |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules) |
| **Status** | Private, a section of the [JoshHub Platform](../joshhub-platform/README.md) |

## For students

- **Timed tests.** Answer, flag, submit and see results. A test that gets interrupted resumes where it stopped.
- **Study mode.** Practise by topic or by year, in sessions that are saved.
- **Discussion.** React to questions and comment on them.

<img src="../../assets/classroom-study.png" alt="Study mode showing the correct answer, an explanation and student discussion" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

## For the people who run it

- A question bank organised by subject and exam type
- Tools to edit questions, options and explanations, and to save many at once
- Management screens limited to moderators and above

## Decisions

**The server remembers the exam, not the browser.** Answers are saved as the student goes. A dropped connection or a closed tab doesn't cost them the test, which matters where power and internet are unreliable.

**One question bank, two experiences.** Practice gives feedback after each question. A timed test doesn't. Both use the same questions, so content is maintained once.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub Databank](../joshhub-databank/README.md)
