This feature controls how trip-related notifications are generated, stored, delivered, and managed in the backend across trip activity workflows.

**Owner:** Aseel Shaheen

## Overview
Trip Notifications in BE currently support:
- Reminder when user starts moving and has no active trip
- Reminder when user stops moving and likely has an active trip
- Notification inbox retrieval with unread count
- Marking notifications as read
- Push delivery through Expo device tokens

Trip notification records are persisted first, then push delivery is attempted.  
Delivery result updates notification send status metadata.

This feature ensures:
- Notifications are user-scoped and authenticated
- Reminder events are tied to trip context when available
- Push delivery failures do not lose the notification record
- Device tokens are deduplicated and validated
- No plaintext trip addresses are stored in notification payloads

---

## Requirements Covered
### Functional
- Trip start reminder event handling
- Trip stop reminder event handling
- Notification inbox retrieval
- Mark-as-read workflow
- Device token registration for push delivery

### Non-Functional
- Authenticated access on all notification endpoints
- Failure-tolerant delivery pipeline (persist first, then send)
- Push token format validation and duplicate-token protection

---

## Architecture & Design

### Notification Types
Supported enum values in BE:
- trip_started
- trip_ended
- trip_stop_reminder
- trip_start_reminder
- scheduled_trip_started
- scheduled_trip_ended

Currently active in runtime reminder flow:
- trip_start_reminder
- trip_stop_reminder

Planned/placeholder:
- Scheduled trip started/ended notifications exist in service methods but are not actively wired into live trip start/end logic yet.

### Data Model Summary
Notification stores:
- id, user_id, type, title, message
- status (pending, sent, failed, read)
- push_sent (boolean)
- read_at timestamp
- optional trip_id
- created_at, updated_at

UserDeviceToken stores:
- id, user_id, device_token, device_type
- is_active, created_at, updated_at

### Delivery Flow
1. API/service creates notification with pending status.
2. Notification is saved to DB.
3. Expo adapter sends push to active user device tokens.
4. push_sent is updated based on send outcome.
5. In-memory returned status is set to:
- sent when push succeeds
- failed when push fails or no usable token exists

---

# Trip Notifications Endpoints

Base prefix:
/api/v1/notifications

## POST /device-token
Registers or re-activates a device token for push notifications.

### Request Body (RegisterDeviceTokenDTO)
~~~json
{
  "device_token": "ExponentPushToken[xxxxxxxxxxxxxxxxxxxxxx]",
  "device_type": "ios"
}
~~~

### Field Requirements
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| device_token | string | Yes | Must not be empty |
| device_type | string | Yes | Platform label (e.g., ios/android) |

### Example Success Response
~~~json
200 OK
{
  "message": "Device token registered successfully",
  "device_token_id": "UUID"
}
~~~

### Errors
~~~text
400 Device token cannot be empty
409 Device token is already registered to another user
500 Device token registration failed: <reason>
~~~

---

## GET /
Fetches notifications for authenticated user.

### Query Parameters
| Param | Type | Required | Default | Notes |
|------|------|----------|---------|-------|
| limit | int | No | 50 | Max records returned |
| unread_only | bool | No | false | If true, only unread notifications |

### Example Success Response
~~~json
200 OK
{
  "notifications": [
    {
      "id": "UUID",
      "type": "trip_stop_reminder",
      "title": "Don't forget to stop your trip!",
      "message": "It looks like you've stopped moving. Don't forget to end your current trip to ensure accurate mileage tracking.",
      "status": "sent",
      "push_sent": true,
      "read_at": null,
      "trip_id": "UUID",
      "created_at": "2026-03-30T14:22:11Z"
    }
  ],
  "unread_count": 1
}
~~~

### Errors
~~~text
404 Failed to retrieve notifications: <reason>
~~~

---

## PATCH /mark-read
Marks selected notifications as read for current user.

### Request Body (MarkNotificationReadDTO)
~~~json
{
  "notification_ids": [
    "UUID-1",
    "UUID-2"
  ]
}
~~~

### Example Success Response
~~~json
200 OK
{
  "message": "Marked 2 notifications as read",
  "updated_count": 2
}
~~~

### Errors
~~~text
400 No notification IDs provided
500 Failed to update notifications: <reason>
~~~

---

## POST /events/user-stopped-moving
Processes user stopped moving event and sends trip-stop reminder when trip context exists.

### Request Body (UserStoppedMovingEventDTO)
~~~json
{
  "trip_id": "UUID-optional"
}
~~~

If trip_id is not provided:
- Service attempts to resolve active trip for user
- If no active trip is found, event exits without creating/sending notification

### Example Success Response
~~~json
200 OK
{
  "message": "User stopped moving event processed successfully"
}
~~~

### Errors
~~~text
502 Notification processing failed: <reason>
500 Unexpected server error
~~~

---

## POST /events/user-started-moving
Processes user started moving event and sends trip-start reminder only if user has no active trip.

### Request Body
No body required.

### Behavior
- If active trip exists: no reminder is sent
- If no active trip: sends trip_start_reminder

### Example Success Response
~~~json
200 OK
{
  "message": "User started moving event processed successfully"
}
~~~

### Errors
~~~text
502 Notification processing failed: <reason>
500 Unexpected server error
~~~

---

# Push Delivery Rules (Expo)

## Token Validation
Only Expo token formats are accepted for push send:
- ExponentPushToken[...]
- ExpoPushToken[...]

Invalid tokens are filtered out before send.  
If no valid tokens remain, send returns false (notification record still exists).

## Delivery API
Push notifications are sent to Expo endpoint:
- https://exp.host/--/api/v2/push/send

Timeouts, request errors, and Expo error responses are mapped to delivery failure behavior.

---

# How Trip Notifications Are Applied

### When user stops moving
~~~text
If trip_id provided OR active trip resolved:
  create notification(type=trip_stop_reminder, trip_id=resolved_trip_id)
  attempt push send
Else:
  no notification created
~~~

### When user starts moving
~~~text
If user has active trip:
  no notification sent
Else:
  create notification(type=trip_start_reminder)
  attempt push send
~~~

### Scheduled trip notifications
Service methods exist for:
- scheduled_trip_started
- scheduled_trip_ended

Current trip start/end flow has placeholder hooks and does not actively trigger these yet.

---

## Testing
Notification backend testing currently includes:
- Service tests:
  - send notification event
  - get notifications + unread count
  - device token registration/dedup/reactivation
  - mark-as-read
  - stopped-moving event handling
- Repository tests:
  - persistence, filtering, unread counting, mark-read update
  - device token CRUD-like operations
- Expo adapter tests:
  - token validation
  - success path
  - timeout/error handling
  - send-to-user behavior with/without tokens

Note:
- There are no dedicated notification router endpoint tests in the current test module set.

---

## Known Issues / Notes
- Scheduled trip start/end notifications are scaffolded but not fully integrated into active trip lifecycle methods.
- Notification retrieval errors are surfaced as not found style service exception mapping in current implementation.
- Mark-as-read updates read_at; status transitions to read are not explicitly set in the mark-read repository method.