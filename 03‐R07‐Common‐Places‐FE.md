## Overview
The Routine Common Places feature acts as a personal address book for a user's most frequented locations like home, office, or gym.
Because mileage tracking often involves repetitive daily commutes, this frontend feature eliminates the friction of manually typing out long, easily misspelled addresses. It allows users to populate their trip forms with a single tap, drastically speeding up the logging process.

**Owner:** Sara Nurdil

## User Flow
1. **Initiate Trip:** The user opens either the live tracking or manual log screen to record a trip
2. **Address Selection:** When the user focuses on the "Start Address" or "End Address" input fields, the UI presents their saved Common Places as quick select options
3. **One-Tap Fill:** The user taps a familiar card, such as "office"
4. **Auto-Populate:** The app instantly extracts the full underlying address and populates the text input
5. **Seamless Handoff:** The user can continue filling out the rest of the form (vehicle, rate, etc.) without ever touching their system keyboard for location entry.

## Core Components
1. `useCommonPlaces.ts`
This custom React hook is responsible for fetching the user's saved locations.
- **Abstracted Fetching:** It handles the API call to the backend to retrieve the user's custom places, managing its own loading and error states so the main screen doesn't get cluttered
- **Return Payload:** It returns an array of places that the parent screen can easily consume

2. `CommonPlaceCard.tsx`
This is a presentation component that the user physically interacts with.
- **Design:** It renders as a touchable card with a clean white background
= **UI Protection:** the component ensures that a user with an incredibly long saved address doesn't accidentally break or stretch the grid layout