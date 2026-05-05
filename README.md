# Attendance Management System

A dual-portal web-based attendance tracker for B.E. Engineering students.
- **Student portal** — view your own attendance, subject-wise breakdown, at-risk alerts
- **Professor portal** — mark attendance, view any student's records, class summary

---

## Project Structure

```
attendance-system/
├── index.html          ← Main HTML (single page, all views)
├── css/
│   └── style.css       ← All styles
├── js/
│   ├── data.js         ← All data: students, subjects, credentials
│   └── app.js          ← All logic: login, mark attendance, stats
└── README.md
```

---

## How to Run (Step by Step)

### Option 1 — Open directly in browser (Easiest, no setup needed)

1. Download / extract the project folder.
2. Open the `attendance-system/` folder on your computer.
3. Double-click `index.html` — it opens in your default browser.
4. That's it! The system works fully offline with no server needed.

---

### Option 2 — Run with VS Code Live Server (Recommended for development)

1. Install [VS Code](https://code.visualstudio.com/) if not already installed.
2. Open VS Code → Go to Extensions (Ctrl+Shift+X).
3. Search for **"Live Server"** by Ritwick Dey → Click **Install**.
4. Open the `attendance-system/` folder in VS Code:
   - File → Open Folder → select `attendance-system/`
5. Right-click `index.html` in the Explorer panel.
6. Select **"Open with Live Server"**.
7. Browser opens automatically at `http://127.0.0.1:5500`

---

### Option 3 — Run with Python (if Python is installed)

**Python 3:**
```bash
cd attendance-system
python -m http.server 8000
```
Then open: http://localhost:8000

**Python 2:**
```bash
cd attendance-system
python -m SimpleHTTPServer 8000
```
Then open: http://localhost:8000

---

### Option 4 — Run with Node.js

```bash
npm install -g http-server
cd attendance-system
http-server -p 8000
```
Then open: http://localhost:8000

---

## Demo Login Credentials

| Role      | Username | Password    |
|-----------|----------|-------------|
| Student   | STU001   | pass123     |
| Student   | STU002   | pass123     |
| Student   | STU003   | pass123     |
| Professor | PROF01   | prof@secure |

---

## How to Customize

### Add a new student
Open `js/data.js` and add an entry inside the `students` array:
```js
{
  id: "STU004",
  name: "Your Name",
  pass: "yourpassword",
  data: [
    { a: 0, t: 0 },  // Machine Learning
    { a: 0, t: 0 },  // Distributed Systems
    { a: 0, t: 0 },  // Computer Networks
    { a: 0, t: 0 },  // Software Engineering
    { a: 0, t: 0 },  // DBMS Lab
    { a: 0, t: 0 }   // Mini Project
  ]
}
```
Also add the student to the `<select id="view-student">` dropdown in `index.html`.

### Change professor password
In `js/data.js`, update:
```js
professor: { id: "PROF01", pass: "yournewpassword" }
```

### Change subjects
In `js/data.js`, update the `SUBJECTS` and `CODES` arrays.
Also update the `<select id="mark-subject">` dropdown in `index.html`.

---

## Features

- Role-based login (student vs professor)
- Professor portal password-protected
- Mark individual or bulk attendance (Mark All Present/Absent)
- Auto-calculates attendance percentage per subject
- Color-coded progress bars (green ≥75%, yellow 65–74%, red <75%)
- At-risk alert for students below 75%
- Class-wide summary with average per subject
- Recent attendance history log
- Works fully offline — no database, no backend needed
- Responsive design (mobile-friendly)

---

## Technologies Used

- HTML5
- CSS3 (no frameworks)
- Vanilla JavaScript (no libraries)
- No backend / no database (data stored in-memory)
