This feature covers the frontend AI Travel Agent chat experience, including how users access the assistant, how messages are sent to the backend AI endpoint, and how responses/errors are shown in the UI.

**Owner:** Aseel Shaheen

## Overview
The AI Travel Agent FE is implemented as a chat screen where users send free-text prompts and receive assistant replies.

Current FE behavior includes:
- Chat entry from the main tabs area
- Message send from chat input
- Typing indicator while awaiting AI response
- Rendering assistant response text in chat bubbles
- Auth-aware error handling (redirect to login on 401)

---

## Scope (Frontend Only)
Included:
- Chat screen UI flow
- API client integration for trip assistant
- Request payload construction
- Response mapping to chat messages
- Client-side auth/error handling

Not included:
- AI model internals
- Backend prompt logic
- Notification/report modules

---

## Entry Points
- Screen route: `/chatBot`
- Added in root stack layout
- Opened from tabs layout via mascot button

---

## API Integration

### Endpoint Used
`POST /api/v1/ai/trip-assistant`

### Service Method
`askTripAssistant(message, tripId?, currentLocation?, destinationLocation?, metadata?)`

### Headers
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

---

## Request Payload (FE)
```json
{
  "message": "string",
  "trip_id": "string | null",
  "current_location": { "lat": 0, "lon": 0 } | null,
  "destination_location": { "lat": 0, "lon": 0 } | null,
  "metadata": {}
}
```

### Notes
- `message` is required by FE call.
- Optional values default to `null` or `{}` when not supplied.
- In current `chatBot` screen usage, FE sends only `message`.

---

## Response Handling (FE)
```json
{
  "assistant_message": "string",
  "suggested_category": "string | null",
  "missing_details": ["string"],
  "weather_summary": "string | null",
  "ai_enabled": true
}
```

### Fields currently used in UI
- `assistant_message`

### Fields currently not rendered in chat UI
- `suggested_category`
- `missing_details`
- `weather_summary`
- `ai_enabled`

---

## User Flow
1. User opens AI chat from tabs.
2. User types a message and sends.
3. FE appends user message to local chat state.
4. FE calls AI endpoint with Bearer token.
5. FE shows typing indicator while waiting.
6. On success, FE appends `assistant_message` as bot reply.
7. On failure, FE appends a friendly error message.
8. If status is 401, FE shows alert and routes user to login.

---

## Validation and Error Handling

### Input validation
- Empty/whitespace-only message is ignored; no request is sent.

### Auth handling
- Missing token throws client `ApiError` with 401.
- On 401 response, FE:
  - Shows Login Required alert
  - Navigates user to login
  - Stops normal error-bubble path for that request

### General API failures
- FE default fallback message:
  - "Sorry, I'm having trouble connecting right now. Please try again."
- If API error includes a message, FE displays that message in chat.

---

## UI States
- Idle: user can type/send
- Sending: typing indicator visible
- Success: assistant bubble added
- Error: error bubble added
- Unauthorized: alert + redirect to login

---

## Testing Status
- No dedicated frontend tests were made.
- Current confidence is based on runtime implementation and type definitions.

---

## Known Notes
- Chat history is in-memory screen state and is not persisted.
- Message IDs are generated with `Date.now()`.
- FE service supports optional trip/location context, but current screen does not pass those fields.
