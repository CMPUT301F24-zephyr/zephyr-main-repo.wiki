# NOTE THAT EVERYTHING IS SUBJECT TO CHANGE. PLEASE READ THOROUGHLY AND COMMUNICATE FEEDBACK.
## This page is for planning classes that will be in the app before forming them into CRC cards.

# MainActivity
This is the main class that houses the onCreate method that the program runs on. **FOR ORGANIZATION SAKE, I SUGGEST WE KEEP THIS CLASS AS SHORT AS POSSIBLE.** We can put button functionality (onClickListeners, etc.) in each of their own respective fragments. _For an example of this, create a new basic views activity in Android Studio. Notice that the button functionality for each screen is done via lambda expressions in their own fragments (FirstFragment.java and SecondFragment.java), while the MainActivity remains fairly empty except the floating access button which can be clicked from either fragment (global buttons, could be useful for something like a sidebar or menu in the UI)._

# LoginFragment
This is a fragment that should show up the first time the user opens the app. This is how the user will "log in" to different roles (Entrant, organizer, or admin). This will determine which view the user will be able to see, as well as what functionality of the app is available to them. **The user should be identified by their device, so they do not need to use a username and password. I assume we may use firebase for this somehow**

# Entrant
This is a class that stores all the necessary data for entrants. Based on the user stories for **user** in the project description, this class should hold the following information:
* User personal information. These should all have getters and setters.
	- The user name (String)
	- The user email (String)
	- The user phone number (String) *OPTIONAL. DOES NOT NEED TO BE PROVIDED FOR ENTRANT TO EXIST*
	- The user location (**optional:** use geolocation to verify where the users are, **required**: user provides their location at least when joining events)
* Profile Picture
	- Can be set or removed
	- If no profile picture is uploaded, the pfp should be deterministically generated from their profile name **(Make a class for this!)**
* waitlists: ArrayList<Event> - An arraylist storing all the events the user has joined the waitlist for (may not be needed, could cause unwanted complexity)
* chosenEvents: ArrayList<Event> -  An arraylist storing all the events that the user has been chosen for (When they "win" the lottery)
	- When an item is added to this list, notify the user.
* notChosenEvents: ArrayList<Event> - An arraylist storing all the events the user has **not** been chosen for (When they "lose" the lottery")
	- When an item is added to this list, notify the user.
* Boolean notifications: A Boolean value for the user to opt-in or opt-out of receiving notifications from the organizers and admins
### Entrants are saved by being added to System>UsersList

# Organizer
### Additional Note: I interpreted "organizers" and "facilities" in the project description to be the same. For example, "Rec Center" could be an organizer.
This class stores all the necessary data for organizers, based on the user stories for **Organizer** in the project description, this class should have the following features:
* arraylist that stores the events created by this organizer
* arraylist that stores the hash data of generated QR codes
### Note: most of the below bullet points for this class are just "I have access to functionalities in the Event class"
* can view the waitlist of entrants for events, enrolled entrants, pending entrants, canceled entrants (see: Event class)
* Can set the number of entrants who join waiting list (see: Event class)
* Can set or update the poster for an event (see: Event class)
* Can notify (These will probably be done with method overriding or if statements within the method):
	- all chosen entrants for the event
	- all entrants on the waiting list
	- all *selected* entrants
	- all cenceled entrants
* Can run the lottery method i.e. set the system to sample a specified number of attendees or draw replacement applicants from the pool if someone rejects
### Organizers are saved by being added to System>OrganizersList

# Admin
This class stores all the data for admin users. They have powers to see sensitive data (i.e. all users in the app). Based on the user stories for **Admin** in the project description, this class should have the following features:
### Note: a lot of the functionality for this class is just "I have access to functionalities in the System class"
* Remove events
* Remove profiles
* Remove images (i.e. posters for events or profile pictures)
* Remove hashed QR code data (May be stored in Event AND Organizer classes, make sure it all gets removed!)
* Browse events (System>EventsList)
* Browse Profiles (System>OrganizersList and UsersList)
* Browse Images (System>PicturesList)
* Remove facilities that violate app policy (Remove organizers?)

# System
This class stores information about users and events. Created for organization of the **Admin** class.
* ArrayList of all events for easy access (EventsList)
* ArrayList of all Organizers (OrganizersList)
* ArrayList of all Entrants/users (UsersList)
* Arraylist of all pictures (PicturesList)
	- Note that this can get very disorganized. I suggest that we use some kind of key:value pair to associate pictures with profiles or event posters

# Event
This class stores all the data for an event. Created for organization of the **Organizer** class.
* String eventDetails - This will probably not actually be a string, but this is some sort of way to show information for an event when a user scans the promotional QR code. Should include:
	- a description of the event
	- the poster (if there is one)
	- Maybe the number of people who are eligible to be accepted to the event (i.e. this event can have up to 100 people join!)
* waitlistMaxsize: Optionally provided size for a waitlist determined by the organizer. *Maybe we can set a default value to -1 if the organizer does not set this?*
* waitlist: Arraylist<Entrant>: This is an arraylist that stores all the users who are on the waitlist for the event.
* pendingUsers: ArrayList of users who have been selected in the lottery but have not accepted or declined
* enrolledUsers: ArrayList of users from pendingUsers who accepted the event
* canceledUsers: ArrayList of users from pendingUsers who declined the event
* RunLottery(ArrayList<Entrant> waitlist, int numWinners): Input the waitlist, returns numWinners randomly selected "winners" of the lottery for the event.
	- Note that this should remove the winners from the waitlist for the event
	- If a user declines the event, this can be called again with numWinners=1 to reroll a new person
* Some way to notify the winners/losers
	- The loser notification should say something about how if a user declines, there is still a chance for the user to get into the event
	- If all numWinners winners accept the event, we should notify all the losers that the event is now closed or something
* Method that generates a QR code for the event
### Events are saved by being added to System>EventsList

# Profile Picture
This class is used for storing a user's profile picture. Should have a getter and setter. If no profile picture is set, a default one is generated from the user's name. I suggest we have 2 constructors:
* ProfilePicture(String userName): This constructor will generate a profile picture based on the user's name
* ProfilePicture(Image file): This sets the profile picture to an uploaded image file
