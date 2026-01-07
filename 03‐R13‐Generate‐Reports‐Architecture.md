# Reports Generation System – Internal Architecture

This document describes the internal architecture and background processing mechanisms used to generate reimbursement reports asynchronously.

The Reports Generation System is designed to be scalable, fault-tolerant, and secure, ensuring reliable report delivery even under failure conditions.

---

## Scope

This document covers:

- Asynchronous report generation flow
- Background worker behavior
- Queue-based processing
- Secure storage and access
- Email notification delivery
- Retry and failure handling
- Ports and adapters architecture

This document intentionally excludes user-facing API behavior, which is documented separately in the R13 Feature Specification.

---

## High-Level Architecture

The Reports Generation System follows a hexagonal (ports and adapters) architecture.

Core layers include:

- API Layer (FastAPI)
- Application Service Layer (`ReportsService`)
- Background Worker (SQS consumer)
- Infrastructure Adapters
- External Services (S3, Email Provider)

All external dependencies are accessed through defined ports to allow easy replacement and testing.

---

## Asynchronous Report Generation Flow

Report generation is performed asynchronously to prevent long-running requests in the API layer.

### High-Level Flow

1. User requests report generation
2. Report record is created with `status = pending`
3. Report ID is sent to the queue
4. Background worker receives message
5. Worker generates report
6. PDF is stored securely
7. Report is marked completed
8. User is notified via email

---

## Queue-Based Processing (SQS)

### Message Payload

```json
{
  "report_id": "uuid"
}
```

### Queue Behavior

- Messages are processed one at a time
- Visibility timeout: 60 seconds
- Maximum receive attempts: 3
- Messages are deleted only after successful processing

If a message exceeds the maximum receive count, the report is marked as failed.

---

## Background Worker Responsibilities

The background worker is responsible for:

- Polling the queue
- Loading report records
- Enforcing idempotency
- Aggregating report data
- Rendering PDF output
- Storing the generated file
- Updating report status
- Sending notifications
- Handling failures gracefully

---

## Worker Processing Steps

1. Receive message from queue
2. Load report from database
3. If report does not exist, discard message
4. If report already completed, discard message
5. Mark report as `processing`
6. Aggregate trip and expense data
7. Render PDF report
8. Store PDF in secure storage
9. Update report status to `completed`
10. Set expiration timestamp
11. Send completion email
12. Delete message from queue

---

## Data Aggregation

### Trip Data Included

- Trip date
- Purpose
- Miles driven
- Rate category
- Rate used
- Mileage reimbursement total

### Expense Data Included

- Expense date
- Expense type
- Expense amount

Aggregation logic ensures all financial totals are accurate to the cent.

---

## PDF Rendering

PDF generation is handled by a dedicated renderer component.

### Responsibilities

- Apply consistent formatting
- Render summary totals
- Render trip tables
- Render expense tables
- Produce print-ready output

PDFs are generated entirely in memory and never written to disk.

---

## Storage Architecture (S3)

### File Naming Convention

```
report_<report_id>.pdf
```

### Storage Rules

- Files are private by default
- Files are never publicly accessible
- Access is granted via signed URLs
- Signed URLs have a short expiration time
- Reports expire after 90 days

If a file is missing when accessed, the report is marked as expired.

---

## Email Notification Flow

Email notifications are sent for the following events:

### Report Completed

Triggered when:
- Report status transitions to `completed`

Email includes:
- User name
- Report period
- Secure download link
- Expiration notice

### Report Failed

Triggered when:
- Report status transitions to `failed`

Email includes:
- Report period
- Retry link

Emails never include:
- Financial breakdowns
- Embedded files
- Sensitive internal identifiers

---

## Ports and Adapters

The system uses ports to decouple business logic from infrastructure.

---

### QueuePort

```python
send(report_id: str) -> None
```

**Adapter:** `SQSReportQueueAdapter`

Used to enqueue report generation requests.

---

### StoragePort

```python
save(report_id: UUID, file_bytes: bytes) -> str
exists(key: str) -> bool
get_signed_url(key: str, expires_in: int) -> str
delete(key: str) -> bool
```

**Adapter:** `S3ReportStorageAdapter`

Used for secure report storage and retrieval.

---

### NotificationPort

```python
notify_report_completed(user, report, download_url) -> bool
notify_report_failed(user, report) -> bool
```

**Adapter:** `EmailNotificationAdapter`

Used to deliver report-related email notifications.

---

## Failure Handling & Retry Matrix

| Scenario | System Response |
|-------|----------------|
| Worker crash | Message retried automatically |
| PDF rendering failure | Report marked failed |
| Storage failure | Report marked failed |
| Email failure | Logged, report remains completed |
| Queue retry limit exceeded | Report marked failed |
| File missing | Report marked expired |

---

## Stuck Report Cleanup

Reports stuck in `processing` for more than 30 minutes are considered failed.

Cleanup occurs:
- On worker startup
- Periodically at runtime

Affected reports are marked failed and users are notified when applicable.

---

## Audit Trail Integration

The system records audit events for:

- Report requested
- Report generated
- Report failed
- Report downloaded

These logs support compliance, debugging, and traceability.

---

## Security Considerations

- Reports are scoped to authenticated users
- Signed URLs expire automatically
- Files are never public
- Email payloads avoid sensitive data
