**Mar 19, 2025 at 5:00PM**

# Attendance
- [x] Michael Tran
- [x] Rasheed Othman
- [x] Tony Yang
- [x] Zaid Al-Qadiri
- [x] Hanss Rivera 
- [x] Soham Limbachia

# Description
- [x] Discuss status of Part #4 deliverables of the project
- [x] Discuss with Hanss - remove password reset
- [x] Discuss with Soham - state of geolocation functionality
- [x] Enforce backend functionality is complete by Sunday (Mar 23)
- [x] Enforce frontend is complete by next Wednesday (Mar 26)
- [x] TA check-in

# Notes

### What Was Done This Week
Tony:
- Added comment class
- Added the needed xmls for the ability to comment and view them

Zaid:
- Filter dialog
- updating posts in the home and profile fragments based on the filter option selected
- Enable/Disable location services 

Hanss:
- Cleanup startup activity UI
- Homepage searchbar implementation

Soham:
- Maps page
- Map MoodPost markers added
- Marker click pops up the post
- Longitude and Latitude attributes replaced Location in MoodPosts

Rasheed:
- Android CI
- Refactored packages into MVC

Mike:
- Refactored DatabaseManager

### What Will Be Done This Week
Tony:
- Adding remaining fields to add post
- Finishing post comments
- Add ability to add image to post

Zaid:
- Homepage filter
- Profile page filter
- Profile page searchbar
    - Only post descriptions and states
- Profile settings
    - Toggle location services
- All filter functionality under one button

Hanss:
- Cleanup startup activity UI
- Depending on workload of Soham and notifications, might be given UI/XML responsibilities from Soham
- Homepage searchbar
    - Only users
    - Implementing this will cover US 03.02.01 & US 03.03.01

Soham:
- Notifications listview
- Notifications accept/reject follow requests
- Map Finalize (in range + following users' posts, filter interface, multiple posts in single location view)
- Tests (UI + regular)
- Comments
- JavaDocs (Geolocation & notification)

Rasheed:
- Remake UML
- Code integration
- Help where help is needed
- Update issues in backlog to reflect updated user stories

Mike:
- Offline capabilities
- Code integration
- Help where help is needed
- Improve database tests and methods
- Update get post query to sort reverse chronological order
