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
| Responsibilities                                       | Collaborators |
|--------------------------------------------------------|---------------|
| Track if entrant has notifications enabled or disabled |               |
| Stores notifications sent to entrant                   |               |
| Add/remove notifications to stored list                |               |
| Enable notifications (opt-in)                          |               |
| Disable notifications (opt-out) (does not block event chosen notifications) |               |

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
| Send entrant information to EntrantDBConnector      | EntrantNotificationManager |
| Identifies entrant device                           | EntrantDBConnector         |
| Update Event waitlists                              | EventWaitlistManager       |
| Add Entrant to AdminProfileList | AdminProfileList |

# Event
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

### EventNotificationManager
| Responsibilities                                 | Collaborators  |
|--------------------------------------------------|----------------|
| Notify all pending entrants on waiting list      | EntrantManager |
| Notify all chosen entrants                       |                |
| Notify all cancelled entrants                    |                |
| Notify all accepted entrants                     |                |

### EventLottery
| Responsibilities                                                                              | Collaborators        |
|-----------------------------------------------------------------------------------------------|----------------------|
| Randomly select specified number of entrants from EventPendingWaitlist to be chosen for event | EventWaitlistManager |
| Remove chosen entrants from pending list and add to chosen list                               |                      |

### EventDBConnector
| Responsibilities                                          | Collaborators      |
|-----------------------------------------------------------|--------------------|
| Add/delete events to Firebase database                    | FirebaseConnector  |
| Update event info in Firebase database                    |                    |
| Update event waitlists in Firebase database               |                    |

### EventManager
| Responsibilities                           | Collaborators            |
|--------------------------------------------|--------------------------|
| Connects other event classes in one place  | EventData                |
| Run the lottery                            | EventWaitlistManager     |
| Track waitlists for event                  | EventLottery             |
| Send event information to EventDBConnector | EventNotificationManager |
| Generate the QR code for an event          | EventDBConnector         |
| Send notifications using EventNotificationManager | QRCode            |
| Add event to AdminEventList | AdminEventList |

# Organizer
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
| Getters and setters | |

### OrganizerDBConnector
| Responsibilities                                          | Collaborators      |
|-----------------------------------------------------------|--------------------|
| Add/delete organizers to Firebase database                | FirebaseConnector  |
| Update organizer info in Firebase database                |                    |
| Update organizer event list in Firebase database          |                    |

### OrganizerManager
| Responsibilities                                   | Collaborators          |
|----------------------------------------------------|------------------------|
| Connects other organizer classes in one place      | OrganizerData          |
| Send organizer information to OrganizerDBConnector | OrganizerCreatedEvents |
| Add organizer to AdminProfileList | OrganizerDBConnector   |
| | AdminProfileList |

# Admin
Note: We do not need an AdminManager class as admins can all delete/browse all app data, therefore we do not need to specify different admins. There only needs to be one "admin account" that every "admin device" uses.
### AdminEventList
| Responsibilities                   | Collaborators     |
|------------------------------------|-------------------|
| Stores a list of all events        | FirebaseConnector |
| Add events                         |                   |
| Remove events                      |                   |
| Update events in Firebase database |                   |

### AdminProfileList
| Responsibilities                                        | Collaborators     |
|---------------------------------------------------------|-------------------|
| Stores a list of all Profiles (entrants and organizers) | FirebaseConnector |
| Add profiles                                            |                   |
| Remove profiles                                        |                   |
| Update profiles in Firebase database                    |                   |

### AdminImageList
| Responsibilities                   | Collaborators     |
|------------------------------------|-------------------|
| Stores a list of all images        | FirebaseConnector |
| Add images                         |                   |
| Remove images                      |                   |
| Update images in Firebase database |                   |

### AdminQRCodeList
| Responsibilities                         | Collaborators     |
|------------------------------------------|-------------------|
| Stores a list of all Hashed QR code data | FirebaseConnector |
| Add QR Codes                             |                   |
| Remove QR Codes                          |                   |
| Update QR codes in Firebase database     |                   |

# Miscellaneous Classes
### FirebaseConnector
| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Connect to Firebase database | |
| Navigate Firebase database using tags provided by DBConnector classes | |

### QRCode
| Responsibilities                     | Collaborators |
|--------------------------------------|---------------|
| Generate a QR code for an event with a specific ID | AdminQRCodeList |
| Scan a QR code                                     |                 |
| Return hash data for scanned or generated QR code  |                 |
| Add QR Code hash data to AdminQRCodeList | |

### Pictures
| Responsibilities                                                  | Collaborators  |
|-------------------------------------------------------------------|----------------|
| Store a user-input picture (i.e. event posters, profile pictures) | AdminImageList |
| Generate a default picture from a string                          |                |
| Add picture to AdminImageList | |