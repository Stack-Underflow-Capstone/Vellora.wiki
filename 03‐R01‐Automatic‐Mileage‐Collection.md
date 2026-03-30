This feature controls the automatic live tracking mechanics implemented via a hook on the front-end. Utilizes Mapbox's matching API that uses fuzzy GPS tracking and snaps it to a map. 

**Owner**: Kyilee Bell

## Overview
Automatic Mileage Tracking is done via device's GPS. A background task called `background_location_tracking` extracts the coordinates from the GPS into a string, and adds the Location objects to an array called `recentLocations`. Each time the task is called, the current coordinates are added to the string, and is consistently checked to see if the user has stopped moving at a drive speed, and automatically stops tracking. 

This feature ensures:
- Accurate live location tracking via GPS
- Allows for dynamic checking of stopping via recent locations
- Creates a map (geometry) of the trip for storage 
- Sends trip data (distance and geometry) for proper trip creation
- Allows for editing of distances if inaccurate

## Requirements Covered 
### Functional 
- R1: Automatic Mileage Tracking

### Non-Functional
- NF9. Core features must run on iOS 15+ and Android 11+
- NF7. Starting or stopping a trip should take no more than 2 taps
- NF13. The system must ask for explicit consent before collecting location

## Known Issues
- Does not start tracking when a user starts moving 
