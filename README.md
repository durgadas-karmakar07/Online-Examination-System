<div align="center">

# Online Examination System

**A browser-based exam portal for a college: students take timed MCQ tests, admins set the papers and publish grade cards.**

![Status](https://img.shields.io/badge/status-frontend%20prototype-2f80ed)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![EmailJS](https://img.shields.io/badge/EmailJS-OTP%20mails-F68B1F)
![Netlify](https://img.shields.io/badge/Netlify-live-00C7B7?logo=netlify&logoColor=white)

[About](#about) · [Features](#features) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Getting started](#getting-started) · [Limitations](#limitations) · [What I would build next](#what-i-would-build-next)

</div>

---

## About

Colleges still run many class tests on paper: someone has to print the questions, collect the sheets, check them by hand and then type the marks into a result sheet.

**Online Examination System** moves that whole cycle into the browser. An admin creates an exam (subject, date, time, marks, duration) and writes the MCQ paper. When the exam window opens, students log in with their roll number, take the test with a countdown timer and submit. Answers are checked instantly. The admin then sets the session, publishes the results, and every student can open and print a grade card with letter grades and SGPA.

This was **my first web project**, built with plain HTML, CSS and JavaScript. There is no backend yet: all data is stored in the browser's `localStorage`, so it is a working prototype of the full flow rather than a production system (see [Limitations](#limitations)).

**Live demo:** [online-examination-system-dk.netlify.app](https://online-examination-system-dk.netlify.app/)

> **Try it quickly:** open **ADMIN** and log in with `admin` / `admin123`, add an exam that starts now, set a few questions, then go to **STUDENT**, register and take the exam. Because data lives in `localStorage`, admin and student must use the **same browser**.

## Features

### Student

| Feature | Details |
|---|---|
| Registration with OTP | Name, roll number, date of birth, gender, phone and email. The email OTP is sent with EmailJS; the phone OTP is simulated on screen for testing. A new OTP can be requested after a 2-minute timer. |
| Login and password reset | Login with roll number and password; "Forgot password" sends an OTP by email before the new password is saved. |
| Dashboard | Student details, a live clock, and exams sorted into **Upcoming**, **Active** and **Submitted**. The **Start Exam** button only appears while the exam window is open. |
| Timed exam | Countdown timer based on the exam's start time and duration; the exam is **auto-submitted** when time runs out. |
| Question palette | Jump to any question; colours show the current question, answered questions, questions marked for review and questions not visited yet. |
| Mark for review | Mark or unmark any question to come back to it later. |
| No lost answers | Answers, visited questions and marks are saved as you go, so a page refresh does not wipe the attempt. |
| One attempt per exam | A submitted exam moves to **Submitted** and cannot be started again. |
| Results and grade card | After the admin publishes results, the student logs in on the Result page and opens a grade card that can be printed or saved as PDF. |

### Admin

| Feature | Details |
|---|---|
| Admin login | Demo account `admin` / `admin123`. |
| Exam management | Add exams with subject, date, time, full marks and duration; delete exams. |
| Question paper | Add four-option MCQs with the correct answer for each exam; review and delete questions. |
| Result portal | All attempts in one table (roll, name, subject, marks out of full marks), open any student's grade card, delete records. |
| Publish results | Set the session (for example `2025-26`), choose a publication date, then publish or unpublish. Each publish puts all not-yet-published results into a new batch, so a grade card only shows the subjects from that batch. |

### Exam integrity (anti-cheating)

The exam page warns the student and counts the warning when they:

- switch to another tab or window and come back,
- press restricted shortcuts (`F12`, `Ctrl+U`, `Ctrl+I`, `Ctrl+C`),
- shrink the window below 70% of the screen (split screen).

After **3 warnings the exam is submitted automatically**. Right-click and text selection are disabled, and the browser back button is blocked on the exam, login and result pages. These checks are deterrents in the browser, not real proctoring.

### Other

- **Helpdesk** page with a contact form (EmailJS).
- Responsive card layouts with animated gradient backgrounds.

## Screenshots

Screens from a demo run with sample exams and students.

**Home page:** one entry point for students, admins, results and the helpdesk.

<img src="docs/screenshots/landing.jpg" alt="Home page with six cards: Student, Admin, Teacher, College, Result and Helpdesk on a blue gradient" width="830">

| Student login | Student dashboard |
|---|---|
| <img src="docs/screenshots/student-login.jpg" alt="Split login card: roll number and password form on the left, Welcome Back panel on the right" width="400"> | <img src="docs/screenshots/student-dashboard.jpg" alt="Student dashboard with student details, a live clock, and upcoming, active and submitted exams" width="400"> |

**Exam page:** countdown timer, question palette (blue = current, green = answered, red = marked for review, dark = not visited) and navigation.

<img src="docs/screenshots/exam.jpg" alt="Exam page showing Time Left 24:11, a question palette with five numbered buttons, and a multiple-choice question about the LIFO data structure" width="830">

| Admin: add exams | Admin: result portal |
|---|---|
| <img src="docs/screenshots/admin-exams.jpg" alt="Add Exam Details form with subject, date, time, full marks and duration, and a list of saved exams" width="400"> | <img src="docs/screenshots/admin-results.jpg" alt="Result portal with publication date, session controls and a table of student marks with Grade Card and Delete buttons" width="400"> |

**Grade card:** letter grade, grade point and credit points per subject, SGPA and result, with a Download PDF button.

<img src="docs/screenshots/grade-card.jpg" alt="Grade card for a student with two subjects, grades O and A, total credit points 54, SGPA 9.00 and result P" width="600">

## How it works

```mermaid
flowchart LR
    A[Admin adds exam<br/>date, time, duration] --> B[Admin sets<br/>MCQ question paper]
    B --> C[Student logs in<br/>exam shows as Active]
    C --> D[Timed exam<br/>palette + warnings]
    D --> E[Submit or auto-submit<br/>score calculated]
    E --> F[Admin sets session<br/>and publishes results]
    F --> G[Student opens<br/>grade card + PDF]
```

### Grading

Marks are scaled to the exam's full marks, then converted to a percentage and a grade. Every subject carries 3 credits.

| Percentage | Grade | Point |
|---|---|---|
| 95 and above | O | 10 |
| 85 – 94 | E | 9 |
| 75 – 84 | A | 8 |
| 65 – 74 | B | 7 |
| 55 – 64 | C | 6 |
| 45 – 54 | D | 5 |
| 40 – 44 | P | 4 |
| Below 40 | F | — |

**SGPA** = total credit points ÷ total credits. If any subject is F, the result is **XP** and SGPA is not shown; otherwise the result is **P** (pass).

### Data storage

Everything is kept in the browser's `localStorage` as JSON:

| Key | What it holds |
|---|---|
| `current users` | Registered students |
| `currentUser` | The student who is logged in |
| `exams` | Exams: id, subject, date, time, full marks, duration |
| `questions` | Questions grouped by exam id |
| `answers_<examId>`, `marks_<examId>`, `visited_<examId>` | The attempt in progress |
| `submittedExams` | Exams each browser has already submitted |
| `allResults` | Scores, plus session, batch and publication date once published |
| `resultsPublished`, `resultsSession`, `resultsPubDate` | Publication settings |

## Tech stack

| Layer | Technology |
|---|---|
| Structure and styling | HTML5, CSS3 (flexbox, grid, gradients, animations), Poppins font |
| Logic | Vanilla JavaScript (ES6), DOM APIs, `setInterval` timers, Page Visibility API |
| Storage | Browser `localStorage` |
| Email OTP and helpdesk | [EmailJS](https://www.emailjs.com/) |
| PDF | Browser print with a print stylesheet (Save as PDF) |
| Hosting | Netlify |

## Getting started

There is nothing to install or build.

```bash
git clone https://github.com/durgadas-karmakar07/Online-Examination-System.git
cd Online-Examination-System
```

Open `index.html` in a browser, or serve the folder locally (recommended, so every page shares the same `localStorage`):

```bash
# any one of these
npx serve .
python -m http.server 8000      # then open http://localhost:8000
```

In VS Code, the **Live Server** extension also works.

### EmailJS (optional)

The email OTP and helpdesk pages use EmailJS. To send mails from your own account, create a free EmailJS account, add an email service and templates, and replace the public key, service ID and template IDs in `login.html`, `forgot.html` and `helpdesk.html`. Without this, registration still works with the on-screen phone OTP for testing, but the email OTP will not arrive.

## Project structure

```
Online-Examination-System/
├── index.html              Home page: Student, Admin, Result, Helpdesk
├── student.html            Student portal entry
├── login.html              Student login and registration with OTP
├── forgot.html             Password reset with email OTP
├── student-dashboard.html  Upcoming, active and submitted exams
├── exam.html               Timed exam with palette and anti-cheating checks
├── results.html            Student result login and published results
├── Grade-card.html         Grade card with SGPA, print to PDF
├── admin.html              Admin login
├── admin-signup.html       Teacher/admin signup (prototype)
├── admin-main.html         Admin panel
├── exam-dashboard.html     Add and delete exams
├── questions.html          Set the question paper for an exam
├── admin-results.html      Result portal: session, publish, grade cards
├── helpdesk.html           Contact form
└── docs/screenshots/       Images used in this README
```

## Limitations

This is a frontend prototype, and it is important to be clear about what that means:

- **No server or database.** All data lives in one browser's `localStorage`. Admin and students must use the same browser, and clearing site data deletes everything.
- **Not secure.** Passwords are stored in plain text in the browser, and scoring and timing run on the client, so a technical user could change their result from the developer tools.
- **Phone OTP is simulated** and shown on screen; only the email OTP is real.
- **Anti-cheating checks are deterrents.** They can be bypassed and are not a replacement for real proctoring.
- The teacher signup page is a prototype; use the demo admin account.

## What I would build next

- A real backend (Node.js, Express, MongoDB) with hashed passwords and JWT login.
- Server-side timer, answer checking and results, so the browser cannot change scores.
- Separate teacher accounts, a question bank and random question order per student.
- Real SMS OTP, result notifications by email, and a React frontend.

## What I learned

- Building a multi-page flow (register → exam → result → grade card) with plain JavaScript and the DOM.
- Handling time correctly: exam windows, countdowns and auto-submit.
- Keeping state in `localStorage` and why a real backend is needed for anything involving marks or passwords.
- Browser events such as the Page Visibility API, keyboard and resize events.

## Author

**Durgadas Karmakar**, B.Tech (IT) student, Bengal College of Engineering & Technology, Durgapur

- GitHub: [durgadas-karmakar07](https://github.com/durgadas-karmakar07)
- LinkedIn: [durgadas-karmakar](https://www.linkedin.com/in/durgadas-karmakar-60ab70429)
- Email: [durgadask96@gmail.com](mailto:durgadask96@gmail.com)
