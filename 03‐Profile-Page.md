This feature covers the frontend Profile page experience, including profile data display, trip count summary, navigation actions, and profile editing flows.

**Owner:** Aseel Shaheen

## Overview
The Profile page FE presents authenticated user account information and personalization shortcuts. It fetches current user details and trip summary counts, displays them in a profile card, and provides navigation to profile editing and related personalization pages.

Current FE behavior includes:
- Fetching current user profile and trip counts on load
- Refreshing profile data when screen regains focus
- Redirecting to login if token is missing/invalid
- Showing loading, error, and retry states
- Navigating to Edit Profile, Reimbursement, and Vehicles pages

---

## Scope (Frontend Only)
Included:
- Profile tab screen behavior and UI states
- User/trip-count API integration
- Route navigation from profile actions
- Edit Profile form behavior and client-side validation

Not included:
- Backend auth/user implementation details
- Password hashing/security internals
- Vehicle/reimbursement feature internals beyond entry navigation

---

## Entry Points
- Profile tab route: `/(tabs)/profile`
- Registered in tabs layout as `profile`
- Edit route opened from profile: `/edit-profile`

---

## API Integration

### Endpoints Used by Profile Screen
- `GET /api/v1/auth/me` (current user)
- `GET /api/v1/trips/counts` (trip summary)

### Endpoint Used by Edit Profile
- `PATCH /api/v1/auth/me` (profile update)

### Headers
- `Authorization: Bearer <token>`
- `Content-Type: application/json`

### FE Data Types
User:
```json
{
  "id": "string",
  "email": "string",
  "full_name": "string | null",
  "username": "string | null",
  "is_active": true,
  "role": "string",
  "created_at": "string",
  "updated_at": "string"
}
```

TripCounts:
```json
{
  "total_trips": 0,
  "total_scheduled": 0
}
```

UserUpdatePayload:
```json
{
  "full_name": "string | null",
  "username": "string | null",
  "current_password": "string | null",
  "new_password": "string | null"
}
```

---

## Profile Screen Behavior
1. On mount, FE checks for token in memory token storage.
2. If missing token, user is redirected to login.
3. FE fetches user + trip counts in parallel.
4. Profile card displays:
   - Display name (`full_name` fallback to `email`, then `User`)
   - `total_trips`
   - `total_scheduled`
5. On focus return, FE refetches profile data to reflect recent edits.

### Profile Actions
- Edit profile button -> `/edit-profile`
- Reimbursement Rates row -> `/reimbursement`
- Vehicles row -> `/vehicles`

---

## Edit Profile Behavior
The Edit Profile screen allows updating:
- Full Name
- Username
- Password (optional change flow)

Email is shown as read-only.

### Save Rules
If changing password:
- `current_password` is required
- `new_password` and confirm must match
- `new_password` length must be at least 8 characters

If no fields changed:
- FE shows "No changes to save"

On successful save:
- FE updates local user state
- Clears password fields
- Shows success alert
- Navigates back to profile

---

## Validation and Error Handling

### Auth handling
- Missing token: immediate redirect to login
- Unauthorized response during fetch/save:
  - token is cleared
  - user redirected to login

### Loading and retry states
- Profile screen shows loading spinner while fetching
- Profile screen shows error message + "Try Again" button on failure
- Edit screen shows inline error banner when update fails

### Client-side validation alerts (Edit Profile)
- "Please enter your current password to change your password"
- "New passwords do not match"
- "New password must be at least 8 characters long"

---

## UI States
Profile screen:
- Loading
- Error + Retry
- Loaded profile card + action sections

Edit profile screen:
- Loading
- Editing
- Saving (button disabled + spinner)
- Error banner
- Success alert

---

## Testing Status
- No dedicated frontend test files were made.
- Current confidence is based on runtime implementation and service typing.

---

## Known Notes
- Token storage is in-memory only and not persisted across app restarts.
- ACCOUNT section rows are present visually but currently empty placeholders.
- No logout action is currently exposed on the profile page UI.