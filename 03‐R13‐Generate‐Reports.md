# R13 – Generate Reports

This feature defines how a user generates, retrieves, retries, regenerates, downloads, and deletes reimbursement reports. Reports aggregate trips and expenses within a specified date range and produce a fully formatted PDF suitable for email submission or printing.

**Owner:** Aseel Shaheen


## Overview

This feature covers the complete user-facing lifecycle of a report:

- Requesting a report for a specific date range  
- Tracking report generation status  
- Downloading completed reports  
- Retrying failed reports  
- Regenerating expired reports  
- Viewing historical reports  
- Deleting reports  

Reports are generated asynchronously and include:

- All trips within the selected date range  
- Mileage totals and rates used  
- Itemized expenses (fuel, parking, notes, etc.)  
- Employee metadata (name and email)  
- Calculated reimbursement totals  

This feature ensures:

- Reports are owned by the authenticated user  
- Financial totals are accurate to the cent (NF12)  
- Reports are securely accessible via expiring URLs  
- Users can recover from failures or expirations  

---

## Requirements Covered

### Functional Requirements

- **R13 – Generate Reports**
  - Users can generate reports by date range
  - Reports include trips and expenses tied to trips
  - Reports are auto-formatted for printing or email submission
  - Users can download or email reports
  - Users can retry or regenerate reports when necessary

### Non-Functional Requirements

- **NF12:** Financial totals are accurate to the cent  

---

## Report Status Lifecycle

Reports move through the following states:

| Status | Description |
|------|-------------|
| pending | Report request accepted and queued |
| processing | Report is actively being generated |
| completed | Report successfully generated and available |
| failed | Report generation failed |
| expired | Report download window expired |

Status transitions are enforced server-side and cannot be modified directly by the user.

---

## Report Ownership & Access Control

All report operations enforce ownership:

```
report.user_id == current_user.id
```

This applies to:

- Status checks  
- Downloads  
- Retries  
- Regeneration  
- Deletion  

Reports that do not belong to the authenticated user are never accessible.

---

# Report Endpoints

---

## POST /reports

Request generation of a new report.

### Request Body (GenerateReportDTO)

```json
{
  "start_date": "2025-02-01",
  "end_date": "2025-02-28"
}
```

### Field Requirements

| Field | Required | Rules |
|------|----------|-------|
| start_date | Yes | ISO date |
| end_date | Yes | Must be greater than or equal to start_date |

### Behavior

- Validates date range
- Enforces per-user rate limits
- Enforces global system limits
- Creates a report record with `status = pending`
- Queues the report for asynchronous processing
- Logs an audit trail entry

### Example Success Response

```json
{
  "id": "report-uuid",
  "user_id": "user-uuid",
  "start_date": "2025-02-01",
  "end_date": "2025-02-28",
  "status": "pending",
  "file_name": null,
  "file_url": null,
  "requested_at": "2025-03-01T12:00:00Z",
  "completed_at": null,
  "expires_at": null
}
```

### Errors

```
400 end_date cannot be earlier than start_date
429 Too many requests please try again in a minute
429 Daily report limit reached
503 System busy please try again later
```

---

## GET /reports/{report_id}/status

Retrieve the current status of a report.

### Path Parameters

| Parameter | Type | Required |
|----------|------|----------|
| report_id | UUID | Yes |

### Behavior

- Returns the current report status
- Includes file URL if report is completed
- Does not generate or modify the report

### Example Success Response

```json
{
  "id": "report-uuid",
  "status": "completed",
  "file_url": "https://signed-url"
}
```

### Errors

```
404 Report not found
```

---

## GET /reports/{report_id}/download

Retrieve a signed download URL for a completed report.

### Behavior

- Validates report exists
- Validates ownership
- Validates report status is `completed`
- Validates report has not expired
- Generates a short-lived signed URL
- Logs an audit trail entry

### Example Success Response

```json
{
  "download_url": "https://signed-url"
}
```

### Errors

```
404 Report not found
403 Not allowed to access this report
400 Report not generated yet
410 Report expired please regenerate
```

---

## GET /reports/history

Retrieve all reports for the authenticated user.

### Behavior

- Returns reports ordered by most recent first
- Automatically marks expired reports
- Does not return reports belonging to other users

### Example Success Response

```json
[
  {
    "id": "report-uuid",
    "status": "completed",
    "requested_at": "2025-03-01T12:00:00Z",
    "expires_at": "2025-06-01T12:00:00Z"
  },
  {
    "id": "report-uuid",
    "status": "expired",
    "requested_at": "2025-01-01T12:00:00Z",
    "expires_at": "2025-04-01T12:00:00Z"
  }
]
```

---

## POST /reports/{report_id}/retry

Retry generation of a failed or expired report.

### Behavior

- Allowed only for reports with status `failed` or `expired`
- Enforces maximum retry attempts
- Resets report state
- Requeues report for processing

### Example Success Response

```json
{
  "id": "report-uuid",
  "status": "pending"
}
```

### Errors

```
404 Report not found
403 Not allowed to retry this report
400 Only failed or expired reports can be retried
429 Maximum retry attempts reached
```

---

## POST /reports/{report_id}/regenerate

Regenerate or re-enable a completed or expired report.

### Behavior

- If stored file exists, generates a new signed URL
- If file is missing, regenerates the report
- Extends expiration window

### Example Responses

```json
{
  "status": "available",
  "download_url": "https://signed-url"
}
```

```json
{
  "status": "regenerating"
}
```

### Errors

```
404 Report not found
403 Not allowed to regenerate this report
400 Invalid report state
429 Maximum attempts reached
```

---

## DELETE /reports/{report_id}

Delete a report and its associated file.

### Behavior

- Validates ownership
- Deletes stored PDF if present
- Removes report record from persistence

### Example Success Response

```json
{
  "message": "Report deleted successfully"
}
```

### Errors

```
404 Report not found
403 Not allowed to delete this report
```

---

## Report Contents

### Included Trip Data

Each report includes trips with:

- Trip date
- Purpose
- Miles driven
- Rate category
- Rate used
- Mileage reimbursement total

### Included Expense Data

Each report includes expenses with:

- Expense date
- Expense type (fuel, parking, notes, etc.)
- Expense amount

### Summary Totals

Reports include a summary section with:

```
total_miles
total_mileage_amount
total_expense_amount
grand_total
```

All totals are calculated using persisted trip and expense data.

---

## Notes & Constraints

- Reports expire after 90 days
- Signed download URLs are short-lived
- Reports cannot be modified once generated
- IRS mileage rates must be maintained externally

---

## Testing

There are too many test scenarios to fully list here.
All test cases validate that reimbursement totals are accurate to the cent and that reports remain consistent across retries and regenerations.

---

## Known Issues / Notes

- IRS mileage rates must be updated manually each year to reflect the latest official government rates  
- Report generation time depends on the volume of trips and expenses within the selected date range  
- Email delivery is dependent on external provider availability  
- Signed download URLs expire and must be regenerated if unused within their validity window  

