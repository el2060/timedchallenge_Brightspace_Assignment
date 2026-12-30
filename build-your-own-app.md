# Build your own learning app for Brightspace

Make any interactive page you like, such as a game, simulation, quiz or scenario, or adapt one you already have. Run it inside Brightspace and let an ordinary assignment act as its database.

```text
Your app            ->  Assignment                 ->  Recap page
(a content page)        (one entry per send)           (a second content page)
student plays           summary, files, data.csv       student: my answers
                                                       staff: how the class did
```

There is no server to set up, no login to build and no separate database. Brightspace already knows who each student is.

**You need two files from this repo:**

- [app-starter.html](app-starter.html): a working app with a choice, a slider, a typed answer and a file upload.
- [app-recap.html](app-recap.html): the recap page. It works with any app made from the starter.

**Steps:** [1. Plan](#step-1-plan-it-on-one-page) · [2. Assignment](#step-2-make-the-assignment) · [3. Build](#step-3-build-it-with-an-ai-app) · [4. Add to Brightspace](#step-4-add-it-to-brightspace) · [5. Recap and analytics](#step-5-add-the-recap-and-class-view) · [6. Test](#step-6-test-it)

## What Brightspace accepts

Brightspace shows ordinary web pages: HTML, CSS and JavaScript. Choose the simplest route that fits.

| Your app | Use |
|---|---|
| Text, shapes, a few small images | **One HTML file**, pasted into a page |
| Many images, sound, video, 3D or several pages | **A zip of files**, unzipped in the course |
| React, Vue or similar | Build it first, then zip the **built** files. It must not need `npm` to run |

These do not work:

- Code that runs on a server, such as Python, PHP or Node.
- Your own database. The assignment takes its place.
- Secret keys, such as an AI service key. Anyone can read the page's code.
- An AI tutor that asks students for their own key. Other pages in the course could read a key saved in the browser.

## Step 1: Plan it on one page

Answer these before you open an AI app:

1. **Who** is it for, and what should they be able to do afterwards?
2. **What happens?** List three to five short activities.
3. **What does each one teach?** Write one plain sentence for each.
4. **What is a good answer?** Note common mistakes, and what to say about each one.
5. **What do you want to receive?** Choose from the table below.
6. **How will it be marked?** Not at all, by the app, by you, or a mix.

**Mix the ways students respond.** Choices show what a student picked. Open answers show why.

| Ask for | Good for | What you receive |
|---|---|---|
| A choice or a slider | Decisions and settings | Every try, right or not yet |
| A short reason, asked **before** the result is shown | The thinking behind a decision | Their words |
| A typed reply to a character or a client | Explaining in plain language | Their words |
| A drawing, or a photo of one on paper | Processes and layouts | An image |
| A voice recording | Handovers, pitches, language practice | A sound file. Always offer typing too |
| Hints opened, tries, time taken | Seeing where students got stuck | Rows of data |

**If it has a score,** let the app mark what has a fixed answer, and mark the open answers yourself. For example, 60 from the app and 40 from you. Tell students the split at the start.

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
4. If the work is marked, set the score to your full total, such as 100. If not, leave it blank.
5. Make it **visible** and save.

Use one assignment for each app.

## Step 3: Build it with an AI app

**Already have an app or game?** Go to [Adapt one you already have](#adapt-one-you-already-have).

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
   - What students choose, type, draw, record or upload: [LIST]
   - Score: [NONE, OR THE MARKS THE APP GIVES FOR EACH ACTIVITY AND THE MARKS I GIVE MYSELF]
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
     - The score, if there is one, just before sending: LMS.log("App", "Score", "48 of 60")
   - For a slider or dial, log when the student lets go or checks it, not on every movement.
   - Use the same activity title each time, because the recap groups by it.
   - At the end, show a Send button that calls LMS.send(summary as HTML, list of files). Escape student text in the summary. Show the error message if it fails, and keep the student's work.
   - If there is a score, put it at the top of the summary, and say which marks the lecturer still has to give.
   - Send a drawing as a PNG file and a recording as a sound file, in the list of files. If the microphone is blocked, let the student type instead.
   - If students can start over before sending, keep the log and add LMS.log("App", "Started over"). Use LMS.restart() only after sending.
   - Save progress with LMS.save("-app", state) and read it with LMS.load("-app").
   - Do not add a login, name fields, a database, secret keys, external libraries or links to outside fonts and images.
   - Give me one complete HTML file.
   ```

4. Open the file in your browser to try it. It says "Preview only" until it is in Brightspace.
5. Ask for changes until you like it, then copy the complete code.

### Adapt one you already have

1. Keep a copy of your original.
2. Give the AI app your project files and [app-starter.html](app-starter.html).
3. Copy in this prompt and replace everything in `[SQUARE BRACKETS]`:

   ```text
   I have an existing learning app. Adapt it to run inside Brightspace and send student work to an assignment. The attached app-starter.html shows how.

   - Brightspace assignment name, copied exactly: [ASSIGNMENT NAME]
   - Keep: [WHAT MUST NOT CHANGE, SUCH AS THE CONTENT, ART AND LEVELS]
   - Add: [NEW INPUTS, SUCH AS A TYPED REASON FOR EACH DECISION, A DRAWING, A RECORDING]
   - Score: [NONE, OR HOW TO SPLIT THE MARKS BETWEEN THE APP AND ME]

   First, before changing anything, tell me:
   - whether it needs a server, a database, npm, secret keys or outside links, and how you will remove each one
   - every student action you will record
   - whether it should be one HTML file or a zip of files

   Then:
   - Copy the code between "BRIGHTSPACE KIT: START" and "BRIGHTSPACE KIT: END" from app-starter.html exactly as it is. If there are several pages, put it in one file called brightspace.js and load it first in each page.
   - Call LMS.connect(assignment name) once, before anything else.
   - Record actions with the same LMS.log calls that app-starter.html uses: "Answered" with "right" or "not yet", "Replied", "Uploaded" and "Learning point". Use the same activity title each time.
   - Save progress with LMS.save and LMS.load, not the app's own storage.
   - Add a Send button that calls LMS.send(summary as HTML, list of files). Escape student text. Show the error message if it fails, and keep the student's work.
   - Remove any login, name fields, AI keys and outside links.
   - Use relative links between files. The main page must be called index.html.
   - Do not change my questions or answers without telling me.
   ```

4. Read its first answer before you let it continue.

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

### One HTML file

1. In **Content**, open or create a unit.
2. Choose **Create New** and add a page. Give it your app title.
3. Click **Source Code**, the `</>` button.
4. Press **Ctrl + A**, then **Ctrl + V** to replace everything with your code.
5. Click **Save**, then **Save and Close**. Make the page visible.

### Several files, as a zip

1. Put everything in one folder with a short name and no spaces, such as `my-app`. The main page must be `index.html`.
2. Zip the **folder**, not the files inside it. Then everything stays together in Brightspace.
3. Go to **Course Tools > Course Admin > Manage Files**. Choose **Upload**, add the zip and save.
4. Click the arrow next to the zip and choose **Unzip**. Your folder appears after a few seconds.
5. In **Content**, open your unit. Choose **Add Existing > More > Course File**, open your folder and choose `index.html`.
6. Rename the new item to your app title and make it visible.

**To update it:** upload a zip with the **same name**, tick it and choose **Overwrite**. Then choose **Unzip** and answer **Yes**. The content item keeps working.

Links between your files must be relative, such as `images/map.png`, not `/images/map.png`. Match capital letters exactly.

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

### Give marks and feedback

1. Open the assignment and choose a student. The summary, files and `data.csv` are all there.
2. If the app gives a score, it is at the top of the summary. Add your own marks for the open answers.
3. Enter the total and your comment, then publish. Students see nothing until you publish.

## Step 6: Test it

1. Click your name and choose **View as Student**. Staff accounts cannot submit.
2. Complete the app. Make one mistake on purpose, type an answer and add a file. Send it.
3. Open the recap page. Your answers should be there, including the mistake.
4. Leave the student view. In the assignment, check the **Submissions** tab for the summary, your file and `data.csv`.
5. Open the recap page as staff. You should see the class view.
6. If students record or draw, try it on the kind of device they will use, including the microphone prompt.
7. If there is a score, check it by hand for one good and one poor attempt.
8. Before a live class, repeat with a real student account.

Test again each time you change the code.

## Know the limits

- **Nothing reaches the assignment until the student presses Send.** Until then, progress is saved only in that browser, on that device.
- **Files are not saved if the page is reloaded.** The student chooses them again.
- **Not for secure tests.** A student can read the page's code, including the right answers. A score worked out by the app can also be changed by a student who knows how. Use it for practice and coursework.
- **Marks are not filled in for you.** The app's score is in the summary and `data.csv`, not on the recap page. You enter the mark in the assignment.
- **Big classes** take longer to load in the class view, because it reads every submission.
- **Student data:** do not give class data to an AI app unless your institution allows it. Hide names before you download it to share.
- **This repo is public.** Do not put student work or real assessment questions in it.

## Fix a problem

| What you see | What to do |
|---|---|
| "No assignment named ... is open to you" | Make the assignment visible, and check that the name matches exactly |
| "Staff cannot submit" | Use View as Student |
| "Preview only" inside Brightspace | The page is not stored in the course. Add it as in Step 4 |
| Images or sound are missing after unzipping | Check that links are relative and that capital letters match the file names |
| The old version still shows after an update | Check the new zip has the same name and that you unzipped it again. Then reload the page |
| The page stays on "Loading" | The code has a mistake. Ask the AI app to fix it |
| The app works but the recap is empty | Check both files use the same assignment name, and that you pressed Send |
| An activity is missing from the recap | The app did not log it. Ask the AI app to add the `LMS.log` calls from the prompt |
| Sending stopped working after a redesign | Copy the whole Brightspace kit from [app-starter.html](app-starter.html) back into your file |

## How this was tested

- **On a real Brightspace course, using View as Student:**
  - The two starter files: sending answers and an image, the student recap, and the staff class view with one test submission. They were added to the course as HTML files.
  - The zip route, with a game of about 100 files: upload, unzip, overwrite, saved progress, and sending a drawing, a PDF, a sound file and `data.csv`.
- **On a simulated Brightspace only:** the class view with several students, **Download class data**, and the starter files split into several files with a score and a drawing added.
- **Not tested:** recording with a real microphone, full screen, several real students at once, and the last click of step 5 in the zip route. The file list was checked, but the test item was added another way.

Do Step 6 in your own course before you use an app with students.
