Week 1: Application Intake (Form to Sheet to Confirmation Email)
1. Explanation (what and why)
Problem: MRS receives many internship applications. Today someone reads each one and replies by hand, which is slow and easy to forget.
Solution (5 lines):
A Google Form collects the application and a linked Google Sheet stores each answer as a new row.
Every minute, n8n reads the sheet and keeps only the rows whose `Status` is empty (rows nobody has processed yet).
It cleans the email (lowercase, no spaces) and the first name.
If the email looks valid, Gmail sends a confirmation. If not, no email is sent.
The result is written back to the row's `Status` column (`Confirmed`, `Invalid email` or `Email failed`), so no row is processed twice.
Diagram:
```mermaid
flowchart LR
    F[Google Form] --> S[(Google Sheet)]
    T[Schedule Trigger<br/>every minute] --> R[Get rows<br/>read the sheet]
    S --> R
    R --> L[Filter<br/>Status is empty]
    L --> E[Edit Fields<br/>clean email and firstName]
    E --> I{Email OK?<br/>regex check}
    I -- true --> G[Gmail<br/>Send Confirmation]
    I -- false --> X[Status = Invalid email]
    G -- success --> C[Status = Confirmed]
    G -- error output --> Y[Status = Email failed]
```
![flow](screenshots/03-canvas.png)
The finished workflow: a successful run where one new row passed the Filter and was confirmed.
2. Implementation (how I built it)
Platform and accounts: n8n self-hosted on my laptop, installed with Node.js (npm). I did not use Docker because Docker would not install on my laptop. Google Form and Google Sheet, Google OAuth credentials for Sheets and Gmail. No AI is used this week.
Steps (every node and why it is there):
#	Node	What it does	Why it is there
1a	Schedule Trigger	Runs every minute	Starts the workflow without needing a public URL
1b	Get row(s) in sheet	Reads all rows of `Form Responses 1`	Gets the current state of the sheet
1c	Filter	Keeps only rows where `Status` is empty	Processes only unprocessed rows, so nothing is handled twice
2	Edit Fields	Creates `email` and `firstName`, keeps the other fields	Clean data so the check and the greeting work
3	Email OK? (IF)	Regex check on `email`	Stops bad emails before Gmail fails
4	Send Confirmation (Gmail)	Sends the confirmation to `email`	The first reply, sent automatically
5	Status Confirmed	Update Row, `Status = Confirmed`	Records success and stops double emails
6	Status Invalid email	Update Row, `Status = Invalid email`	Records the rejected row
7	Status Email failed	Update Row, `Status = Email failed`	Records a Gmail failure (error output)
Important settings and expressions:
Filter: Value 1 `{{ $json.Status }}`, type String, condition is empty
`email` = `{{ ($json['Email'] || '').toLowerCase().trim() }}`
`firstName` = `{{ ($json['Full Name'] || '').trim().split(' ')[0] }}`
IF regex (string, "matches regex"): `^[^@\s]+@[^@\s]+\.[^@\s]+$`
Gmail: To `{{ $json.email }}`, Subject `We received your application, {{ $json.firstName }}`, option Append n8n Attribution = off
Gmail node Settings: On Error = Continue (using error output)
Every Update Row: column to match on = `Timestamp`, value `{{ $('Edit Fields').item.json.Timestamp }}`, and only the `Status` column is updated
AI prompt used: none.
3. Documentation (how someone else can run and test it)
Import: n8n, Workflow menu, Import from File, `workflow/T01-Application-Intake.json`. Then choose your own Google credentials on the Sheets Trigger, the three Update Row nodes and the Gmail node. Re-pick the document and sheet from the dropdown on every Google Sheets node (see errors below).
Test data: `test-data/sample-rows.csv` (fake data only).
Screenshots of a working run:
![form](screenshots/01-form.png)
![sheet after a run](screenshots/02-sheet-after.png)
![execution](screenshots/04-execution.png)
![email without footer](screenshots/06-email-after-footer-removed.png)
(In the sheet screenshot I hid the rows entered by other people.)
Test results:
Test	Expected	Actual	Pass
Good email, name `sara khan`	Email arrives, greeting says "sara", Status = Confirmed	As expected	Yes
Uppercase email `Ahmed@Example.com` style	Email is lowercased, greeting "Ahmed", Confirmed	As expected	Yes
Extra spaces around name and email	Spaces trimmed, greeting "Fatima", Confirmed	As expected	Yes
`ali.gmail` (no @)	No email, Status = Invalid email	As expected	Yes
`john@gmail` (no dot)	No email, Status = Invalid email	As expected	Yes
Gmail failure (To set to a bad value on purpose)	Error output fires, Status = Email failed	3 rows set to Email failed	Yes
Re-run after restoring the To field	Rows return to Confirmed, other columns unchanged	As expected	Yes
New form answer added while the workflow runs	Only that row is processed, Status = Confirmed, one email arrives	Only the new row passed the Filter and became Confirmed	Yes
Bad email through the live form (`demo.com`)	No email, Status = Invalid email	Row became Invalid email, no email sent	Yes
Let the workflow run again with no new rows	Nothing is processed and no second email is sent	Every row already had a Status, so the Filter kept nothing and executions stayed green	Yes
Errors I faced and how I fixed them:
Message or symptom	Cause	Fix
Header typed `Emal` in the sheet	A typo in the form question title	Corrected the question title in the Form so the sheet header updated to `Email`
`columns.matchingColumns is required for the Update Row operation`	The imported Update Row node had no column to match on	Set "Column to match on" to `Timestamp` and mapped only `Status`
`Sheet with ID gid=0 not found`	The imported sheet ID was wrong, hidden behind a cached name	Re-selected the sheet from the dropdown so n8n stored the real ID
Emails ended with "This email was sent automatically with n8n" (found by reading the received emails)	The Gmail node appends an attribution line by default	Added the option Append n8n Attribution and turned it off, then confirmed new emails had no footer
New form answers were skipped and an old test row was processed again and again	Most likely the Row Added trigger tracks row position, and Google Forms inserts new answers at the top of the sheet, so an old row looked like the new one	Replaced it with Schedule Trigger, Get row(s) and a Filter on empty `Status`
The To field read `{{ $json.Email }}` after I restored it, and an uppercase email reached Gmail unchanged	A one-letter difference pointed at the raw column instead of the cleaned `email` field	Changed it back to `{{ $json.email }}` and re-ran
`Referenced node doesn't exist` on the Status Invalid email node, with executions failing every minute	After I deleted the old Sheets Trigger, that node's Timestamp expression still pointed at `$('Sheets Trigger')`	Replaced it with the row's own `{{ $json.Timestamp }}` and checked the other Status nodes for red expressions
Evidence for each error:
Issue	Screenshot
`matchingColumns` is required	![matching columns error](screenshots/12-matching-columns-error.png)
`Sheet with ID gid=0 not found`	![gid error](screenshots/09-gid-error.png)
Footer on the confirmation email (before)	![email with footer](screenshots/05-email-before-footer.png)
Footer removed (after), see the screenshot above	`screenshots/06-email-after-footer-removed.png`
Trigger processing the wrong row	![trigger bug](screenshots/10-trigger-bug.png)
`Referenced node doesn't exist`	![referenced node error](screenshots/11-referenced-node-error.png)
Error path working (Email failed)	![error path canvas](screenshots/07-error-path-canvas.png) ![error path sheet](screenshots/08-error-path-sheet.png)
Limits and next improvements:
Works only while my laptop and n8n are running.
The Google app is in Testing mode, so the sign-in can expire after about 7 days and needs reconnecting.
The regex only checks the format of an email, not whether the mailbox exists.
The workflow re-reads the whole sheet every minute. That is fine for a small sheet but would need a smarter approach for thousands of rows.
Rows are matched on `Timestamp`, which assumes timestamps are unique.
Next: add an AI step to score the "Why do you want to join" answer, and send a notification to the team.
4. Links
LinkedIn post: PASTE_HERE
Demo video: PASTE_HERE
Submitted on the portal: PASTE_AFTER_SUBMITTING
