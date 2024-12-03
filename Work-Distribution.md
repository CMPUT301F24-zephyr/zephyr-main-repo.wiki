This page is a record of our individual contributions to the project.
Quick links:
[Part 2](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Work-Distribution#part-2)
[Part 3](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Work-Distribution#part-3)
[Part 4](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Work-Distribution#part-4)

# Part 2
### Aafiya
* UI Mockups 
* Story Board

### Eric
* Story Board together with UI Mockups

### Hana
* Product Backlog organization
* Story Board Creation and organization

### Jonathan
* Wiki basic design
* Initial planning and refinements for Object-Oriented Analysis
* CRC card formation
* Product Backlog organization

### Moe
* Product Backlog organization
* UI Mockups

### Tejas
* Product Backlog organization
* UI Mockups 


# Part 3
### Aafiya
* Not tested: QR code scanning implementation for entrants
* Viewing Event details from firebase for entrants after passing in an EventID
* Updated Entrant and Firebase DBs for methods needed
* Creating and updating user profile
* Entrant Home buttons 
* Entrant navigation added onto organizer navigation
* View Models for Profile
* started UML
* CURRENTLY: trying to set up seperate nav bars and back button functionality

### Eric

### Hana
* Adding class to manage opting in and out of notifications 
* Implementing Entrant profile

### Jonathan
* Reorganization of Object-Oriented design to be more specific for implementation
* Updated wiki for part 3
* XML creation for Organizer pages to match UI mockups
* Created docsctrings for most classes and methods related to UI and Organizer
* Using Moe's code as reference, implementing organizer "View Hashed QR Codes/Events"

### Moe
* New Event nav tab for listing events // EventsFragment+ViewMode
* OrganizerCreateEventFragment (90% cpmpleted, just need to implement eventPoster)
* Organizer can now hash QR codes to Firebase
* Added Dialog for entering facility info prior to creating first event
* FirstTimeUserFragment class with logic in MainActivity to either show/hide welcome screen for new users
* Event + Facility classes with their attributes/methods
* QRGenerator class with full functionality
* Updated firebaseconnector data structure for querying
* Add a Organizer profile page tab for organizer view
* Organizer-side UML diagram
* Backend setup for organizer side and switching between nav tabs
* Finished Instrumental testing for testCreateFacility, testNavigationBetweenNavTabs, OrganizerCreateEvent UI to ensure TextViews work, checkFirstTimeUserFragment to see if it pops up for first time users
* Finished JUnit testing for setFacilityTest, getOrgProfileUserIDTest, getOrgProfileFacilityTest

### Tejas
* Adding and implementing Firebase
* Added various Entrant and Event classes
* Added functionality to add entrant to different waitlists on firebase when provided with the appropriate entrant and event objects
* Added functionality for obtaining and storing unique device android ID
* Making xml files for entrant homescreen and entrant event list
* Worked on backend implementation of fragments 
* Adding docstrings
* Tried to add new acitivity for entrant navigation bar
* Tried to make a functioning register button that allows entrant to sign up for events


# Part 4
### Aafiya
* UML
* Fixed bugs in camera initialization for scanning
* Scanning QR Codes to view event details works
* Adjusted QR code scanning for easier user experience
* Set up NotificationService to listen for and unload notifications stored in Firebase as Android system notifications (show up in notification drawer)
* Created helper function to handle adding notifications to Firebase
* In-app invites with array adapter in notification drawer, connects to view event details

### Eric
* Added functionality of lottery system for organizers to draw a list of participants from the pending list
* Added functionality for entrants to reject an event after being selected
* Added functionality to connect creating events page to lottery system with the draw number
* Added Redirection for organizers after creating an event
* Bug fixing (minor bugs, focusing on fixing the code wrote by myself)

### Jonathan
* Updated wiki for part 4
* Created Admin XML files
* Added functionality for organizers to view details of a previously created event
* Added functionality for organizers to view a list of all entrants for an event and filter based on status (Pending, chosen, accepted, rejected)
* Added functionality for organizers to view a specific entrant on an event waitlist's info
* Added saving and retrieving profile pictures and event posters in Firebase Storage
* Added organizers creating, updating and removing posters for events
* Added default avatars for entrants chosen deterministically based on user ID
* Added lottery system to connect with firebase and choose entrants to move to chosen list from pending list in app GUI
* Bug fixing
* Video demonstration

### Moe
* Polished entrant/organizer role switching functionality
* Added admin button + role switch functionality on Firebase to display depending on user
* Completed Admin user stories (browse/delete options for all options) with adapters for list viewing
* Added geolocation functionality for entrants + DB updates (long/latitude)
* Register safeguard for geolocation restricted events
* Added notif manager for organizers to send custom notifs based on each event (pushing title/body messages to Firebase under notifications collection)
* Added notifications preferences dialog for user on app startup and a switch to save/change preference in entrant notifications UI
* Instrumental testing for navigations in app and creating event / unit testing for premade classes and their getters/setters
* Added google maps API and mapping a marker based on the user's coordinates on the app which follows the safeguard from earlier (if their location is not set up)
* Code clean-up (for unused methods, redundant code)
* UI adjustments (remove top-toolbar + redundant padding, added gradient to background)
* Generated/uploaded javadocs to repo
* Added app logo to app

### Tejas
* Finished Entrant XML files
* Added functionality to display and update entrant details 
* Added functionality to register for events
* Added functionality for entrants to view all relevant events and filter based on status (Pending, chosen, accepted, declined)
* Added functionality for entrants to be able to select a specific event and view it's details
* Added functionality for entrants to be able to accept/decline invites and unregister for events
* Added partial functionality to select and display profile pictures and also to save them to Firebase