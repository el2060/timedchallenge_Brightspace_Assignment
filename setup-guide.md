# Timed Challenge in Brightspace: setup guide

## The idea

A custom web page is the front end. A normal Brightspace assignment is the back end.

1. The student opens the page in a unit. Brightspace already knows who they are.
2. They press Start, and the countdown runs while they type answers and paste a screenshot.
3. Submit sends the work to the assignment, using the student's own Brightspace login.
4. Brightspace emails a receipt. Tutors mark in the assignment as usual.

Each submission contains the typed answers and time used (in Comments), a PDF answer sheet named with the student's name and time, and the screenshot.

## You need

- Edit access to the Brightspace course
- The file `timed-challenge-starter.html`

## Steps

### 1. Create the assignment
1. Go to Assessment > Assignments and create a new assignment.
2. Name it `Timed Challenge 1 - Check your submission`.
3. Use file submission, with no limit on the number of files or the file types. Keep all submissions.
4. Set the marks, for example out of 10.
5. Add these instructions: "This page shows the work you have submitted. Do not upload anything here. To do the challenge, open Timed Challenge 1 in this unit."
6. Make it visible and save. If it is hidden, students cannot submit.

### 2. Edit the code
Open `timed-challenge-starter.html` in Notepad. Change only the block at the top marked "EDIT THIS PART ONLY":

| Setting | What it does |
|---|---|
| `title`, `intro` | The heading and the line under it |
| `minutes` | The time limit |
| `lockAtZero` | `true` locks the answers when time runs out. `false` lets students carry on and shows the extra time |
| `assignment` | Must match the assignment name from step 1 exactly |
| `steps` | One line per step. `type` is `"text"` for a typed answer or `"image"` for a screenshot |

Keep the quotation marks and commas. If your wording contains a double quote, type `\"` instead of `"`. Typed answers are limited to 1,500 characters each.

### 2b. Optional: change the design with an AI app
1. Upload `timed-challenge-starter.html` to the AI coding app, or paste in all of its code.
2. Paste the prompt below and fill in the last line.
3. Try the result in the app's preview. It should say "Preview only", because it is not in Brightspace yet.
4. Ask for the complete HTML file, and carry on with step 3.
5. Do the full test in step 5 again after every redesign. The preview cannot show whether Submit still works.

Prompt:

```
This is a timed challenge page that runs inside Brightspace. Change the design only.

Rules:
- Keep it as one HTML file with all CSS and JavaScript inside. No React, build tools, external libraries, fonts or image links.
- Keep the CHALLENGE settings block at the top, in the same format.
- Do not change what these functions do: connect(), send(), submit(), sheet(), take(), tick(). They link to Brightspace, submit the work, make the PDF, handle screenshots and run the timer.
- Keep all existing element ids and data- attributes, because the code depends on them.
- Do not add a login, a database, or name and class fields.
- Keep it usable on phones and with a keyboard, with readable colour contrast.
- Give me the complete file, not just the changed parts.

Design changes I want: [describe the look, colours and mood]
```

The colours are at the top of the `<style>` section. The PDF has its own colours inside `sheet()`, so ask for those separately if they should match. Do not paste student work or passwords into the AI app.

### 3. Create the page
1. In Content, open or create a unit, then choose Create New and add a page.
2. Title it `Timed Challenge 1`.
3. In the editor toolbar, open Source Code, the `</>` button.
4. Select everything in the box, delete it, and paste in the whole code file.
5. Save the box, then choose Save and Close. Make the page visible.

The editor shows only "Loading the challenge". That is normal. The challenge appears when you view the page.

### 4. Add the assignment to the same unit
Use Add Existing to add the assignment under the page, so students can check what they sent.

### 5. Test it
1. Click your name at the top right and choose View as Student. Staff accounts cannot submit.
2. Do the challenge and submit. You should see "Submitted" and get a receipt email.
3. Leave the student view, open the assignment and check the Submissions tab. Staff tests appear there, not under Users.
4. Before the real run, test once with a real student account.

## Good to know

- **Several challenges:** make one assignment and one page for each, each with its own assignment name.
- **Copying to another course:** copy both the page and the assignment. The page finds the course by itself.
- **Renaming the assignment:** change the `assignment` line in the page to match, or Submit stops working.
- **Marking by class:** set up classes as groups or sections, then filter by them in the assignment.
- **Timer:** it runs in the student's browser, and a student can start again. This is fine for practice, but not secure enough for a graded test.
- **Saved answers:** these stay in the browser on that computer until the student chooses Start again. On shared computers, students should do that after submitting.

## If something goes wrong

| Message | Fix |
|---|---|
| "The assignment for this challenge is not open to you yet" | The assignment is hidden, or its name does not match the `assignment` line |
| "Brightspace did not accept this from your login" | You are signed in as staff. Use View as Student |
| "Preview only" | The page was opened outside Brightspace |
| Page stays on "Loading the challenge" | A quotation mark or comma is missing in the settings block |
