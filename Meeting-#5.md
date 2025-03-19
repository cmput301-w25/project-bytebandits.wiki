**Mar 5, 2025 at 5:00PM**

# Attendance
- [ ] Michael Tran
- [x] Rasheed Othman
- [x] Tony Yang
- [x] Zaid Al-Qadiri
- [x] Hanss Rivera 
- [x] Soham Limbachia

# Description
- [x] Discuss status of Part #3 deliverables of the project
- [x] TA check-in

# Notes

### What Was Done This Week
Tony:
- Emotion and SocialSituation Enumeration
- MoodPost Class
- UI classes to display Mood posts and the ability to click them to show detailed view

Zaid:
- Navbar 
- Mood history
- Profile fragment and settings dialog
- Logout

Hanss:
- Startup activity, manages below fragments
- Startup fragment, entry point of app
- Login fragment and validation
- Signup fragment and validation
- Hooking up database for authentication

Soham:
- Map Fragment and Validation
- Google maps implementation
- Notification Fragment and Validation
- Follow functionality

Rasheed:
- UML diagram
- Wiki
- Kanban

Mike:
- UML diagram
- Kanban

### UML Diagram Revisions
- Add UI classes

Emotion Enumeration:
- Added Constructor
- Added description string variable
- Got rid of path and BufferedImage as mood logos are svgs
- Added variable int logoID to reference the logos
- Added getDescription method
- Got rid of loadImage method
- Changed getImage to getLogo and have it return the logoID

MoodPost Class:
- changed image variable to a byte[] as BufferedImage isn't supported in android studio.
- Added location parameter for constructor
- Changed dateTime variable from type LocalDateTime to Date from java.util.Date so that project can be run with the current setting of min API level 24 (LocalDateTime requires API level 26)
    - ASK IF WE CAN CHANGE THIS
- Only have one getter and setter just for getDateTime() and setDateTime()
- Added getter for postID called getPostId()
- Added getters and setters for location called getLocation() and setLocation()
- Changed return type and parameter type for getters and setters for image to byte[]
- for each variable but desc, added another getter that converts each variable into a string for firebase storage

#### UI Classes to Add
- HomeFragment
- ExploreFragment
- CreateFragment
- NotificationsFragment
- ProfileFragment
- SettingsDialog

- MoodPostArrayAdapter
- DetailedMoodPostFragment
- HomepageFragment
- postMoodFragment

- StartupActivity
- LoginFragment
- SignupFragment
- StartupFragment

- MapFragment
- NotificationFragment
- MapsActivity (Google Maps)