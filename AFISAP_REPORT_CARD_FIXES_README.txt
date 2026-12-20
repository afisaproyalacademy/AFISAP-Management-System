AFISAP ROYAL ACADEMY — REPORT CARD / FEES / SPEED UPDATE

Files changed:
1. Code.gs
   - Added the secured saveReportCardDatesFast admin action.
   - Added a lightweight teacher reportcarddata endpoint. It returns only the selected teacher-authorized students' assessed fee records and the saved Report Card Dates.
   - Reuses the already-authorized student list when building the fee response to avoid an unnecessary second Students-sheet read.

2. app.js
   - Report Card Dates now save through one authenticated Apps Script request and a single row write, instead of the previous update-then-create request sequence.
   - Admin report-card fee matching now tolerates common academic-year and term formatting differences.
   - Existing Admin report-card fee output continues to use student-specific assessed fee records.

3. teacher-portal/teacher.js
   - Fetches the latest assigned fees and Admin Report Card Dates immediately before preparing report cards, regardless of which Teacher Portal section initiated printing.
   - Opens the print preview immediately to avoid popup blocking.
   - Builds multiple selected report cards concurrently.
   - Does not hold the preview display while waiting for all images and fonts to finish loading.
   - Matches stored Report Card Dates even if the academic-year or term text has minor formatting differences.

IMPORTANT FEE WORKFLOW:
- "Fee Items" creates/updates a fee-item definition and its standard amount.
- "Bulk Fee Assignment" creates the actual student-specific fee records for a selected class or all students, academic year, and term.
- The report cards show assessed student-specific fee records (including due/paid/balance data where applicable). To place GH¢550 on every applicable student's report card for the next academic year, confirm that the GH¢550 item was applied using Bulk Fee Assignment to the intended students, academic year, and term. Merely configuring a fee item does not create a charge for every student.

DEPLOYMENT:
- Replace the deployed Apps Script Code.gs with this updated Code.gs and deploy a new web-app version.
- Replace the Admin Portal app.js with this updated app.js.
- Replace teacher-portal/teacher.js with this updated teacher-portal/teacher.js.
- Keep the existing API deployment URL and all other assets unchanged unless your hosting setup requires a normal redeployment.

VALIDATION:
- JavaScript syntax checks passed for app.js, teacher-portal/teacher.js, and Code.gs.
- Live Google Sheets data and production printing must still be tested after deployment using a teacher assigned to a class containing students with the relevant fee records.


FOLLOW-UP HOTFIX (2026-12-19)
1. Teacher report-card date transfer:
   - The central Teacher Portal date reader now recognizes common header variants
     for Academic Year, Term, Vacation Date, Opening Date, and Reopening Date.
   - Spreadsheet date values are serialized as yyyy-MM-dd before being sent to
     the Teacher Portal, avoiding locale-dependent date strings.
   - The Teacher Portal report-card endpoint continues to return the current
     Academic Settings date records for the selected report-card workflow.

2. Admin login feedback:
   - Wrong email/password responses now return a normal unauthenticated result
     (authenticated:false) instead of a service/transport failure.
   - The existing Admin login screen therefore displays:
     "Incorrect email address or password."
   - Actual server/network failures and rate-limit responses remain separate
     technical errors.

Deployment:
   - Redeploy the updated Code.gs as a new Google Apps Script web-app version.
   - Replace the deployed Admin app.js with this ZIP's app.js if it differs.
   - Replace teacher-portal/teacher.js with this ZIP's copy.
   - Confirm the Admin Portal and Teacher Portal both use the same current
     Apps Script deployment URL.
