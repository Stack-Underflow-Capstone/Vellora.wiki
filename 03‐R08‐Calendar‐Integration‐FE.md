## Overview
The interactive trip calendar provides users with a centralized, visual dashboard to view, manage, and execute their scheduled trips.
Instead of a simple list, this feature uses a traditional month-view calendar together with an interactive daily agenda. It helps the user to plan and execute a trip by allowing them to transition directly from a scheduled calendar event into live tracking or manual logging.

**Owner:** Sara Nurdil

## User Flow
1. **Visual Indicators:* When the user open the calendar, days that contain scheduled trips are marked with a blue dot. the current day is highlighted with a solid circle.
2. **Daily Agenda:** Tapping on any day populates the agenda list below the calendar with all trips scheduled for that specific date
3. **Trip Cards:* Each trip is displayed as a card showing the scheduled time, purpose, start address, and the specific rate category (e.g., "Business")
4. **Actionable Outcomes:** Depending on the trip's status and time, users have up to three options:
- **Edit:** Takes the user to a form to modify the scheduled details
- **Start:** Loads the planned details into memory and jumps straight to the Live tracking screen (Note: The start button is hidden if the scheduled start time is more than 5 hours in the past)
- **Complete:** Loads the planned details into memory and jumps to the Manual Log screen so the user can quickly save the trip if they forgot to track it live.
5. **Status Awareness:** If a trip has already been marked as active, completed, or cancelled, the action buttons are removed and replaced with a read-only status badge to prevent duplicate entries

## Core Components
This feature relies primarily on the `react-native-calendars` library and custom components

1. `CustomCalendar.tsx`
This component renders both the month-view calendar and the dynamic list of trip cards below it.

- **Date Grouping:** On mount, it fetches all trips from the backend, filters out cancelled ones, and groups them into a dictionary using the `YYYY-MM-DD` format as the key
- **Dynamic Category Mapping:** Because the database only stores  the rate category ID, the calendar makes a secondary call to fetch the user's custom rates. It builds a dictionary behind the scenes to translate IDs into human-readable labels (like "Medical") for the UI badges

2. `TripDataContext.tsx`
The calendar doesn't just navigate to new screens. It is almost like a data dispatcher
- When a user clicks **Start** or **Complete**, the calendar calls `updateTripData()`
- It takes the data from the scheduled trip (start address, vehicle ID, rate category) and inject it into the app's global state
- It also specifically attaches the `linkedScheduledTripId` to ensure that when the user finishes tracking or logging the trip, the backend knows to update the original scheduled event's status to `completed` or `active`


