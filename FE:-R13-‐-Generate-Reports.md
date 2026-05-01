Generate Reports (R13)

Owner: Ronald Perez

**Overview**

This feature lets the user request a mileage report for a date range. They pick a start date and end date on the Generate Report screen, the app sends that range to the backend, and the backend creates a report job and returns a report id. The user is sent to a Generating screen that polls until the report is done, then opens the PDF download link when it is ready. Report history and retries live on other screens but the generate flow starts from picking dates and calling create report.

**Requirements Covered**

The user should be able to choose an inclusive date range, not pick an end before the start, and submit while logged in so only their trips feed into whatever the backend builds. The system should kick off report creation and give feedback while the file is building and when it is ready or fails.

**Design / Architecture**

The UI lives in GenerateReportsPage.tsx. Local state holds the two dates, picker visibility, loading, and errors. Dates shown to the user use toLocaleDateString; dates sent to the API use formatDateForAPI as YYYY-MM-DD strings in JSON.
Submit calls generateReport from reports.ts, which posts start_date and end_date to /reports with a Bearer token. On success the app navigates to /generating-report with reportId in params.
The generating screen (generating-report.tsx) polls getReportStatus every few seconds until status is completed, failed, or expired, or until a five minute timeout. When completed it calls downloadReport then downloadAndOpenReport, which uses Linking.openURL after optionally rewriting LocalStack URLs on Android. Then it can send the user to report history.
The Stats tab wires this page in by rendering GenerateReportsPage from stats.tsx so users reach it from the main app shell.

**APIs or Services Used**

Main service module is app/services/reports.ts. Generate uses generateReport. The follow up flow uses getReportStatus, downloadReport, and downloadAndOpenReport. Other helpers on the same module like history, retry, and regenerate exist for report-details.tsx but are not part of the initial generate button path.

**Endpoints Created or Consumed**

The frontend only consumes endpoints. For this feature the important ones are POST /reports with body start_date and end_date, GET /reports/{id}/status, and GET /reports/{id}/download for the signed or temporary download URL. Analytics under /reports/analytics/... is a different screen.

**Data Model Changes**

No local database. The Report type in reports.ts describes what comes back from the API including id, date range, status, file fields, and timestamps. The generate page only needs the new report id to start polling.

**UI / UX**

Screen shows title, date range card with From and To pickers using @react-native-community/datetimepicker, inline error banner for validation or API errors, footer links to Report History and Analytics, and a primary button that shows Generating while the POST runs. After submit the user sees the Generating page with a progress style bar and status text.

**Permissions & Privacy**

Reports are tied to the logged in user via the token. Opening the PDF uses the system browser or viewer through Linking. No extra sensors are required just to generate a report.

**Issues**

If there is no token the page sends the user to login but does not pass a redirect back to the generate screen so they may need to navigate again.
Report completion depends on backend workers and queue behavior; the UI warns if things stay pending too long or hit the five minute cap.
downloadAndOpenReport rewrites LocalStack hostnames for Android dev; production URLs need to be reachable from the device.
Some failure paths only log polling errors to the console so the user might see a spinner longer than expected unless status moves to failed or the timeout message appears.
Empty date edge cases are mostly fine because the pickers always have a value, but same day ranges and timezone quirks are still whatever the backend interprets from the plain date strings.