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

### EntrantWaitlistManager
| Responsibilities                                                                       | Collaborators           |
|----------------------------------------------------------------------------------------|-------------------------|
| Connects entrant waitlist classes in one place                                         | EntrantWaitlistPending  |
| Call getter/setter methods of other EntrantWaitlist classes                            | EntrantWaitlistAccepted |
| Update EntrantWaitlistAccepted or EntrantWaitlistRejected if needed                    | EntrantWaitlistRejected |
| Entrant can only accept/reject an event if they are chosen in lottery                  |                         |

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

### EntrantManager
| Responsibilities                                    | Collaborators              |
|-----------------------------------------------------|----------------------------|
| Connects other entrant classes in one place         | EntrantProfile             |
| Call getter/setter methods of other entrant/some event classes | EntrantWaitlistManager     |
| Send updated information to EntrantDBConnector      | EntrantNotificationManager |
| Identifies entrant device                           | EntrantDBConnector         |
| Update Event waitlists                              | EventWaitlistManager       |

# Organizer/Event
### OrganizerData
| Responsibilities                               | Collaborators |
|------------------------------------------------|---------------|
| Stores the organizer's facility, getter/setter |               |
| Stores the organizer's QR code hash data       |               |

### OrganizerCreatedEvents
| Responsibilities                                  | Collaborators |
|---------------------------------------------------|---------------|
| Stores list of all events created by an organizer |               |
| Add event                                         |               |
| Remove event                                      |               |

### EventData
| Responsibilities                                            | Collaborators |
|-------------------------------------------------------------|---------------|
| Stores event name (String), getter/setter                   | Pictures      |
| Stores event description (String), getter/setter            |               |
| Stores path to event poster picture (String), getter/setter |               |

### EventWaitlistPending
| Responsibilities                                  | Collaborators |
|---------------------------------------------------|---------------|
| Track all entrants on waitlist for event          |               |
| Add entrants who are interested in the event      |               |
| Remove entrants who leave the waitlist/are chosen |               |

### EventWaitlistAccepted
| Responsibilities                           | Collaborators |
|--------------------------------------------|---------------|
| Track all chosen entrants who accept event |               |
| Add entrants who accept event              |               |

### EventWaitlistRejected
| Responsibilities                           | Collaborators |
|--------------------------------------------|---------------|
| Track all chosen entrants who reject event |               |
| Add entrants who reject event              |               |

### EventWaitlistChosen
| Responsibilities                         | Collaborators |
|------------------------------------------|---------------|
| Track all entrants chosen for event      |               |
| Add chosen entrants                      |               |
| Remove chosen entrants who accept/reject |               |

### EventWaitlistManager
| Responsibilities                                                                       | Collaborators         |
|----------------------------------------------------------------------------------------|-----------------------|
| Connects event waitlist classes in one place                                           | EventWaitlistPending  |
| Optionally stores a maximum waitlist size                                              | EventWaitlistAccepted |
| Track total sum of event waitlist sizes                                                | EventWaitlistRejected |
| Ensures sum of pending, chosen, accepted, and rejected waitlists is less than max size | EventWaitlistChosen   |
| Call getter/setter methods of other EventWaitlist classes                              |                       |

### EventController

### OrganizerManager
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

### Event
| Responsibilities                                                                  | Collaborators |
|-----------------------------------------------------------------------------------|---------------|
| Store, get and set the event name, poster, info/description (i.e. price and location) and QR code                            | System        |
| Optionally store a maximum waitlist size                                          | Organizer     |
| Store event waitlist, pending entrants, enrolled entrants, and cancelled entrants | Entrant       |
| Run the lottery to select a specified number of entrants on the waitlist          | QRCode        |
| Notify winners/losers of lottery                                                  | Pictures      |

# Miscellaneous Classes
### FirebaseConnector
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Connect to Firebase database | |
| Navigate Firebase database using tags provided by DBConnector classes | |

### QRCode
| Responsibilities                     | Collaborators |
|--------------------------------------|---------------|
| Generate a QR code for an event with a specific ID |               |
| Scan a QR code                                     |               |
| Return hash data for scanned or generated QR code  |               |

### Pictures
| Responsibilities                                                  | Collaborators |
|-------------------------------------------------------------------|---------------|
| Store a user-input picture (i.e. event posters, profile pictures) | System        |
| Generate a default picture from a string                          |               |

### AppStartChecks