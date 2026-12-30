# Timed Challenge for Brightspace

Give students a timed activity on a page you design, and receive their work in a normal Brightspace assignment. Use it for a single challenge, or for a series of lessons that each end with an exit ticket.

1. **[Set up the assignment](#step-1-set-up-the-assignment)** that will receive the work.
2. **[Design your page](#step-2-design-your-page)** with an AI app, starting from the code in this repo.
3. **[Deploy it](#step-3-deploy-it-to-brightspace)** by pasting the code into a Brightspace page.
4. **[Test it](#step-4-test-it)** as a student.
5. **[Let students look back](#step-5-let-students-look-back-optional)** at everything they submitted. This is optional, and useful when they need earlier work for a later reflection.

You need edit access to your Brightspace course. There is nothing to install or host.

**Want something other than a timed challenge?** Go to **[Build your own learning app](build-your-own-app.md)**. It shows how to make an interactive app or game for Brightspace, or adapt one you already have. Students' answers, files, actions and scores go to an assignment, and a recap page shows how the class did.

## Step 1: Set up the assignment

1. In your course, go to **Assessment > Assignments** and create a new assignment.
2. Give it any name that suits your module, for example `Week 3 Timed Challenge - Submission`. **Note the exact name.** You need it in Step 2.
3. Choose file submission, with no limit on the number of files or the file types.
4. Set the marks, or leave the score blank if the work is not graded, such as an exit ticket.
5. Make it **visible** and save. Students cannot submit to a hidden assignment.

**Running a series?** Make one assignment and one page for each activity. Clear, matching names help, such as `Activity 1 - Exit Ticket` and `Activity 2 - Exit Ticket`.

## Step 2: Design your page

1. Open [timed-challenge-starter.html](timed-challenge-starter.html) and click **Download raw file**, the download icon above the code.
2. Attach that file to the AI app of your choice. Attach your own workbook, slides or questions too, if you have them.
3. Copy in this prompt and replace everything in `[SQUARE BRACKETS]`:

   ```text
   The attached HTML file is a timed challenge page that runs inside Brightspace. Adapt it for my class.

   My details:
   - Challenge title: [CHALLENGE TITLE]
   - Brightspace assignment name, copied exactly: [ASSIGNMENT NAME]
   - Time limit in minutes: [MINUTES]
   - Steps: [LIST YOUR STEPS, OR SAY "USE MY ATTACHED WORKBOOK". SAY WHICH STEPS NEED A TYPED ANSWER AND WHICH NEED A SCREENSHOT]
   - When time runs out: [LOCK THE ANSWERS, OR LET STUDENTS CARRY ON]
   - Look and feel: [DESCRIBE THE COLOURS, STYLE AND MOOD, OR SAY "KEEP THE CURRENT DESIGN"]

   Rules:
   - Put my title, assignment name, minutes, time rule (lockAtZero) and steps in the CHALLENGE block at the top. Keep its format. Each step is type "text" or "image".
   - Use my own wording for questions and instructions. Do not add or drop any without telling me.
   - Every step in the CHALLENGE block is submitted, so include only the work tutors should receive.
   - Keep it as one HTML file with all CSS and JavaScript inside. No React, build tools, external libraries, fonts or image links.
   - Do not change what these functions do: connect(), send(), submit(), sheet(), take(), tick(). They link to Brightspace, submit the work, make the PDF, handle screenshots and run the timer.
   - Keep all existing element ids and data- attributes, because the code depends on them.
   - Do not add a login, a database, or name and class fields. Brightspace already knows who the student is.
   - Keep it usable on phones and with a keyboard, with readable colour contrast.
   - Give me the complete HTML file, not just the changed parts.
   ```

4. Preview it and ask for changes until you like it. It should say "Preview only", because it is not in Brightspace yet.
5. Copy the complete code.

<details>
<summary>Prefer to edit the code yourself?</summary>

Change only this block at the top of the file:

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

- `lockAtZero`: `true` locks the answers when time runs out. `false` lets students carry on and shows the extra time.
- `steps`: one line per step. `"text"` is a typed answer, `"image"` is a screenshot. Every step except the last ends with a comma.
- Keep the quotation marks. To use a double quote inside your wording, type `\"`.

</details>

## Step 3: Deploy it to Brightspace

1. Go to **Content** and open or create a unit.
2. Choose **Create New** and add a page. Give it your challenge title.
3. In the editor toolbar, click **Source Code**, the `</>` button.
4. Click in the box, press **Ctrl + A**, then **Ctrl + V** to replace everything with your code.
5. Click **Save** in the box, then **Save and Close**.
6. Make the page visible.

The editor shows only "Loading the challenge". That is normal. The challenge appears when you view the page.

To change the design later, edit the page and paste in the new code the same way.

## Step 4: Test it

1. Click your name at the top right and choose **View as Student**. Staff accounts cannot submit.
2. Open the page, do the challenge and submit. You should see "Submitted" and get a receipt email.
3. Click your name again and leave the student view.
4. Open your assignment and look in the **Submissions** tab. You should see:
   - The typed answers and time used, under Comments
   - A PDF answer sheet named with the student's name and time, such as `TAN WEI - 12m 05s - answer sheet.pdf`
   - Each screenshot as its own JPG, so it can be reused later
5. Before a live class, test once with a real student account.

Repeat this test whenever you change the code.

## Step 5: Let students look back (optional)

This page shows each student their own submitted answers and images from all your activities. They can copy or download each image for a later reflection or assignment.

1. Open [my-exit-tickets.html](my-exit-tickets.html) and click **Download raw file**. Open the file in a text editor such as Notepad.
2. Change only this block at the top. Use one line per activity, and leave `assignment` as `""` until that activity is ready:

   ```js
   const PAGE = {
   title: "My exit tickets",
   help: "Use your answers and images here for your reflection.",
   activities: [
   { title: "[ACTIVITY 1 TITLE]", assignment: "[ACTIVITY 1 ASSIGNMENT NAME]" },
   { title: "[ACTIVITY 2 TITLE]", assignment: "" },
   { title: "[ACTIVITY 3 TITLE]", assignment: "" }
   ]
   };
   ```

3. Paste the complete code into a new page in the same course, as in [Step 3](#step-3-deploy-it-to-brightspace).
4. Choose **View as Student** and check that your test submission from Step 4 appears.

Students see only their own work. If they submitted more than once, they see the latest and can switch to earlier ones.

## Good to know

- **Another activity:** repeat Steps 1 to 4 with a new assignment name, then add a line to the page from Step 5.
- **Renaming the assignment:** change the name in the code too, or Submit stops working.
- **Marking by class:** set up classes as groups or sections, then filter by them in the assignment.
- **The timer:** it runs in the student's browser, and a student can start again. It suits practice, not secure graded tests.
- **Shared computers:** answers stay in that browser until the student chooses **Start again** after submitting.
- **Privacy:** do not give the AI app student work or passwords, and do not put real questions in this public repo.

## Fix a problem

| What you see | What to do |
|---|---|
| "No assignment named ... is open to you in this course" | Make the assignment visible, and check the name in the code is exactly the same |
| "Brightspace did not accept this from your login" | You are signed in as staff. Use View as Student |
| "Preview only" | Open the page inside Brightspace |
| The page stays on "Loading the challenge" | The code has a mistake. Ask the AI app to fix it, or start again from the original file |
| An activity shows "Not open yet" on My exit tickets | Make its assignment visible, and check the name in the code is exactly the same |
| Submit stopped working after a redesign | The AI app changed the Brightspace link. Start again from the original file with the same prompt |

## Files

| File | Use |
|---|---|
| [timed-challenge-starter.html](timed-challenge-starter.html) | The source to design from |
| [my-exit-tickets.html](my-exit-tickets.html) | The page where students see their own submitted work |
| [demo-challenge.html](demo-challenge.html) | Demo version with a "skip ahead" button. Do not use it with students |
| [build-your-own-app.md](build-your-own-app.md) | The guide for any other app or game |
| [app-starter.html](app-starter.html) | The source for your own app |
| [app-recap.html](app-recap.html) | The recap and class view for your own app |

The demo version and My exit tickets were tested in a Brightspace sandbox using View as Student. The files for this page that have placeholders were tested against a simulated Brightspace, so do Step 4 before using them. The app guide has its own test notes.
