[< Back to course home](README.md)

# Check Your Grade with Grade.java

`Grade.java` checks your course zip on your own computer before you submit it.
It runs the same tests that are used for grading, counts your video notes and shows whether you pass the course.

## What You Need

* Java 25 or newer, check it with `java -version`
* An internet connection
* Your course zip file, for example `12345.zip`

## Step 1: Download Grade.java

Download [Grade.java](Grade.java) and save it in a folder of your choice, for example `java-course`.
If your browser opens the file as text, right click the link and choose "Save link as".

You can also download it in the terminal.

**macOS / Linux (Terminal):**

```bash
curl -O https://pohjus.github.io/johdatus-ohjelmointiin-3cr-2027/Grade.java
```

**Windows (Command Prompt or PowerShell):**

```bash
curl.exe -O https://pohjus.github.io/johdatus-ohjelmointiin-3cr-2027/Grade.java
```

You only need to download it once.
Every time you run it, it fetches the latest checker from the course site, so you always get the newest fixes.

## Step 2: Create Your Zip

Create one zip that contains all your assignment folders, named exactly as you submit it.
Put it in the same folder as `Grade.java`:

```text
java-course/
  Grade.java
  12345.zip
```

Inside the zip, the assignment folders must be at the root:

```text
12345.zip
  assignment01/
  assignment02/
  ...
  assignment08/
```

* Replace `12345` with your own student number.
* Add assignment folders as you finish them; missing ones count as 0 points.
* The structure of each assignment folder is described in [Assignment Submission](README.md#assignment-submission).

## Step 3: Run It

Open a terminal in the `java-course` folder and run:

```bash
java Grade.java 12345.zip
```

Checking all eight assignments can take a few minutes.
For a short reminder of the instructions, run:

```bash
java Grade.java --help
```

## Reading the Output

Each assignment gets its own section:

```text
=== assignment01 ===
  01: 1/1
  02: 1/1
  03: 1/2
        FAIL: output contains 'Hello Jack'
  ...
  Note missing or not a PDF: notes/video06.pdf
  Notes: 5/6
```

* `03: 1/2` means exercise 03 got 1 of its 2 points.
* `FAIL` lines below an exercise tell you which checks failed.
* `Notes: 5/6` means 5 of the 6 required video note PDFs were found.

At the end you see a summary of all assignments:

```text
  Total points: 250/282 (88.7%), minimum 70%
  Total notes:  35/35 (100.0%), minimum 70%
  Result: pass
```

To pass the course you need at least 70% of the points and at least 70% of the video notes.
See [Grading](README.md#grading).

## Warnings and Errors

| Message | What to do |
| ------- | ---------- |
| `Student number in zip name: 12345` | Make sure this is your own student number. |
| `ERROR: wrong zip name` | Rename the zip to `studentnumber.zip`, for example `12345.zip`, and run `Grade.java` again. |
| `Zip not found` | Check the file name and that the zip is in the folder where you run the command. |
| `ERROR: no assignment folders found at the root of the zip` | Zip the `assignment0X` folders themselves, not a folder that contains them. |
| `No folder assignment01/ found in zip` | That assignment is not in your zip yet; it counts as 0 points. |
| `WARNING: remove 01/Test.java from your zip` | Remove all `Test.java` and `.class` files and create the zip again. |
| `wrong case: rename main.java to Main.java` | Rename the file exactly as shown; grading runs on Linux, where file names are case sensitive. |
| `01: 0/1 missing` | The exercise folder is missing from your zip. |
| `a file name has special characters` | Rename files that contain letters such as ä or ö and create the zip again. |
| `FAIL: test timed out` | Your program waits for input forever or never stops; check your loops. |
| `could not download the checker` | Check your internet connection and try again. |

## Good to Know

* Your files are not sent anywhere; everything runs on your own computer.
* The grade is an unofficial estimate; the official results are on the [results page](results.md).
* `Grade.java` only checks that your video notes exist and are PDFs; the teacher still checks that they are handwritten.
* Having problems with Java itself? See the [FAQ](FAQ.md).
