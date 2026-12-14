# Python Foundations

A first course in Python for complete beginners, for the KGPractica desktop app.

| Module | Topics | Project |
|---|---|---|
| 1. Python basics | variables and data types, input and output, if / elif / else, for and while loops, functions; going further: break and continue, virtual environments and pip | Grade calculator |
| 2. Data structures | list, tuple, set and dict: creating, indexing, methods, looping, choosing; going further: slicing, comprehensions, strings as sequences | Student marks manager |
| 3. OOP I: classes and objects | class vs object, `__init__` and `self`, attributes and methods, `__str__`; going further: class attributes and properties | A `Student` class built from records |
| 4. OOP II: inheritance | inheritance, overriding, `super()`, polymorphism; going further: abstract classes with `abc`, composition | `Person`, `Student` and `Faculty` |

Each module is played as a row of **levels**: a short Learn card, sometimes a story, then one task (a question, predict-the-output, fill-in, debugging, or coding with automatic tests). The checkpoint opens when every level is done, and the full lesson stays readable as reference. All Python runs inside the app; learners do not need to install Python.

**Outcome.** Write, run and explain your own Class Report program in Python. The course lists 11 skills ("I can …"). A skill counts as **Can do** when the checkpoint of every module that teaches it is passed.

**Guided project: Class Report.** One program, built in four steps, one per module, in `main.py`, `student.py` and `person.py`. Finishing every step is required to complete the course.

| Step | Module | Adds |
|---|---|---|
| 1 | Python basics | One student's average and grade |
| 2 | Data structures | The whole class in a dictionary, and the top student |
| 3 | OOP I | A `Student` class in `student.py` |
| 4 | OOP II | `Person` and `Faculty` in `person.py`; the class teacher first |

**Placement test.** Learners who already know some Python can take an optional 13-question test before they start. It opens the modules they already know, but they still need to pass those modules' checkpoints.

Requires KGPractica 0.3.0 or newer. Learners' forks are named `<register number>_pyf01`.

## For learners

Install KGPractica, paste this repository's address on the welcome screen, and choose the latest release.

## For trainers

- Releases are Git tags (`v1.0.0`, `v1.1.0`, …). Publish a new tag to offer learners an update; learners keep their progress.
- Answer keys and test cases are part of this public repository, because the app checks answers offline. A determined learner can read them. Assessments here are for practice and self-checking, not for high-stakes grading.
- Learner submissions arrive in each learner's fork under `submissions/`. This repository must never contain a `submissions/` folder.
