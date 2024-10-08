### Entrant
| Responsibilities                                                                                  | Collaborators  |
|---------------------------------------------------------------------------------------------------|----------------|
| Stores and has getters/setters for user Name, Email, Phone number, location, and profile picture. | ProfilePicture |
| Keeps track of which waitlists the user is a part of.                                             | Event          |
| Keeps track of which events the user has been chosen for.                                         |                |
| Keeps track of which events the user has not been chosen for.                                     |                |
| Allows user to opt-in and opt-out of recieving notifications                                      |                |

### Organizer
| Responsibilities                                                                                           | Collaborators |
|------------------------------------------------------------------------------------------------------------|---------------|
| Stores a list of the events created by an organizer.                                                       | Event         |
| Create and update events.                                                                                  | Entrant       |
| Create and manage facilities. | |
| Store list of facilities managed by an organizer. | |
| Store hash data of generated QR codes. | |
| View the waitlist of entrants for events, as well as their status (waiting, enrolled, pending, cancelled). |               |
| Send notifications to entrants, specificy who is notified                                                  |               |
| Can run lotteries to choose a specified number of entrants from an event waitlist                          |               |

### Admin


### System


### ProfilePicture


### Facility


### Event


### QRCodeGenerator