**Owner:** Daiduong Dinh

## Overview

This feature provides the backend functionality for the monthly analytics dashboard through the Web Portal and mobile app, allowing users to view trip category breakdowns, total miles driven, and grand total reimbursement for any month of the current year. It enables quick insights into trip data without generating a full PDF report.

This feature ensures:

- Monthly trip analytics with per-category trip counts
- Total miles and grand total reimbursement calculations
- Case-insensitive month name parsing (e.g. `"January"`, `"february"`)
- Analytics are always scoped to the **current year**
- All operations are scoped to the authenticated user

## Requirements Covered

### Functional

- **Analytics Dashboard**
  - Users can view a per-month breakdown of their trips divided into categories, total miles driven, and grand total reimbursement
  - Reduces the need to generate full PDF reports for quick monthly overviews

### Non-Functional

- Reuses the existing `data_builder.build()` pipeline to ensure consistency between analytics and PDF report data

---

## Analytics Endpoint

### GET `/reports/analytics/{month}`

Returns trip analytics for the authenticated user for a given month of the current year.

**Path Parameter**

| Parameter | Type   | Required | Notes                                                          |
|-----------|--------|----------|----------------------------------------------------------------|
| [month](cci:1://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_router.py:233:4-244:60)   | string | Yes      | Full month name (e.g. `"January"`, `"february"`) — case-insensitive |

**Behavior**

1. Parses the month name (case-insensitive) to a month number
2. Computes the first and last day of that month in the current year
3. Creates a temporary [Report](cci:2://file:///c:/VisualStudio/Velora/backend/app/modules/reports/models.py:16:0-32:73) object and calls `data_builder.build()` to aggregate trips and expenses for the user within that date range
4. Counts trips per category using `Counter`
5. Returns the analytics response

**Example Success Response**

```
200 OK
```

```json
{
  "category_counts": {
    "Business": 12,
    "Medical": 3,
    "Personal": 5
  },
  "total_miles": 1250.75,
  "grand_total": 812.99
}
```

Returns `{}` for [category_counts](cci:1://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_schemas.py:82:4-88:57) and `0.0` for totals if the user has no trips in the specified month.

**Errors**

| Status | Condition                               |
|--------|-----------------------------------------|
| `400`  | Invalid month name (e.g. `"NotAMonth"`) |
| `500`  | Failed to gather data from data builder |

---

## Error Handling

All endpoint exceptions are caught by the centralized [error_handler](cci:1://file:///c:/VisualStudio/Velora/backend/app/core/error_handler.py:32:0-170:18) decorator and mapped to HTTP status codes:

| Exception                      | HTTP Status | When Raised                                |
|-------------------------------|-------------|--------------------------------------------|
| [InvalidMonthAnalyticsError](cci:2://file:///c:/VisualStudio/Velora/backend/app/modules/reports/exceptions.py:39:0-40:35)  | `400`       | Month string cannot be parsed as a valid month |
| [InvalidDataAnalyticsError](cci:2://file:///c:/VisualStudio/Velora/backend/app/modules/reports/exceptions.py:42:0-43:60)   | `500`       | Data builder failed to aggregate trip data  |

---

## Permissions & Privacy

- **Authentication required** — all endpoints use `get_current_user` dependency
- **User-scoped data** — the [data_builder](cci:1://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_service.py:28:4-30:26) queries only trips belonging to the authenticated user

---

## Testing

Testing has been completed across three layers with comprehensive unit tests:

### Unit Tests — What's Covered

| Test File              | Tests | Coverage                                                                                       |
|------------------------|-------|------------------------------------------------------------------------------------------------|
| [test_service.py](cci:7://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_service.py:0:0-0:0)      | 4     | Success with category counts, invalid month, data builder failure, empty trips returning zero totals |
| [test_router.py](cci:7://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_router.py:0:0-0:0)       | 3     | Success (verifies service delegation and response fields), invalid month (400), data builder error (500) |
| [test_schemas.py](cci:7://file:///c:/VisualStudio/Velora/backend/tests/modules/reports/test_schemas.py:0:0-0:0)      | 4     | Valid response, missing fields validation error, category_counts is dict, integer-to-float coercion |

---

## Known Issues / Notes

- The analytics endpoint always scopes to the **current year** for a quick breakdown — use the pdf report builder to query past years
- The endpoint reuses [ReportDataBuilder](cci:2://file:///c:/VisualStudio/Velora/backend/app/modules/reports/data_builder.py:48:0-139:9) by constructing a temporary [Report](cci:2://file:///c:/VisualStudio/Velora/backend/app/modules/reports/models.py:16:0-32:73) object; no report is persisted to the database
