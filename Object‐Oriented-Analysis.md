THIS IS WHERE THE CRC CARDS WILL GO
# THIS IS CURRENTLY JONATHAN DUMPING IDEAS FOR CLASSES

# MainActivity
This is obvi,,, this is the main class that houses the onCreate method that the program runs on. **FOR ORGANIZATION SAKE, I SUGGEST WE KEEP THIS CLASS AS SHORT AS POSSIBLE.** We can put button functionality (onClickListeners, etc.) in each of their own respective fragments. _For an example of this, create a new basic views activity in Android Studio. Notice that the button functionality for each screen is done via lambda expressions in their own fragments (FirstFragment.java and SecondFragment.java), while the MainActivity remains fairly empty except the floating access button which can be clicked from either fragment (global buttons, could be useful for something like a sidebar or menu in the UI)._

# LoginFragment
This is a fragment that should show up the first time the user opens the app. This is how the user will "log in" to different roles (Entrant, organizer, or admin). This will determine which view the user will be able to see, as well as what functionality of the app is available to them. **I am currently unsure if we need actual login info i.e. username and passwords, or if anyone using the app should be able to log in to any role. We should ask someone**

# Entrant
This is a class that stores all the necessary data for entrants.