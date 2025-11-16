This feature controls how mileage reimbursement rates are configured, stored, validated, and applied across all trip workflows

**Owner:** Aseel Shaheen

## Overview
Mileage reimbursement is determined using **Rate Customizations** (mileage tables) and **Rate Categories** (rows inside the table).  
Each category defines a `cost_per_mile` that is used in the formula:

```
mileage_reimbursement_total = miles * reimbursement_rate
```

This feature ensures:
- Users always receive accurate reimbursement calculations  
- IRS standard rate tables are available but **immutable**  
- Custom mileage tables can be created/edited by users  
- All totals are accurate to the cent (NF12)  
- Mileage tables and categories always match configuration (NF11)  
- No plaintext addresses stored anywhere (NF2)

Mileage rate selection directly affects trip totals during:
- Trip start  
- Trip end  
- Trip edit  
- Manual trip creation  

---

## Requirements Covered
### Functional
- **R2 – Mileage Reimbursement Calculation**

### Non-Functional
- **NF2:** Addresses never stored in plaintext  
- **NF11:** Mileage rates must always match configured tables  
- **NF12:** Totals must be accurate to the cent  

---

## Architecture & Design

### [Class Diagram](https://drive.google.com/file/d/1ogGmX-e7VcCy8nKRdkOEO6jhOOqC4fwe/view?usp=sharing)
<img width="2200" height="900" alt="Sprint2_Class_Diagram drawio (1)" src="https://github.com/user-attachments/assets/b47beb9c-840e-4201-8a6a-63b374107910" />

### IRS Customization Handling
- IRS standard rates belong to system user: `system@irs.gov`
- Users **can read** IRS custom rates
- Users **cannot** modify/delete IRS tables or categories  

---

# Rate Customizations Endpoints

## POST /rate-customizations  
Create a new mileage rate table.

### Request Body (CreateRateCustomizationDTO)
```
{
  "name": "Company Rates 2025",
  "description": "Corporate reimbursement policy",
  "year": 2025
}
```

### Field Requirements
| Field | Type | Required | Notes |
|-------|-------|----------|--------|
| name | string | Yes | Must not be empty; Name must be unique per-user |
| description | string | No | Optional |
| year | int | Yes | Must be valid year |

### Example Success Response
```
201 Created
{
  "id": "96c4f8c3-8e1e-4e1f-ae32-22a342fae81c",
  "name": "Company Rates 2025",
  "year": 2025,
  "created_at": "2025-02-01T18:22:11Z"
}
```

### Errors
```
400 Name is required
400 A rate customization with this name already exists for this user
```

---

## GET /rate-customizations  
Fetches all customizations for the authenticated user.

### Response
```
200 OK
[
  {
    "id": "...",
    "name": "IRS 2025 Standard Rate",
    "year": 2025,
    "created_at": "2025-01-02T12:00:00Z"
  },
  {
    "id": "...",
    "name": "Company Rates 2024",
    "year": 2024,
    "created_at": "2024-05-15T10:44:00Z"
  }
]
```

---

## GET /rate-customizations/{customization_id}

### Path Parameter
| Param | Type | Required | Notes |
|--------|-------|----------|--------|
| customization_id | UUID | Yes | Must belong to user OR be IRS |

### Example Response
```
200 OK
{
  "id": "...",
  "name": "Company Rates 2025",
  "year": 2025,
  "created_at": "2025-02-01T18:22:11Z"
}
```

### Errors
```
404 Customization not found
```

---

## PATCH /rate-customizations/{customization_id}

Updates a customization.  
All fields are optional — send only the fields you want to update.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| customization_id | UUID | Yes | Must belong to the authenticated user. IRS customizations cannot be edited. |

### Example Requests

Update description:
```
{
  "description": "New description"
}
```

Update name and year:
```
{
  "name": "Updated Table Name",
  "year": 2026
}
```

Update multiple fields:
```
{
  "name": "Updated Rate Table",
  "description": "Updated notes",
  "year": 2026
}
```

### Field Requirements
| Field | Rules |
|--------|--------|
| name | Optional; cannot be empty if provided |
| description | Optional |
| year | Optional; must be a valid integer if provided |

### Example Success Response
```
200 OK
{
  "id": "...",
  "name": "Updated Rate Table",
  "year": 2026,
  "created_at": "2025-02-01T18:22:11Z"
}
```

### Errors
```
400 name cannot be empty
400 A rate customization with this name already exists for this user
400 IRS standard rates cannot be modified
404 Customization not found
```

---

## DELETE /rate-customizations/{customization_id}

Deletes a user-owned rate customization.  
IRS customizations cannot be deleted.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| customization_id | UUID | Yes | Must belong to the authenticated user. IRS customizations cannot be deleted and will return an error. |

### Response
```
204 No Content
```

### Errors
```
400 IRS standard rates cannot be deleted
404 Customization not found
```

---

# Rate Categories Endpoints

## POST /rate-customizations/{customization_id}/categories  
Create a new category inside the selected customization.

### Request Body (CreateRateCategoryDTO)
```
{
  "name": "Business",
  "cost_per_mile": 0.67
}
```

### Field Requirements
| Field | Rules |
|--------|--------|
| name | Required; non-empty; unique per customization |
| cost_per_mile | Required; must be > 0 |

### Example Success Response
```
200 OK
{
  "id": "59a7...",
  "name": "Business",
  "cost_per_mile": 0.67,
  "created_at": "2025-02-01T18:30:10Z",
  "rate_customization_id": "96c4..."
}
```

### Errors
```
400 Name is required
400 Cost per mile must be a positive number
400 A rate category with this name already exists for this customization
400 Cannot add categories to IRS standard rates
404 Customization not found or not owned by user
```

---

## GET /rate-customizations/{customization_id}/categories

Returns all categories defined under the specified rate customization.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| customization_id | UUID | Yes | Must belong to the authenticated user or be an IRS customization. |

### Success Response
```
200 OK
[
  {
    "id": "...",
    "name": "Business",
    "cost_per_mile": 0.67,
    "created_at": "2025-02-01T18:30:10Z",
    "rate_customization_id": "UUID"
  },
  {
    "id": "...",
    "name": "Medical",
    "cost_per_mile": 0.20,
    "created_at": "2025-02-01T18:31:20Z",
    "rate_customization_id": "UUID"
  }
]
```

### Errors
```
404 Customization not found or not accessible to user
```

---

## GET /rate-customizations/{customization_id}/categories/{category_id}

Retrieves a single rate category.

#### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| customization_id | UUID | Yes | Must correspond to the category’s parent customization. |
| category_id | UUID | Yes | Must exist under the given customization. |

### Success Response
```
200 OK
{
  "id": "...",
  "name": "Business",
  "cost_per_mile": 0.67,
  "created_at": "2025-02-01T18:30:10Z",
  "rate_customization_id": "UUID"
}
```

### Errors
```
404 Category not found
404 Category not accessible to user
```

---

## PATCH /rate-customizations/{customization_id}/categories/{category_id}

Updates an existing category.  
**All fields are optional.**  
Send only the fields that need to be changed.

### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| customization_id | UUID | Yes | Must be the parent customization of the category. |
| category_id | UUID | Yes | Must belong to the customization. |

### Example Request Bodies

Update the name:
```
{
  "name": "Premium Business"
}
```

Update the cost:
```
{
  "cost_per_mile": 0.75
}
```

Update both:
```
{
  "name": "Updated Business",
  "cost_per_mile": 0.70
}
```

### Field Requirements
| Field | Rules |
|--------|--------|
| name | Optional; non-empty; must be unique within customization |
| cost_per_mile | Optional; must be > 0 |

### Example Success Response
```
200 OK
{
  "id": "...",
  "name": "Premium Business",
  "cost_per_mile": 0.75,
  "created_at": "2025-02-01T18:30:10Z",
  "rate_customization_id": "UUID"
}
```

### Errors
```
400 Name cannot be empty
400 Cost per mile must be a positive number
400 Cannot modify IRS standard rate categories
400 A rate category with this name already exists for this customization
404 Category not found or not accessible to user
```

---

## DELETE /rate-customizations/{customization_id}/categories/{category_id}

Deletes a rate category.

### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| customization_id | UUID | Yes | Must be the parent customization. |
| category_id | UUID | Yes | Must exist and belong to the customization. |

### Response
```
204 No Content
```

### Errors
```
400 Cannot delete IRS standard rate categories
404 Category not found or not accessible to user
```

---

# How Reimbursement is Applied in Trips

### When starting a trip
```
trip.reimbursement_rate = category.cost_per_mile
```

### When ending a trip
```
trip.mileage_reimbursement_total = miles * reimbursement_rate
```

### When editing a trip  
If miles or rate category change:
```
Recalculate total
```

---

## Testing
There are too many test scenarios to fully list here.  
Testing for this feature has already been completed, including validation logic, rate selection, IRS immutability checks, and reimbursement accuracy across all trip flows.

---

## Known Issues / Notes
- IRS mileage rates must be updated manually each year to reflect the latest official government rates. 
