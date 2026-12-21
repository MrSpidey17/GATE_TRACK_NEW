# GATE Tracker: task management and mentor analytics update

## Before you update

1. In your current app, open **Settings & backup** and export a JSON backup.
2. Replace `index.html` in your GitHub repository with the new one.
3. Open the site at the same address. Your data should appear without importing anything, because the storage key is unchanged.
4. Check your mock tests, tasks, question history and syllabus. Import the backup only if something is missing.

## Tasks

- Tapping a task opens its details. It does not complete it.
- Use the checkbox or **Mark completed** to complete a task, and **Reopen** to undo it.
- Each task has a title, notes, type, optional deadline, repeat setting, status and history.
- Types are Study, Revision, Practice, Mock analysis and Other.
- Filters are Pending, Revision, Completed and All, with a search box.
- Daily tasks are completed per day.
- Deleting a task is permanent after you confirm.
- **+ Queue** on a mock question saves its test, date, question number, subject, topic, result, category, timing and note.

Tasks created before this update keep their titles and completion status. Details that were never stored, such as a source question, cannot be recovered.

## Mentor diagnosis

It appears at the top of **Analytics** and in the PDF report. Both use the same function, `diagnose()`.

For each subject it shows a priority level, reasons, topics, test and question numbers, trend and next actions.

### How ranking works

| Recorded signal | Points |
|---|---|
| Conceptual clarity, Topic not studied | 3 |
| Revision needed | 2.5 |
| Practice needed, Wrong approach / guesswork | 2 |
| Time management | 1.5 |
| Question interpretation | 1.2 |
| Silly mistake, Calculation error, Other | 1 |
| Incorrect or unattempted with no category | 1.5 |

- A category on a correct answer counts half.
- Much slower than average adds 1, and slightly slower adds 0.4.
- A fast incorrect answer adds 0.5.
- Each older test counts 0.75 times as much as the one after it.
- Fewer than four problem questions lowers the score.
- Problems in two or more tests raise it by 25%.
- A deteriorating trend raises it by 20%, and an improving one lowers it by 30%.

Levels are **High**, **Medium**, **Monitor** and **On track**. A subject with only one problem question stays at Monitor.

These weights are a judgement call, not an official GATE formula.

### Getting better advice

For each question, record the subject, topic, result, time performance and mistake category. Questions without a subject are left out of the ranking.

## Unchanged

- Syllabus and Questions screens
- Existing statistics and charts
- JSON export and import
- Offline use with browser storage

## New task fields

`notes`, `category`, `created`, `modified`, `history` and `ref` are added to a task when needed. Older backups without them still load.

## Testing status

A scripted test with made-up data confirmed that opening a task does not complete it, completed tasks can be reopened, edits keep the mock reference, and the top-ranked subject matches in the PDF.

Still to check by hand:

- [ ] Layout on your phone and desktop
- [ ] Data after a page refresh
- [ ] JSON export, then import
- [ ] The PDF's appearance with your real mock tests
