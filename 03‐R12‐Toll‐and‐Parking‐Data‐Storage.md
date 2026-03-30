## Toll and Parking Data Storage FE

This feature ensures the proper methods of attaching a photo or PDF of receipts using the camera of the device, and input toll, parking, and gas expenses. 

**Owner**: Kyilee Bell

## Overview
The Toll and Parking Data Storage is done utilizing Expo's image picker to select files on the device. This feature is seen on the history page of trips, which allow each trip to be edited to add a receipt, or modify any values of expenses in case it's changed in the future. It's implemented via the `trip_id` and API calls to the back-end to allow fetching and updating.

## Requirements Covered
### Functional
- R12: Toll and Parking Expenses
### Non-Functional
- NF11. Mileage rates must always match the configured tables. Totals should be accurate to the cent

## UI/UX
<img width="283" height="582" alt="History Page" src="https://github.com/user-attachments/assets/1a9c8f11-94ef-4e31-a113-55a5e08200ca" />

<img width="621" height="766" alt="Edit Trip Pages" src="https://github.com/user-attachments/assets/d5a9e68e-fc43-4456-9f1e-6cdafa7988c6" />

## Permissions & Privacy
- Camera for Receipts 

## Testing
- Ensured that receipt uploading was successful, and receipt was replaced
- Checked the trip updating actually updated in the DB
