## Overview
The Currency Converter is a frontend-only tool designed to help users log business expenses incurred in foreign countries. Instead of forcing users to use a separate calculator app or requiring complex backend database migrations to store foreign exchange metadata, this feature acts as an inline smart calculator. It does the heavy lifting of fetching live exchange rates, doing the math, and applying the final amount to a chosen expense.

**Owner:** Sara Nurdil

## User Flow
1. **Trigger**: While manually logging or tracking a trip, the user taps the "Convert Foreign" button located above the standard USD expense inputs.
2. **Expand**: An inline calculator expands right inside the form as a popup
3. **Input**: The user types the foreign amount, selects the foreign currency, and chooses which expense category it applies to (parking, gas, or tolls)
4. **Live Calculation**: The app instantly fetches the daily reference rate and displays the exact USD equivalent
5. **Apply**: The user taps "Apply". The calculator popup closes, and the final USD amount is automatically populated into the main from, ready to be saved

## Core Components
This feature is modular and relies on three main files within our React Native architecture:

1. `CurrencyConverterModal.tsx`
This is the brain of the operation. It manages its own state and handles all API interactions so the parent form doesn't get bloated.
- Dynamic Currency Loading: On mount, it reaches out to the API to grab a fresh list of globally supported currencies
- Rate Fetching: Whenever the user changes the currency dropdown, it fetches the specific conversion rate for that currency against USD

2. `Dropdown.tsx`
A custom, cross-platform wrapper around `react-native-picker-select`
- Handles the iOS modal quirks by rendering flat style objects
- sures uniform styling, padding, and icon alignment across iOS and Android

3. `TripDetailsForm.tsx`
The parent form that houses the expense inputs.
- Manages the visibility state of the inline calculator
- Passes down the callback so the calculator can cleanly inject the final math back into the form's primary state variables

## External Services
This feature is powered by the Frankfurter API.
- **Why Frankfurter?** It is an open-source, reliable API that track daily reference rates published directly by the European Central Bank
- **Authentication:** It requires zero API keys or authentication, making it completely safe to call directly from the frontend without exposing secrets

## Technical Limitations
- **Frontend-Only Data**: Because this is a calculator tool, the backend only receives the final USD amount, not the foreign one. The database does not retain a record of the original foreign currency used
- **Internet Dependency**: The components requires active internet connection to fetch the live conversion rate.

