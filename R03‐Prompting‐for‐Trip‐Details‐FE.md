## Overview
The trip details prompt feature is the core execution engine of the whole app. It provides users with a clear, real-time dashboard while they are driving and serves as the final review step before a trip is permanently logged.
Because GPS tracking can sometimes make mistakes, this feature is designed to be transparent with the user. It shows the user exactly the amount of miles recorded and prompts the user to review and edit the details before saving.

**Owner:** Sara Nurdil

## User Flow
1. **Initiate:** The user taps the "Start Trip" button
2. **Real-Time Feedback:** While driving, the UI actively receives user's input related to expenses or notes
3. **Conclude:**: Upon arrival, the user taps the prominent "End Trip" button
4. **Review:** The app immediately transitions to a summary view, showing the user final calculated data including:
- Start and End addresses
- Total Miles Driven
- Calculated Reimbursement (Miles * Selected Rate)
5. **Validation and Override:** If all calculated information is accurate, the user taps "Save". Otherwise, the user taps to edit the mileage, addresses, or any other information

