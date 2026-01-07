
This document describes the system-wide audit trail implementation that satisfies **NF4**:

> Configuration changes (rate table edits, exports, report generations) must be logged with who / what / when (UTC).

The audit trail provides traceability, accountability, and compliance across all critical system operations.

---

## Scope

The audit trail applies to:

- Report generation and downloads
- Rate customization and rate category changes
- Trip lifecycle events
- Manual data changes
- System-generated actions
- Failure and retry events

This is a **cross-cutting concern** and is used by multiple features throughout the system.

---

## Audit Trail Model

Audit records are persisted in the `audit_trails` table.

### Core Fields

| Field | Purpose |
|---|---|
| `id` | Unique audit record identifier |
| `user_id` | Actor responsible for the action (nullable for system actions) |
| `action` | Enumerated action type |
| `resource` | Logical resource name |
| `resource_id` | Identifier of affected resource |
| `timestamp` | UTC timestamp of action |
| `details` | Human-readable description |
| `success` | Whether the action succeeded |
| `error_message` | Failure reason (if applicable) |

### Timestamp Guarantees

- Stored using `timezone=True`
- Defaulted via database `NOW()`
- Always recorded in **UTC**

This ensures consistent temporal ordering and audit accuracy.

---

## Audit Action Enumeration

All auditable events are explicitly enumerated.

### Report Actions

- `REPORT_REQUESTED`
- `REPORT_GENERATED`
- `REPORT_FAILED`
- `REPORT_DOWNLOADED`

### Trip Actions

- `TRIP_STARTED`
- `TRIP_COMPLETED`
- `TRIP_CANCELLED`
- `TRIP_MANUAL_CREATED`
- `TRIP_UPDATED`

### Rate Customization Actions

- `RATE_CUSTOMIZATION_CREATED`
- `RATE_CUSTOMIZATION_UPDATED`
- `RATE_CUSTOMIZATION_DELETED`

### Rate Category Actions

- `RATE_CATEGORY_CREATED`
- `RATE_CATEGORY_UPDATED`
- `RATE_CATEGORY_DELETED`

This strict enumeration prevents ambiguous or untracked changes.

---

## Who / What / When Mapping (NF4 Compliance)

| NF4 Requirement | Implementation |
|---|---|
| Who | `user_id` |
| What | `action`, `resource`, `resource_id` |
| When | `timestamp` (UTC) |
| Result | `success`, `error_message` |
| Context | `details` |

---

## Audit Trail Service

All audit logging is centralized through `AuditTrailService`.

### Responsibilities

- Construct audit records
- Enforce consistent structure
- Persist audit entries reliably
- Provide convenience methods for common actions

### Example Usage

```python
await audit_service.log_action(
    user_id=user_id,
    action=AuditAction.RATE_CATEGORY_UPDATED,
    resource="rate_category",
    resource_id=str(category_id),
    details="Updated rate category cost per mile"
)
```

---

## Feature Integration Examples

### Rate Customization Changes

- Creation, updates, and deletion of rate customizations
- IRS standard rates are immutable and attempts are rejected
- All successful mutations are logged

### Rate Category Changes

- Creation, updates, and deletion
- Duplicate and invalid operations are rejected
- Successful changes produce audit entries

### Report Lifecycle

- Report requested
- Report generated
- Report failed
- Report downloaded

Each transition produces a corresponding audit trail entry.

---

## System and Failure Events

Audit logging is also performed for:

- Background worker failures
- Report generation timeouts
- Retry exhaustion
- Cleanup of stuck reports

Failures are logged with:

- `success = false`
- Descriptive `error_message`
- Optional diagnostic `details`

---

## Access to Audit Data

### User-Level Access

Users can retrieve their own audit history:

- `/audit-trails/me`
- Filtered automatically by `user_id`

### Resource-Level Access

Audit entries can be retrieved by resource and resource ID for traceability.

---

## Security Considerations

- Audit records are append-only
- Users cannot modify audit entries
- Sensitive data is not stored in audit logs
- Audit access is restricted to authorized users

---

## Reliability Guarantees

- Audit logging is synchronous for critical operations
- Failures to log do not block primary business flows
- Logging failures are captured in application logs

---

## Summary

The audit trail implementation fully satisfies **NF4** by recording:

- **Who** performed an action
- **What** action occurred
- **When** it occurred (UTC)
- **Whether** it succeeded or failed
