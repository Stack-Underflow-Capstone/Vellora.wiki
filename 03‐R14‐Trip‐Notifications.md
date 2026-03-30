## Trip Notifications
**Owner:** Kyilee Bell

## Overview
The Trip Notifications module serves as a fail-safe to ensure session integrity and data accuracy. If a trip remains active beyond a predefined time threshold or the user hasn't moved for awhile, the system automatically triggers a reminder and stops tracking. These alerts are delivered via in-app banners and system-level push notifications, minimizing the risk of accidental billing overages, battery drain, or skewed trip data. The notifications are implemented via Expo's Notifications library, to ensure cross-platform support between iOS and Android. 

## Requirements Covered
### Functional 
- R14 - Trip Notifications

## Permissions & Privacy
- Notifications 

## Issues
- Only works on a physical device & with paid services