This feature defines how a user starts, ends, edits, cancels, and retrieves trips. Trip details (purpose, vehicle, mileage, geometry, addresses) are validated, encrypted, stored, and updated throughout the trip lifecycle.

**Owner:** Aseel Shaheen

## Overview
This feature covers the complete lifecycle of a trip:

- Start trip  
- End trip  
- Edit existing trips  
- Cancel active trips  
- Create manual (non-GPS) trips  
- Retrieve active or past trips  

Trip data includes:
- Encrypted start/end addresses  
- Purpose  
- Vehicle  
- Mileage (auto or manual)  
- Route geometry (optional)  
- Rate customization + category  
- Reimbursement totals  

This feature ensures:
- Only one active trip per user  
- Required details must be provided  
- Addresses and geometry are always encrypted (NF2)  
- Mileage and totals remain accurate (NF12)  
- Trip data is always owned by the authenticated user  

---

## Requirements Covered
### Functional
- **R3 – Prompting for Trip Details**
  - User can manually start/end trips
  - Trip details are collected at each stage
  - Trip summary reflects distance, purpose, reimbursement, etc.

### Non-Functional
- **NF2:** Addresses and geometry must never be stored plaintext  
- **NF12:** Totals accurate to the cent  

---

## Architecture & Design

### [Class Diagram](https://drive.google.com/file/d/1ogGmX-e7VcCy8nKRdkOEO6jhOOqC4fwe/view?usp=sharing)
<img width="2200" height="900" alt="Sprint2_Class_Diagram drawio (1)" src="https://github.com/user-attachments/assets/b47beb9c-840e-4201-8a6a-63b374107910" />

### Address & Geometry Encryption
- `encrypt_address()` ensures no plaintext location is stored (NF2)
- `encrypt_geometry()` protects route details

### Trip Ownership
All trip queries and mutations enforce:
```
trip.user_id == current_user.id
```

---

# Trip Endpoints

## POST /trips  
Start a new active trip.

### Request Body (CreateTripDTO)
```
{
  "start_address": "123 Main St",
  "purpose": "Client meeting",
  "vehicle": "Toyota Camry",
  "rate_customization_id": "96c4...",
  "rate_category_id": "59a7..."
}
```

### Field Requirements
| Field | Required | Rules |
|--------|----------|--------|
| start_address | Yes | Cannot be empty; will be encrypted |
| purpose | No | Optional |
| vehicle | No | Optional |
| rate_customization_id | Yes | Must belong to user (or IRS) |
| rate_category_id | Yes | Must belong to the customization |

### Behavior
- Validates no active trip exists
- Encrypts start address
- Loads category to set reimbursement rate
- Creates trip with `status = active`

### Example Success Response
```
200 OK
{
  "id": "trip-uuid",
  "status": "active",
  "start_address": "123 Main St",
  "end_address": null,
  "geometry": null,
  "purpose": "Client meeting",
  "vehicle": "Toyota Camry",
  "miles": null,
  "reimbursement_rate": 0.67,
  "mileage_reimbursement_total": null,
  "expense_reimbursement_total": 0.0,
  "total_reimbursement": 0.0,
  "started_at": "...",
  "ended_at": null,
  "updated_at": "...",
  "rate_customization_id": "96c4...",
  "rate_category_id": "59a7...",
  "expenses": []
}
```

### Errors
```
400 Start address is required
409 You already have an active trip
404 Rate customization not found or not accessible to user
404 Rate category not found
400 Category does not belong to this customization
```

---

## POST /trips/manual  
Create a completed trip manually (for past trips).

### Request Body (ManualCreateTripDTO)
```
{
  "start_address": "A",
  "end_address": "B",
  "started_at": "2025-02-12T18:00:00Z",
  "ended_at": "2025-02-12T19:00:00Z",
  "miles": 13.4,
  "geometry": "encrypted geometry",
  "rate_customization_id": "96c4...",
  "rate_category_id": "59a7...",
  "expenses": [
    { "type": "Parking", "amount": 15.00 }
  ]
}
```

### Field Requirements
| Field | Required | Rules |
|--------|----------|--------|
| start_address | Yes | Cannot be empty |
| end_address | Yes | Cannot be empty |
| miles | Yes | Must be > 0 |
| started_at | Yes | ISO datetime |
| ended_at | Yes | Must be after started_at |
| geometry | No | Optional |
| expenses | No | Optional |

### Behavior
- Encrypts both addresses + geometry  
- Validates customization/category  
- Computes reimbursement immediately  
- Saves expenses if provided  
- Saves trip with `status = completed`  

### Errors
```
400 Start address is required
400 End address is required
400 Miles must be greater than 0
400 End time must be after start time
404 Rate customization not found
404 Rate category not found
400 Category does not belong to this customization
```

---

## PATCH /trips/{trip_id}/end  
Ends an active trip.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| trip_id | UUID | Yes | Must belong to the authenticated user |

### Request Body (EndTripDTO)
```
{
  "end_address": "456 Market St",
  "geometry": "encrypted geometry",
  "distance_meters": 23000.5
}
```

### Field Requirements
| Field | Required | Rules |
|--------|----------|--------|
| end_address | Yes | Cannot be empty; encrypted |
| geometry | Yes | Must be encrypted string |
| distance_meters | Yes | Must be ≥ 0 |

### Behavior
- Encrypts end address  
- Encrypts geometry  
- Converts meters → miles  
- Calculates mileage reimbursement  
- Marks trip as completed  

### Example Success Response
```
200 OK
{
  "id": "...",
  "status": "completed",
  "start_address": "...",
  "end_address": "...",
  "geometry": "...",
  "purpose": "...",
  "vehicle": "...",
  "miles": 14.29,
  "reimbursement_rate": 0.67,
  "mileage_reimbursement_total": 9.5743,
  "expense_reimbursement_total": 0.0,
  "total_reimbursement": 9.5743,
  "started_at": "...",
  "ended_at": "...",
  "updated_at": "...",
  "rate_customization_id": "...",
  "rate_category_id": "...",
  "expenses": []
}
```

### Errors
```
400 End address is required
400 Distance must be non-negative
400 Trip already ended
400 Cannot end a cancelled trip
404 Trip not found or not owned by user
```

---

## PATCH /trips/{trip_id}  
Edit an existing trip.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| trip_id | UUID | Yes | Must belong to the user |

### Request Body (EditTripDTO)
Possible fields (all optional):

Update only purpose:
```
{
  "purpose": "Updated meeting"
}
```

Update only miles:
```
{
  "miles": 10.5
}
```

Update category + customization:
```
{
  "rate_customization_id": "uuid",
  "rate_category_id": "uuid"
}
```

Or multiple:
```
{
  "vehicle": "Honda Civic",
  "miles": 12.0
}
```

### Field Requirements
| Field | Rules |
|--------|--------|
| purpose | Optional; updated **if provided** |
| vehicle | Optional; updated **if provided** |
| miles | Optional; must be ≥ 0 **if provided** |
| rate_customization_id | Optional; must belong to user **if provided** |
| rate_category_id | Optional; must belong to customization **if provided** |

### Behavior
- Updating miles triggers reimbursement recalculation  
- Updating category updates rate + totals  
- Handles customization/category validation  

### Errors
```
400 Miles must be non-negative
404 Category not found
404 Rate customization not found
400 Category does not belong to this customization
```

---

## PATCH /trips/{trip_id}/cancel  
Cancel an active trip.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| trip_id | UUID | Yes | Must belong to the user |

### Behavior
- Only active trips can be cancelled  
- Marks trip as cancelled  
- Records end timestamp  

### Errors
```
400 Only active trips can be cancelled
404 Trip not found
```

---

## GET /trips/active  
Gets the current active trip.

### Success Response
```
200 OK
{
  "id": "...",
  "status": "active"
}
```

### Errors
```
404 No active trip found
```

---

## GET /trips/{trip_id}

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| trip_id | UUID | Yes | Must belong to user |

### Errors
```
404 Trip doesn't exist or not owned by user
```

---

## GET /trips  
Returns all trips for the authenticated user.

### Success Response
```
200 OK
[
  { "id": "...", "status": "completed", ... },
  { "id": "...", "status": "cancelled", ... }
]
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
If miles or rate category changes:
```
Recalculate total
```

---

## Testing
There are too many scenarios to fully list here.  
Testing for this feature has already been completed, including validation rules, encryption behavior, category/customization validation, and trip state transitions.

---

## Known Issues / Notes
- IRS mileage rates must be updated manually each year to reflect accurate reimbursement calculations.
