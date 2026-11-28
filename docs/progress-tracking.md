# Tracking progress

Study Buddy records when each activity **starts**, **finishes**, or is **quit early**, with the
score and the time spent on it. There are two ways to see it.

## 1. On the iPad (works right away)
Home screen → **👤 Grown-ups** at the bottom. The first time, you choose a 4–6 digit PIN.

You'll see:
- minutes studied today and over the last 7 days
- activities finished vs. started
- first-try accuracy
- each math topic, weakest first
- a log of recent activity with start and finish times

**Share report** opens the iPad share sheet so you can text, email, or AirDrop the summary to yourself.

Forgot the PIN? Open the page in Safari with `?resetpin` at the end of the address.

## 2. Live on your phone, using your own Google Sheet (about 5 minutes to set up)
Every start, finish, or quit adds a row to a Google Sheet that only you own. Google can email you
when the sheet changes.

1. Go to <https://sheets.new> and name the sheet **Study Buddy log**.
2. Click **Extensions → Apps Script**. Delete what's there and paste this:

   ```js
   function doPost(e) {
     var d = JSON.parse(e.postData.contents);
     var ss = SpreadsheetApp.getActiveSpreadsheet();
     var sh = ss.getSheetByName('Log') || ss.insertSheet('Log');
     if (sh.getLastRow() === 0) {
       sh.appendRow(['Time', 'Student', 'Event', 'Activity', 'Score', 'Out of', 'Minutes', 'Level', 'Stars']);
     }
     sh.appendRow([new Date(d.time), d.student, d.event, d.activity, d.score, d.total, d.minutes, d.level, d.stars]);
     return ContentService.createTextOutput('ok');
   }
   ```

3. Click **Deploy → New deployment**. For the type, click the gear icon and choose **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**

   Click **Deploy** and approve the permissions. Google will warn that the app isn't verified,
   because you wrote it yourself. Click **Advanced → Go to project**.
4. Copy the **Web app URL**. It ends in `/exec`.
5. On her iPad, open Study Buddy → **👤 Grown-ups** → **Settings**, paste the link, and tap
   **Save & send a test row**. A "test" row should appear in the sheet within a few seconds.
6. Email alerts: Google Sheets' own change notifications don't fire for rows the script writes as
   you, so the live setup's script also calls `MailApp.sendEmail` to your own address on every
   started, finished, or quit event. That needs a second approval ("send email as you"): in the
   editor, run any function once, or redeploy a new version and approve when Google asks.

Shortcut for step 5: open `https://simplyakil.github.io/study-buddy/?sync=<your /exec link, URL-encoded>`
on the iPad. The link is only filled in, never turned on automatically. You still confirm it on the
PIN-protected Grown-ups page by tapping **Save & send a test row**.

Notes:
- If the iPad is offline, rows wait on the iPad and are sent the next time it has internet.
- The link is stored only on her iPad. Anyone who had the link could add rows to your sheet, so
  don't post it publicly.
- Her name and progress stay on the iPad and in your own sheet. Nothing goes into this public repo.
