This feature defines how users create, edit, delete, and retrieve expenses for a specific trip. Expense details (type, amount) are validated, stored, and reflected immediately in the trip’s total reimbursement.

**Owner:** Aseel Shaheen  
**Status:** In Progress  
(Backend expense CRUD + trip total updates completed. Receipt uploads and file storage not implemented yet.)

## Overview
This feature covers the full lifecycle of a trip expense:

- Add an expense to a trip  
- Retrieve all expenses for a trip  
- Retrieve a single expense  
- Edit an expense  
- Delete an expense  
- Automatically update the trip’s total reimbursement  

Expense data includes:

- Type (Parking, Toll, etc.)  
- Amount  
- Parent trip  
- Auto-updated reimbursement totals  

This feature ensures:

- Expense types are unique per trip  
- Amounts must always be positive  
- Trips must belong to the authenticated user  
- Totals remain accurate (NF12)  
- Expenses are tied directly to the trip lifecycle  

---

## Requirements Covered
### Functional
- **R12 – Toll and Parking Expenses Data Storage** *(In Progress)*  
  - Users can add, edit, delete expenses tied to trips  
  - Totals are updated in real time  
  - Receipt upload/storage to be added in a future sprint  

### Non-Functional
- **NF12:** Totals accurate to the cent  
---

## Architecture & Design

### [Class Diagram](https://drive.google.com/file/d/1ogGmX-e7VcCy8nKRdkOEO6jhOOqC4fwe/view?usp=sharing)
<img width="2200" height="900" alt="Sprint2_Class_Diagram drawio (1)" src="https://github.com/user-attachments/assets/b47beb9c-840e-4201-8a6a-63b374107910" />

### Expense Rules
- Each trip can only have **one expense per type**  
- Expense amounts must be **positive**  
- Trip totals are recalculated after **every** expense update  

### Trip Ownership
All operations enforce:
```
expense.user_id == current_user.id
```

---

# Expense Endpoints

## POST /trips/{trip_id}/expenses  
Create a new expense for a trip.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|-------|----------|--------|
| trip_id | UUID | Yes | Must belong to the authenticated user |

### Request Body (CreateExpenseDTO)
```
{
  "type": "Parking",
  "amount": 15.00
}
```

### Field Requirements
| Field | Required | Rules |
|--------|----------|--------|
| type | Yes | Cannot be empty; unique per trip; normalized to capitalized form |
| amount | Yes | Must be > 0 |

### Behavior
- Validates trip ownership  
- Ensures type is unique for this trip  
- Saves the expense  
- Automatically updates trip `expense_reimbursement_total`  
- Returns the created expense  

### Example Success Response
```
200 OK
{
  "id": "expense-uuid",
  "trip_id": "trip-uuid",
  "type": "Parking",
  "amount": 15.00,
  "created_at": "2025-02-12T18:30:10Z"
}
```

### Errors
```
404 Trip not found or not owned by user
400 Type is required
400 Amount must be positive
400 An expense with this type already exists for the trip
```

---

## GET /trips/{trip_id}/expenses  
Returns all expenses for the specified trip.

### Path Parameter
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| trip_id | UUID | Yes | Must belong to the user |

### Example Success Response
```
200 OK
[
  {
    "id": "uuid",
    "trip_id": "uuid",
    "type": "Parking",
    "amount": 15.00,
    "created_at": "..."
  },
  {
    "id": "uuid",
    "trip_id": "uuid",
    "type": "Toll",
    "amount": 5.50,
    "created_at": "..."
  }
]
```

### Errors
```
404 Trip not found or not owned by user
```

---

## GET /trips/{trip_id}/expenses/{expense_id}  
Retrieve a single expense.

### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| trip_id | UUID | Yes | Trip must belong to user |
| expense_id | UUID | Yes | Expense must belong to user |

### Example Success Response
```
200 OK
{
  "id": "uuid",
  "trip_id": "uuid",
  "type": "Parking",
  "amount": 15.00,
  "created_at": "..."
}
```

### Errors
```
404 Expense not found or not owned by user
```

---

## PATCH /trips/{trip_id}/expenses/{expense_id}  
Edit an existing expense.

### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| trip_id | UUID | Yes | Must belong to user |
| expense_id | UUID | Yes | Must belong to user |

### Request Body (EditExpenseDTO)
Possible fields (all optional):
```
{
  "type": "Toll"
}
```
Or:
```
{
  "amount": 7.50
}
```
Or both:
```
{
  "type": "Parking",
  "amount": 20.00
}
```

### Field Requirements
| Field | Rules |
|--------|--------|
| type | Optional; cannot be empty **if provided**; must remain unique for trip |
| amount | Optional; must be > 0 **if provided** |

### Behavior
- Updates expense  
- Recalculates trip totals  
- Rejects duplicate types  
- Returns updated expense  

### Example Success Response
```
200 OK
{
  "id": "uuid",
  "trip_id": "uuid",
  "type": "Parking",
  "amount": 20.00,
  "created_at": "..."
}
```

### Errors
```
400 Type cannot be empty
400 Amount must be positive
400 An expense with this type already exists for the trip
404 Expense not found or not owned by user
```
---

## DELETE /trips/{trip_id}/expenses/{expense_id}

### Path Parameters
| Parameter | Type | Required | Notes |
|-----------|------|----------|--------|
| trip_id | UUID | Yes | Must belong to the user |
| expense_id | UUID | Yes | Must belong to the user |

### Behavior
- Deletes the expense  
- Recalculates the trip’s total expense reimbursement  

### Response
```
204 No Content
```

### Errors
```
404 Expense not found or not owned by user
```

---

# How Expense Totals Affect Trips

### When creating or editing an expense
```
trip.expense_reimbursement_total = sum(expenses.amount)
trip.total_reimbursement = mileage_reimbursement_total + expense_reimbursement_total
```

### When deleting an expense
```
Recalculate total
```

---

## Testing

There are too many scenarios to fully list here. Testing for this feature has already been completed, including validation rules for type and amount, uniqueness checks per trip, accurate recalculation of trip totals after every expense change, ownership validation to ensure users can only modify their own expenses, and full error-handling coverage for all endpoints.


---

## Known Issues / Notes
- Receipt upload & cloud storage not implemented yet  
