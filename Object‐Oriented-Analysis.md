### Entrant
| Responsibilities                                                                                  | Collaborators  |
|---------------------------------------------------------------------------------------------------|----------------|
| Stores and has getters/setters for user Name, Email, Phone number, location, and profile picture. | Pictures       |
| Keeps track of which waitlists the user is a part of.                                             | Event          |
| Keeps track of which events the user has been chosen for.                                         | System         |
| Keeps track of which events the user has not been chosen for.                                     | QRCode         |
| Allows user to opt-in and opt-out of recieving notifications                                      |                |
| Scan QR codes (using [QRCode class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#qrcode)) | |

### Organizer
| Responsibilities                                                                                           | Collaborators |
|------------------------------------------------------------------------------------------------------------|---------------|
| Stores a list of the events created by an organizer.                                                       | Event         |
| Create and update events.                                                                                  | Entrant       |
| Create and manage facilities. | System |
| Store list of facilities managed by an organizer. | QRCode                                                                 |
| Store hash data of generated QR codes. | |
| Generate QR codes (using [QRCode class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#qrcode)) | |
| View the waitlist of entrants for events, as well as their status (waiting, enrolled, pending, cancelled). |               |
| Send notifications to entrants, specificy who is notified                                                  |               |
| Can run lotteries (in [Event class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#event)) to choose a specified number of entrants from an event waitlist                          |               |

### Admin
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Remove events                             | Event         |
| Remove profiles                           | Entrant       |
| Remove images                             | Organizer     |
| Remove hashed QR code data                | Facility      |
| Browse events                             | System        |
| Browse profiles                           | Pictures      |
| Browse images                             | QRCode        |
| Remove facilities that violate app policy |               |

### System
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Stores a list of all Events               | Event         |
| Stores a list of all Organizers           | Organizer     |
| Stores a list of all Entrants             | Entrant       |
| Stores a list of all Pictures             | Pictures      |
| Can add or delete items from above lists. |               |
| Connects to and updates Firebase database |               |

### Pictures
| Responsibilities                                                  | Collaborators |
|-------------------------------------------------------------------|---------------|
| Store a user-input picture (i.e. event posters, profile pictures) | System        |
| Generate a default picture from a string                          |               |

### Facility
| Responsibilities                                  | Collaborators |
|---------------------------------------------------|---------------|
| getter and setter for facility name               | System        |
| getter and setter for facility address            | Events        |
| getter and setter for facility hours of operation | Admin         |

### Event
(side note: add a price attribute?) -moe
| Responsibilities                                                                  | Collaborators |
|-----------------------------------------------------------------------------------|---------------|
| Store, get and set the event name, poster, and QR code                            | System        |
| Optionally store a maximum waitlist size                                          | Organizer     |
| Store event waitlist, pending entrants, enrolled entrants, and cancelled entrants | Entrant       |
| Run the lottery to select a specified number of entrants on the waitlist          | QRCode        |
| Notify winners/losers of lottery                                                  | Pictures      |

### QRCode
| Responsibilities                     | Collaborators |
|--------------------------------------|---------------|
| Generate a QR code                   | System        |
| Store QR codes                       | Event         |
| Scan QR codes and display Event info |               |

### Firebase
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Add an event to the cloud                 | System        |
| Updates a current event from the cloud    |               |
| Deletes an event from the cloud           |               |
| Adds a user to an event database          |               |
| Deletes a user from an event database     |               |

### Geolocation
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Getter for location of user               | Entrant       |
