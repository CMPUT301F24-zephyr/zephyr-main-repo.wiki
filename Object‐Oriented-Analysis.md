# Entrant
### EntrantProfile
| Responsibilities                                               | Collaborators |
|----------------------------------------------------------------|---------------|
| Stores entrant name (String), getter/setter                    | Pictures      |
| Stores entrant email (String), getter/setter                   | EntrantGeolocation   |
| Stores entrant phone number (String), getter/setter            |               |
| Stores entrant location as an address (String), getter/setter  |               |
| Stores path to entrant profile picture (String), getter/setter |               |

### EntrantWaitlistPending
| Responsibilities                                                    | Collaborators           |
|---------------------------------------------------------------------|-------------------------|
| Track waitlists entrant has joined (ArrayList)                      | EntrantWaitlistAccepted |
| Add waitlists entrant has joined                                    | EntrantWaitlistRejected |
| Remove waitlists entrant has been accepted/rejected/leaves from     | LotteryWaitlist         |
| Update EntrantWaitlistAccepted or EntrantWaitlistRejected if needed |                         |
| Entrant can only accept/reject an event if they are chosen in lottery |                       |

### EntrantWaitlistAccepted
| Responsibilities                                         | Collaborators |
|----------------------------------------------------------|---------------|
| Track waitlists entrant has been accepted to (ArrayList) |               |
| Add waitlists entrant has been accepted to               |               |
| Remove waitlists                                         |               |

### EntrantWaitlistRejected
| Responsibilities                                         | Collaborators |
|----------------------------------------------------------|---------------|
| Track waitlists entrant has been rejected from (ArrayList) |               |
| Add waitlists entrant has been rejected from               |               |
| Remove waitlists                                           |               |

### EntrantNotificationManager
| Responsibilities                                    | Collaborators |
|-----------------------------------------------------|---------------|
| Track if user has notifications enabled or disabled |               |
| Enable notifications (opt-in)                       |               |
| Disable notifications (opt-out)                     |               |

### EntrantGeolocation
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| OPTIONAL: get a user's location provided by their device | |

### EntrantDBConnector
| Responsibilities                                          | Collaborators      |
|-----------------------------------------------------------|--------------------|
| Add/delete users to Firebase database                     | FirebaseConnector  |
| Update user info in Firebase database                     |                    |
| Update user waitlists in Firebase database                |                    |
| Update user notification preferences in Firebase database |                    |

### EntrantController
| Responsibilities                                    | Collaborators              |
|-----------------------------------------------------|----------------------------|
| Connects other entrant classes in one place         | EntrantProfile             |
| Call getter/setter methods of other entrant classes | EntrantWaitlistPending     |
| Send updated information to EntrantDBConnector      | EntrantWaitlistAccepted    |
| Identifies entrant device                           | EntrantWaitlistRejected    |
|                                                     | EntrantNotificationManager |
|                                                     | EntrantDBConnector         |

| Responsibilities                                                                                  | Collaborators  |
|---------------------------------------------------------------------------------------------------|----------------|
| Stores and has getters/setters for user Name, Email, Phone number, location, and profile picture | Pictures       |
| Keeps track of which waitlists the user is a part of                                             | Event          |
| Keeps track of which events the user has been chosen for                                         | System         |
| Keeps track of which events the user has not been chosen for                                     | QRCode         |
| Allows user to opt-in and opt-out of recieving notifications                                      |                |
| Scan QR codes (using [QRCode class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#qrcode)) | |

### Organizer
| Responsibilities                                                                                           | Collaborators |
|------------------------------------------------------------------------------------------------------------|---------------|
| Stores a list of the events created by an organizer                                                       | Event         |
| Create and update events                                                                                  | Entrant       |
| Stores the organizer's facility                                                                           | System |
| Store hash data of generated QR codes                                                                     | QRCode |
| Generate QR codes (using [QRCode class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#qrcode)) | |
| View the waitlist of entrants for events, as well as their status (waiting, enrolled, pending, cancelled) |               |
| Send notifications to entrants, specificy who is notified                                                  |               |
| Can run lotteries (in [Event class](https://github.com/CMPUT301F24-zephyr/zephyr-main-repo/wiki/Object%E2%80%90Oriented-Analysis/#event)) to choose a specified number of entrants from an event waitlist                          |               |

### Admin
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Remove events                             | Event         |
| Remove profiles                           | Entrant       |
| Remove images                             | Organizer     |
| Remove hashed QR code data                | System              |
| Browse events                             | Pictures |
| Browse profiles                           | QRCode      |
| Browse images                             |        |
| Remove facilities that violate app policy |               |

### System
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Stores a list of all Events               | Event         |
| Stores a list of all Organizers           | Organizer     |
| Stores a list of all Entrants             | Entrant       |
| Stores a list of all Pictures             | Pictures      |
| Can add or delete items from above lists. | Firebase              |
| Connects to and updates Firebase database |               |

### Pictures
| Responsibilities                                                  | Collaborators |
|-------------------------------------------------------------------|---------------|
| Store a user-input picture (i.e. event posters, profile pictures) | System        |
| Generate a default picture from a string                          |               |

### Event
| Responsibilities                                                                  | Collaborators |
|-----------------------------------------------------------------------------------|---------------|
| Store, get and set the event name, poster, info/description (i.e. price and location) and QR code                            | System        |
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

## Firebase
### FirebaseConnector
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Connect to Firebase database | |
| Navigate Firebase database using tags provided by DBConnector classes | |


