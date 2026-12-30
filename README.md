# Timed Challenge for Brightspace

A custom timed challenge page that runs inside a Brightspace course and submits to a normal Brightspace assignment.

Students read each step, type answers, paste a screenshot and press Submit before the countdown ends. Brightspace handles the login, receipt, marking and feedback. There is no separate server, database or login.

## Files

| File | Use |
|---|---|
| `timed-challenge-starter.html` | Start here. The page to edit and paste into Brightspace |
| `setup-guide.md` | Step-by-step setup, how to redesign it with an AI app, and fixes for common errors |
| `demo-challenge.html` | The demo version, with a "Demo: skip ahead" button. Do not use it with students |

## Quick start

1. Create a Brightspace assignment that accepts files, and make it visible.
2. Edit the settings block at the top of `timed-challenge-starter.html`. The `assignment` line must match the assignment name exactly.
3. In a unit, create a page, open Source Code, and paste in the whole file.
4. Test it with View as Student. Staff accounts cannot submit.

Full steps are in [setup-guide.md](setup-guide.md).

To preview the design, open either HTML file in a browser. It runs as "Preview only" and sends nothing.

## What tutors receive

- Typed answers and time used, in the submission's Comments
- A PDF answer sheet, named with the student's name and time used
- The pasted screenshot as a JPG

## Limits

- The timer runs in the student's browser, and a student can start again. It suits practice, not secure graded tests.
- Typed answers are limited to 1,500 characters each.
- The demo version was tested in a Brightspace sandbox with View as Student. The starter was tested against a simulated Brightspace. Test with a real student account before a live class.
