# Timed Challenge for Brightspace

A timed challenge page that sits inside a Brightspace unit and submits to a normal Brightspace assignment.

- **Students** open the page, press Start, type answers, paste a screenshot and press Submit before time runs out.
- **Brightspace** knows who they are, stores the work and emails a receipt.
- **Tutors** mark in the assignment as usual.

There is nothing to install or host. You need edit access to a Brightspace course.

**Steps:** [1. Choose your names](#step-1-choose-your-names) | [2. Create the assignment](#step-2-create-the-assignment) | [3. Create the page](#step-3-create-the-page) | [4. Fill in your details](#step-4-fill-in-your-details) | [5. Link the assignment](#step-5-add-the-assignment-to-the-unit) | [6. Test](#step-6-test-it) | [Change the design](#optional-change-the-design-with-an-ai-app) | [Fix a problem](#fix-a-problem)

Anything in `[SQUARE BRACKETS]` is for you to replace. To copy from a grey box, point at it and click the copy icon at its top right.

## Step 1: Choose your names

Pick two names that suit your module, and note them down.

| Placeholder | What it is | Example |
|---|---|---|
| `[CHALLENGE TITLE]` | What students see on the challenge page | Week 3 Timed Challenge |
| `[ASSIGNMENT NAME]` | The Brightspace assignment that receives their work. You, your tutors and your students all see this name | Week 3 Timed Challenge - Submission |

## Step 2: Create the assignment

1. In your course, go to **Assessment > Assignments** and create a new assignment.
2. Name it with your `[ASSIGNMENT NAME]`.
3. Copy this in as the instructions, and put in your challenge title:

   ```text
   This page shows the work you have submitted. Do not upload anything here. To do the challenge, open [CHALLENGE TITLE] in this unit.
   ```

4. Choose file submission, with no limit on the number of files or the file types. Keep all submissions.
5. Set the marks, for example out of 10.
6. Make it **visible** and save. If it is hidden, students cannot submit.

## Step 3: Create the page

1. Open [timed-challenge-starter.html](timed-challenge-starter.html) and click **Copy raw file**, the copy icon above the code.
2. In Brightspace, go to **Content** and open or create a unit.
3. Choose **Create New** and add a page. Title it with your `[CHALLENGE TITLE]`.
4. In the editor toolbar, click **Source Code**, the `</>` button.
5. Click in the box, press **Ctrl + A**, then **Ctrl + V** to replace everything with the code. Leave the box open for Step 4.

## Step 4: Fill in your details

Scroll to the top of the box. Change only this block, replacing everything in square brackets, including the brackets:

```js
const CHALLENGE = {
title: "[CHALLENGE TITLE]",
intro: "Read each step, type your answers, paste your screenshot, then submit.",
minutes: 15,
lockAtZero: true,
/* Must be exactly the same as the name of your Brightspace assignment, in the same course. */
assignment: "[ASSIGNMENT NAME]",
steps: [
{ type: "text", title: "Read and answer", text: "[INSTRUCTIONS FOR STEP 1]", ask: "Your answer" },
{ type: "image", title: "Show your work", text: "[INSTRUCTIONS FOR STEP 2]", ask: "Your screenshot" },
{ type: "text", title: "Explain your thinking", text: "[QUESTION FOR STEP 3]", ask: "Your explanation" }
]
};
```

For example, the two names would become:

```js
title: "Week 3 Timed Challenge",
```

```js
assignment: "Week 3 Timed Challenge - Submission",
```

**The assignment name must be exactly the same in both places.** Copy it from Brightspace rather than retyping it. This is how the page knows where to send the work.

| Setting | What it does |
|---|---|
| `title`, `intro` | The heading and the line under it |
| `minutes` | The time limit |
| `lockAtZero` | `true` locks the answers when time runs out. `false` lets students carry on and shows the extra time |
| `assignment` | Your `[ASSIGNMENT NAME]` from Step 1 |
| `steps` | One line per step. `"text"` is a typed answer, `"image"` is a screenshot. You can change the step titles too |

To add a step, copy one of these lines into the list. Every step except the last ends with a comma.

```js
{ type: "text", title: "[STEP TITLE]", text: "[INSTRUCTIONS]", ask: "Your answer" },
```

```js
{ type: "image", title: "[STEP TITLE]", text: "[INSTRUCTIONS]", ask: "Your screenshot" },
```

Keep the quotation marks. To use a double quote inside your wording, type `\"`. Typed answers are limited to 1,500 characters each.

When you are done, click **Save** in the box, then **Save and Close**. Make the page visible.

The editor shows only "Loading the challenge". That is normal. The challenge appears when you view the page.

## Step 5: Add the assignment to the unit

In the same unit, choose **Add Existing** and add the assignment under the page. Students can then check what they sent.

## Step 6: Test it

1. Click your name at the top right and choose **View as Student**. Staff accounts cannot submit.
2. Open the page, do the challenge and submit. You should see "Submitted" and get a receipt email.
3. Click your name again and leave the student view.
4. Open the assignment and look in the **Submissions** tab. Your test appears there, not under Users.
5. Before a live class, test once with a real student account.

Each submission should contain:

- The typed answers and time used, under Comments
- A PDF answer sheet named with the student's name and time, such as `TAN WEI - 12m 05s - answer sheet.pdf`
- The screenshot as a JPG

## Optional: Change the design with an AI app

1. Give the AI app the code from [timed-challenge-starter.html](timed-challenge-starter.html).
2. Copy in this prompt and fill in the last line:

   ```text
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

3. Check the app's preview. It should say "Preview only", because it is not in Brightspace yet.
4. Copy the complete file it gives you and paste it in as in Step 3. Check your names are still in the settings block.
5. Do Step 6 again. The preview cannot show whether Submit still works.

The PDF has its own colours, so ask for those separately if they should match. Do not paste student work or passwords into the AI app.

## Good to know

- **More than one challenge:** make a separate assignment and page for each, each with its own assignment name.
- **Copying to another course:** copy both the page and the assignment. The page finds the course by itself.
- **Renaming the assignment:** change the `assignment` line to match, or Submit stops working.
- **Marking by class:** set up classes as groups or sections, then filter by them in the assignment.
- **The timer:** it runs in the student's browser, and a student can start again. It suits practice, not secure graded tests.
- **Shared computers:** answers stay in that browser until the student chooses **Start again** after submitting.
- **Real questions:** this repo is public. Put them in Brightspace, not here.

## Fix a problem

| What you see | What to do |
|---|---|
| "No assignment named ... is open to you in this course" | Make the assignment visible, and check its name is exactly the same as the `assignment` line. If the message shows `[ASSIGNMENT NAME]`, you have not filled it in yet |
| "Brightspace did not accept this from your login" | You are signed in as staff. Use View as Student |
| "Preview only" | Open the page inside Brightspace |
| The page stays on "Loading the challenge" | A quotation mark or comma is missing in the settings block |

## Files

| File | Use |
|---|---|
| [timed-challenge-starter.html](timed-challenge-starter.html) | The code to copy into Brightspace |
| [demo-challenge.html](demo-challenge.html) | Demo version with a "skip ahead" button. Do not use it with students |

The demo version was tested in a Brightspace sandbox using View as Student. The starter was tested against a simulated Brightspace, so do Step 6 before using it.
