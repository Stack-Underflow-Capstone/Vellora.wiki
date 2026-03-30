This feature ensures the proper methods of attaching a photo or PDF of receipts using the camera of the device, and input toll, parking, and gas expenses. 

## Overview
The Toll and Parking Data Storage is done utilizing Expo's image picker to select files on the device. This feature is seen on the history page of trips, which allow each trip to be edited to add a receipt, or modify any values of expenses in case it's changed in the future. It's implemented via the `trip_id` and API calls to the back-end to allow fetching and updating.

## Requirements Covered
### Functional
- R12: Toll and Parking Expenses
### Non-Functional
- NF11. Mileage rates must always match the configured tables. Totals should be accurate to the cent
