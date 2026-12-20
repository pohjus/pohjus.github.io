# NN00GC31-3005 Introduction to Programming: Java

This course introduces **programming fundamentals using Java**.
You will learn variables, control structures, methods, arrays, and object-oriented programming.
No prior programming experience is required.

The course consists of eight (8) assignments with automated tests and video notes.
Each assignment builds on the previous one.

## Contents

- [Prerequisites](#prerequisites)
- [Assignments](#assignments)
- [Course Requirements](#course-requirements)
  - [Handwritten Video Notes](#handwritten-video-notes)
  - [Required Notes per Assignment](#required-notes-per-assignment)
  - [Assignment Submission](#assignment-submission)
  - [Deadlines](#deadlines)
- [Testing Assignments](#testing-assignments)
  - [Step-by-step](#step-by-step)
  - [Checking Your Grade Before Submitting](#checking-your-grade-before-submitting)
- [Grading](#grading)
- [Tools](#tools)
- [AI Policy](#ai-policy)
  - [Allowed Uses](#allowed-uses)
  - [Prohibited Uses](#prohibited-uses)
  - [Disabling AI Features](#disabling-ai-features)
  - [Why This Matters](#why-this-matters)
  - [Privacy Notice](#privacy-notice)
  - [Course Guideline](#course-guideline)
- [License](#license)

## Prerequisites

- Basic computer skills are expected.
- [Command line usage](https://tkt-lapio.github.io/en/) is especially beneficial, as all exercises are compiled and run from the terminal.
- Windows users: [A Beginner's Guide to the Windows Command Prompt](https://cmd.speedytuna.com).
- See the [Command Line Basics](CLI.md) guide for a quick introduction.

## Assignments

| Topics                                              | Assignment                     | Points  |
| --------------------------------------------------- | ------------------------------ | ------- |
| Variables, input/output, if statements, while loops | [Assignment 01](assignment01/) | 31      |
| Boolean algebra, control structures, switch         | [Assignment 02](assignment02/) | 38      |
| Strings                                             | [Assignment 03](assignment03/) | 26      |
| Arrays and Exceptions                               | [Assignment 04](assignment04/) | 37      |
| Methods                                             | [Assignment 05](assignment05/) | 48      |
| 2D arrays and Recap                                 | [Assignment 06](assignment06/) | 33      |
| Object Oriented Programming - part 1                | [Assignment 07](assignment07/) | 40      |
| Object Oriented Programming - part 2                | [Assignment 08](assignment08/) | 29      |
| **Total**                                           |                                | **282** |

## Course Requirements

1. Watch videos and submit handwritten notes (minimum 70%).
2. Complete assignments (minimum 70%).

The course is graded pass/fail.

### Handwritten Video Notes

- Each assignment includes links to short YouTube videos - write handwritten notes about these.
- Handwritten notes must be written by hand: pen and paper, or a tablet with a stylus. Handwriting must be clearly visible. Typed notes are not accepted.
- Must include main topics from the video.
- Submit as PDFs with images of handwritten notes.
- File format: `notes/video01.pdf`, `notes/video02.pdf`, etc. Place all video note PDFs in a `notes/` subfolder inside the assignment folder.
- Language: Finnish or English.
- Incorrect filenames result in automatic rejection.
- Submit video notes inside your course zip, in each assignment's `notes/` folder.

### Required Notes per Assignment

| Assignment    | Count  | Files                                     |
| ------------- | ------ | ----------------------------------------- |
| Assignment 01 | 6      | `notes/video01.pdf` – `notes/video06.pdf` |
| Assignment 02 | 7      | `notes/video01.pdf` – `notes/video07.pdf` |
| Assignment 03 | 3      | `notes/video01.pdf` – `notes/video03.pdf` |
| Assignment 04 | 5      | `notes/video01.pdf` – `notes/video05.pdf` |
| Assignment 05 | 3      | `notes/video01.pdf` – `notes/video03.pdf` |
| Assignment 06 | 1      | `notes/video01.pdf`                       |
| Assignment 07 | 5      | `notes/video01.pdf` – `notes/video05.pdf` |
| Assignment 08 | 5      | `notes/video01.pdf` – `notes/video05.pdf` |
| **Total**     | **35** |                                           |

### Assignment Submission

Submit **one zip file for the whole course** to Moodle.
The zip contains all your assignment folders, with both the exercise source files and the video note PDFs.

- Zip filename: `studentnumber.zip` (e.g. `12345.zip`)
- The zip must contain the assignment folders `assignment01/` to `assignment08/` directly at its root.
- Leave out folders for assignments you have not done; they count as 0 points.

The [submission guide](SUBMIT.md) shows how to create the zip, gives an example of the folder structure, and lists common mistakes and how to fix a wrong submission.

### Deadlines

- Course period: `2027-01-11` to `2027-12-01`
- **Recommendation:** if you are taking Object Oriented Programming at TAMK in spring 2027, you are strongly encouraged to complete this course before week 9 (by `2027-02-28`).
- **Deadline:** `2027-12-01` for all assignments and notes.
- Late submissions are **not accepted**.

## Testing Assignments

Each exercise has a `Test.java` file that checks your solution.
Keep `Test.java` in the same folder as your own source files.

### Step-by-step

1. Write your solution in the correct exercise folder.
2. Make sure `Test.java` is in the same folder as your solution files.
3. Open a terminal and navigate to that exercise folder.

**Windows (Command Prompt):**

```bash
cd C:\Users\YourName\path\to\assignment01\01
```

**macOS / Linux (Terminal):**

```bash
cd /Users/YourName/path/to/assignment01/01
```

4. Verify that your files are in the folder.

**Windows:**

```bash
dir
```

**macOS / Linux:**

```bash
ls
```

5. Run the test.

For most exercises:

```bash
java Test.java
```

If the exercise contains multiple `.java` files, compile first:

```bash
javac *.java
java Test
```

6. Check the output.
   Each test prints `PASS` or `FAIL` for each check, followed by a summary
   line.

Example:

```text
  PASS: output contains 'Hello World!'
Exercise 02: 1/1 passed
```

### Checking Your Grade Before Submitting

Before you submit, you can check your course zip with `Grade.java`.
It runs the same tests that are used for grading, counts your video notes and shows whether you pass the course.
Everything runs on your own computer; your files are not sent anywhere.
The [Grade.java guide](GRADE.md) explains how to download and run it, how to read its output and what each warning means.

## Grading

Each test equals 1 point.

- The course is graded pass/fail.
- To pass, you need **at least 70%** of total assignment points and **at least 70%** of video notes.
- There is no exam.

## Tools

You need Java (Eclipse Temurin 25) and a plain text editor.
The [setup guide](SETUP.md) shows how to install Java on Windows, macOS and Linux, and which editors to use.

## AI Policy

It is strictly **forbidden** to use AI tools to complete exercises directly.

### Allowed Uses

- Explaining concepts.
- Requesting simple study examples.
- Clarifying theory and terminology.

### Prohibited Uses

- Asking AI to complete or solve assignment tasks.
- Copying AI-generated code into submissions.

If you want to use AI as a learning aid, use [ChatGPT Study Mode](https://chatgpt.com/en-us/features/study-mode), which is designed to guide you through problems without giving you the answer directly.

To turn it on:

1. Open [ChatGPT](https://chatgpt.com/) and start a new chat.
2. Click the **+** button next to the message box.
3. Choose **Study and learn** (it may be under **More**).
4. A **Study** label appears in the message box; ask your question as usual.

Study Mode is not a guarantee: it can still give you answers directly.
Use it wisely and do the thinking yourself.

### Disabling AI Features

Many modern editors include built-in AI assistants or autocomplete powered by AI (e.g., GitHub Copilot in VS Code, AI Assistant in IntelliJ, Zed's AI features). **You must disable all AI-powered code suggestions and completions** before working on exercises.

- **Zed**: Go to `Settings` and disable AI-related features (Assistant, inline completions).
- **VS Code**: Uninstall or disable the GitHub Copilot extension. Go to Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`), search for "Copilot", and disable it.

Example of Zed settings:

![](./zed.png)

### Why This Matters

In the future, much of programming work will involve reading, reviewing, and validating code generated by AI. However, if you do not understand the basics, you cannot effectively validate whether AI-generated code is correct, handles edge cases, or solves the right problem. The only reliable way to build that foundation is by writing code manually.

All submitted assignments are run through a plagiarism detection tool that also checks for AI-generated code.

![](./ai.png)

### Privacy Notice

Never share your student ID, email, credentials, or confidential information on external AI platforms (ChatGPT, Claude, etc.).

### Course Guideline

Follow [Arene AI Traffic Light Model](https://sites.tuni.fi/vinkkipankki/tekoaly/liikennevalomalli-nain-ohjeistat-opiskelijoita-tekoalyn-kaytossa/) "Yellow Rule": "The use of AI is allowed, but it must be disclosed."

## License

> Copyright (c) 2027. All rights reserved.
>
> Permission is granted to use, copy, and share this material for non-commercial educational purposes, provided that:
>
> 1. Attribution is given to the original author.
> 2. Modified versions are shared under the same terms.
> 3. The material is **not** used, in whole or in part, to **train, fine-tune, or otherwise feed into any generative AI or machine learning system**.
>
> Commercial use requires written permission from the author.
