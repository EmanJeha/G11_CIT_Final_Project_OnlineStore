G11 TERM 1 · CIT FINAL PROJECT · SQL DEVELOPMENT OF AN ONLINE STORE DATABASE  (/30)

FILES (upload ALL of them, side by side, no folders):
  index.html      student page (students write, run and check their SQL question by question)
  board.html      teacher page (all students, all sections, live marks, CSV download)
  grader.js       the 9 questions and the automatic marking
  config.js       YOUR Firebase settings, project key, teacher PIN, number of checks
  sql-wasm.js + sql-wasm.wasm   the SQL engine (SQLite) that runs inside the browser

SET-UP (once, about 5 minutes)
1. Open config.js. Copy the FIREBASE_CONFIG block from the config.js of your virtual labs and paste it
   over the example. Keep SESSION_KEY as it is (it was changed in this version, so test records from the first version are not mixed in) (change it next year to start a fresh list).
   Change TEACHER_PIN to your own PIN.
2. Create a GitHub repository, e.g. G11-CIT-Final, upload the 6 files.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Students:  https://emanjeha.github.io/G11-CIT-Final/
   Teachers:  https://emanjeha.github.io/G11-CIT-Final/board.html   (share the link + PIN with the teachers)
   Records are saved under  sessions/<SESSION_KEY>/records  in the same Firebase database as your labs.

PAPER VERSION AND ANSWER KEY (folder Teacher_Only - do NOT upload it to GitHub)
- ..._Worksheet.pdf: the same 9 questions on paper, in last year's format (letterhead, name/class/mark box,
  UML diagram, steps, rubric). Use it for printing or as a backup if the internet fails.
- ..._ANSWER_KEY.pdf: the model answers in red plus a marking guide for every question.

STUDENT PAGE
- Start: FULL name (at least first + last name, letters only) and section = two digits + one capital
  letter (e.g. 11A; a small letter is turned into a capital automatically). Wrong formats are refused.
- 9 questions with 3 question types, the same as the paper worksheet:
    Q1, Q2, Q3, Q5, Q6, Q8  Fill in the blanks (starter code with ______ to complete)
    Q4                      Matching (SQL term -> meaning, chosen from a list with 2 extra meanings)
    Q7, Q9                  Multiple choice
  Rubric: Create tables 15, Matching 5, Insert data 4, Query 2, Filtering & ordering 2, Deleting 2 = 30.
- Run (Ctrl+Enter): runs the SQL in that question's own practice database and shows the result table,
  the structure of the created table, or the table after the INSERT/DELETE. SQL errors get a hint.
- Check answer: marks the answer automatically, with a list of what is right and wrong.
  Fill-in-the-blanks questions: 3 checks (MAX_CHECKS in config.js), the BEST mark counts.
  Matching and multiple choice: ONE check only (so students cannot simply try every option).
- Work is saved online automatically (and on the computer). A student who opens the page on another
  computer with the same name + section continues where they stopped.
- Submit my project: locks the answers. A teacher can reopen it from the board (↺).
- If the internet fails, work stays on the computer; the 💾 button saves a file the teacher can import.

TEACHER BOARD (PIN protected)
- Live list of all students: mark /30, marks per question (green full, orange part, red zero), checks used,
  start/last active/submit time, status. Filter by section, search, sort.
- 👁 see each student's answers · ↺ reopen a submitted project · 🗑 delete one record
- ⬇ Marks CSV: every question, the 5 rubric parts, total, %, times (opens in Excel)
- ⬇ Answers CSV: each student's SQL for each question
- 💾 Backup (JSON) and 📂 Import student file (for students who worked offline)
- 🔁 Re-mark all: re-marks every saved answer and flags any record whose mark does not match (tampering check).

NOTE: the PIN only hides the board page from students; it is not strong security. Download the CSV
after the lesson and keep the JSON backup.
