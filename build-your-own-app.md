# Build your own learning app for Brightspace

Make any interactive page you like, such as a game, simulation, quiz or scenario. Run it inside Brightspace and let an ordinary assignment act as its database.

```text
Your app            ->  Assignment                 ->  Recap page
(a content page)        (one entry per send)           (a second content page)
student plays           summary, files, data.csv       student: my answers and feedback
                                                       staff: how the class did
```

There is no server to set up, no login to build and no separate database. Brightspace already knows who each student is.

**You need two files from this repo:**

- [app-starter.html](app-starter.html): a working app with a choice, a slider, a typed answer and a file upload.
- [app-recap.html](app-recap.html): the recap page. It works with any app made from the starter.

**Steps:** [1. Plan](#step-1-plan-it-on-one-page) · [2. Assignment](#step-2-make-the-assignment) · [3. Build](#step-3-build-it-with-an-ai-app) · [4. Add to Brightspace](#step-4-add-it-to-brightspace) · [5. Recap and analytics](#step-5-add-the-recap-and-class-view) · [6. Test](#step-6-test-it)

## What Brightspace accepts

| Works | Does not work |
|---|---|
| One HTML file with its CSS and JavaScript inside. This is the simplest choice | Code that runs on a server, such as Python, PHP or Node |
| SVG drawings, canvas, animation, sound and drag and drop | Your own database |
| Images placed inside the file, or uploaded to the course | Secret keys, such as an AI service key. Anyone can read the page's code |
| React or similar, only if you build it into plain HTML, CSS and JavaScript files first | A project folder that still needs `npm` to run |

## Step 1: Plan it on one page

Answer these before you open an AI app:

1. **Who** is it for, and what should they be able to do afterwards?
2. **What happens?** List three to five short activities.
3. **What does each one teach?** Write one plain sentence for each.
4. **What is a good answer?** Note common mistakes, and what to say about each one.
5. **What do you want to receive?** Choices, typed answers, files, number of tries, time taken.

Designs that work well for beginners:

- A clear home screen: what this is, how long it takes, one Start button.
- One goal on screen at a time, with a short prompt for what to do next.
- Feedback straight after each action: what happened, why, and what to try.
- One learning point per activity, shown again at the end.
- A free retry. Mistakes are useful data.

## Step 2: Make the assignment

1. Go to **Assessment > Assignments** and create an assignment.
2. **Note its exact name.** Your app finds it by name.
3. Choose file submission, with no limit on the number of files or the file types.
4. Make it **visible** and save.

Use one assignment for each app.

## Step 3: Build it with an AI app

1. Open [app-starter.html](app-starter.html) and click **Download raw file**.
2. Attach it to the AI app of your choice, with your plan from Step 1.
3. Copy in this prompt and replace everything in `[SQUARE BRACKETS]`:

   ```text
   The attached HTML file is a learning app that runs inside Brightspace and sends student work to an assignment. Turn it into my app.

   My app:
   - Title: [APP TITLE]
   - Brightspace assignment name, copied exactly: [ASSIGNMENT NAME]
   - Learners, and what they should be able to do afterwards: [DESCRIBE]
   - Activities, in order: [LIST THEM, OR SAY "USE MY ATTACHED PLAN"]
   - What each activity teaches, in one sentence: [LIST]
   - What students type, choose or upload: [LIST]
   - Look, mood and setting: [DESCRIBE]

   Design:
   - Start with a clear home screen. Show one goal at a time and say what to do next.
   - Give feedback right after each action: what happened, why, and what to try.
   - Show one learning point per activity, and show them all again at the end.
   - Use short, plain sentences. A complete beginner should know what to do.
   - Make it work on phones and with a keyboard, with readable contrast.

   Brightspace rules:
   - Keep everything between "BRIGHTSPACE KIT: START" and "BRIGHTSPACE KIT: END" exactly as it is.
   - You may redesign everything between "YOUR APP: START" and "YOUR APP: END", and the APP settings and styles at the top.
   - Call LMS.connect(assignment name) once, before anything else.
   - Record every student action with LMS.log(item, action, value, result):
     - An answer that can be right or wrong: LMS.log("Activity title", "Answered", "what they chose", "right" or "not yet")
     - Typed text: LMS.log("Activity title", "Replied", "what they typed")
     - A file: LMS.log("Activity title", "Uploaded", "file name")
     - The learning point, when it is shown: LMS.log("Activity title", "Learning point", "the sentence")
     - Anything else, such as opening a hint: LMS.log("Activity title", "Opened a hint")
   - For a slider or dial, log when the student lets go or checks it, not on every movement.
   - Use the same activity title each time, because the recap groups by it.
   - At the end, show a Send button that calls LMS.send(summary as HTML, list of files). Escape student text in the summary. Show the error message if it fails, and keep the student's work.
   - Save progress with LMS.save("-app", state) and read it with LMS.load("-app").
   - Do not add a login, name fields, a database, secret keys, external libraries or links to outside fonts and images.
   - Give me one complete HTML file.
   ```

4. Open the file in your browser to try it. It says "Preview only" until it is in Brightspace.
5. Ask for changes until you like it, then copy the complete code.

<details>
<summary>What the kit does, for people who code</summary>

| Call | What it does |
|---|---|
| `await LMS.connect(name)` | Finds the course, the person and the assignment. Returns `{ name, staff, preview, error }` |
| `LMS.log(item, action, value, result)` | Adds one row of data and saves it in the browser |
| `LMS.save(key, value)` / `LMS.load(key)` | Saves progress in the browser, separately for each student and assignment |
| `await LMS.send(html, files)` | Submits the summary, the files and all rows as `data.csv`. Returns the time received |
| `LMS.restart()` | Clears the rows for a fresh start |
| `await LMS.mine()` | The student's own work, oldest first: `[{ date, rows, files }]` |
| `await LMS.everyone()` | Staff only: `[{ name, student, work }]`. A student who tries this gets only their own work |

The kit uses Brightspace's own web addresses (`/d2l/api/`) with the login the person already has. It works only on pages stored in your course.

</details>

## Step 4: Add it to Brightspace

**One HTML file (recommended)**

1. In **Content**, open or create a unit.
2. Choose **Create New** and add a page. Give it your app title.
3. Click **Source Code**, the `</>` button.
4. Press **Ctrl + A**, then **Ctrl + V** to replace everything with your code.
5. Click **Save**, then **Save and Close**. Make the page visible.

**Several files, such as images or a built React app**

1. Zip the files. Links between them must be relative, such as `images/map.png`, not `/images/map.png`.
2. Go to **Course Tools** or **Course Admin**, open **Manage Files**, upload the zip and unzip it there.
3. In your unit, add an existing course file and choose `index.html`.

## Step 5: Add the recap and class view

1. Download [app-recap.html](app-recap.html).
2. Change `title` and `assignment` at the top. Use the same assignment name as your app.
3. Add it as a second page in the same unit, as in Step 4.

| Who opens it | What they see |
|---|---|
| Student | Only their own work: each answer, what was right first time, what they wrote, their files and the learning points |
| Staff | How many got each activity right first time and in the end, common first mistakes, what students wrote, and a row for each student |

**Names are hidden** until staff click **Show names**, so you can show the page in class.

**Download class data** saves every action by every student as one table for Excel or Power BI. It includes names only if names are showing.

| Student | Submission | Sent | Seconds | Item | Action | Value | Result |
|---|---|---|---|---|---|---|---|
| Student 1 | 1 | 2026-01-12T01:00:00Z | 14 | The urgent email | Answered | Click the link quickly | not yet |
| Student 1 | 1 | 2026-01-12T01:00:00Z | 22 | The urgent email | Answered | Open the official site yourself and check | right |

Questions this table can answer:

- Which activity had the most wrong first answers?
- Which wrong answer was most common?
- Who needed many tries?
- Did students who opened the hint get it right afterwards?

## Step 6: Test it

1. Click your name and choose **View as Student**. Staff accounts cannot submit.
2. Complete the app. Make one mistake on purpose, type an answer and add a file. Send it.
3. Open the recap page. Your answers should be there, including the mistake.
4. Leave the student view. In the assignment, check the **Submissions** tab for the summary, your file and `data.csv`.
5. Open the recap page as staff. You should see the class view.
6. Before a live class, repeat with a real student account.

Test again each time you change the code.

## Know the limits

- **Nothing reaches the assignment until the student presses Send.** Until then, progress is saved only in that browser.
- **Files are not saved if the page is reloaded.** The student chooses them again.
- **Not for secure tests.** A student can read the page's code, including the right answers.
- **Marks are not filled in for you.** Use the recap to help you mark in the assignment.
- **Big classes** take longer to load in the class view, because it reads every submission.
- **Student data:** do not give class data to an AI app unless your institution allows it. Hide names before you download it to share.
- **This repo is public.** Do not put student work or real assessment questions in it.

## Fix a problem

| What you see | What to do |
|---|---|
| "No assignment named ... is open to you" | Make the assignment visible, and check that the name matches exactly |
| "Staff cannot submit" | Use View as Student |
| "Preview only" inside Brightspace | The page is not stored in the course. Add it as in Step 4 |
| The page stays on "Loading" | The code has a mistake. Ask the AI app to fix it |
| The app works but the recap is empty | Check both files use the same assignment name, and that you pressed Send |
| An activity is missing from the recap | The app did not log it. Ask the AI app to add the `LMS.log` calls from the prompt |
| Sending stopped working after a redesign | Copy the whole Brightspace kit from [app-starter.html](app-starter.html) back into your file |

## How this was tested

- **On a real Brightspace course, using View as Student:** sending answers and an image, the student recap, and the staff class view with one test submission. The two files were added to the course as HTML files.
- **On a simulated Brightspace only:** the class view with several students, and **Download class data**.
- **Not tested:** the several-files route in Step 4.

Do Step 6 in your own course before you use an app with students.
