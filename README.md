# studyOS

**Turn lecture slides into notes, quizzes and a clear picture of what you still don't understand.**

studyOS is a study companion for university courses, built on [Claude](https://claude.com). It takes the material you already have, helps you test yourself on it, explains your mistakes and keeps track of your progress.

> This repository presents the project. It contains no source code.
> All screenshots use fictional demo content.

![Home screen](screenshots/home.png)

## The idea

Rereading slides feels like studying, but it rarely shows what you can actually explain. Testing yourself does, yet writing good questions and correcting your own answers takes time most students don't have.

studyOS does that work for you, from your own course, so your time goes into thinking and reviewing.

## The concept

```
Lecture PDF  →  Structured notes  →  Quiz  →  Correction  →  What to review next
                                       ↑                              │
                                       └──────────────────────────────┘
```

- **Your course is the source.** Quizzes are written from your notes, and each correction points back to the pages to reread.
- **Two levels of understanding.** *Concept* checks that you know the material; *Deep dive* checks that you understand it.
- **Feedback over scores.** Written answers are graded criterion by criterion, with partial credit and an explanation of what is missing.
- **Local by design.** The app runs on your own computer and your files stay in your folders. AI features send the content they need to Claude.

## A tour

### Take a quiz

Multiple choice, true/false, numeric and written questions, with hints that don't give the answer away.

![Quiz](screenshots/quiz.png)

### Understand your mistakes

Every option is explained, and a side panel lists what to review.

![Correction](screenshots/correction.png)

Written answers get personal feedback against a clear grading grid.

![Feedback on written answers](screenshots/correction-open.png)

### Jump back to the source

One click opens the lecture slide behind a question.

![Slide viewer](screenshots/slides.png)

### Follow each course

All quizzes, scores and study time in one place.

![Course page](screenshots/course.png)

### See your weak themes

Mastery by theme, across all quizzes of a course.

![Themes](screenshots/themes.png)

### Keep a cheat sheet and notes

Select any text and add it to the course cheat sheet or to your own notes.

![Notes and cheat sheet](screenshots/notes.png)

### Light and dark

![Dark mode](screenshots/home-dark.png)

## Status

A personal project in active development. It is not publicly available yet.

---

© 2026. All rights reserved. The text and screenshots in this repository may not be reused without permission.
