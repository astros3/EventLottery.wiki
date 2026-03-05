# Event Lottery


## Account (Abstract)

| Responsibilities | Collaborators |
| :--- | :--- |
| Store user identity (name, email, phone) | Event |
| Maintain role (entrant, organizer, admin) | NotificationService |
| Manage notification preferences | |
| Support device-based identification | |

---


## Entrant

| Responsibilities | Collaborators |
| :--- | :--- |
| Join waiting list | Event |
| Leave waiting list | WaitingListEntry |
| Accept invitation | NotificationService |
| Decline invitation | |
| View event history | |
| View waiting list size | |

---


## Organizer

| Responsibilities | Collaborators |
| :--- | :--- |
| Create and publish events | Event |
| Set registration period | LotteryManager |
| Enable/disable geolocation requirement | NotificationService |
| Initiate lottery draw | QRCodeService |
| Send notifications | ExportService |
| Cancel selected entrants | |
| Export final list | |

---


## Admin

| Responsibilities | Collaborators |
| :--- | :--- |
| Remove events | Event |
| Remove user profiles | Account |
| Remove images | NotificationService |
| Browse events and profiles | ImageService |
| Remove violating organizers | |
| Review notification logs | |

---


## Event

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details | Organizer |
| Enforce registration start/end dates | Entrant |
| Maintain waiting list | WaitingListEntry |
| Maintain selected entrants | LotteryManager |
| Maintain accepted entrants | QRCodeService |
| Enforce capacity limit | |
| Store event poster | |

---


## WaitingListEntry

| Responsibilities | Collaborators |
| :--- | :--- |
| Represent entrant interest in event | Entrant |
| Track status (waiting, selected, etc.) | Event |
| Store join timestamp | GeolocationService |
| Store optional geolocation | |

---


## LotteryManager

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select entrants | Event |
| Enforce event capacity | WaitingListEntry |
| Handle replacement selection | NotificationService |
| Update entrant selection status | |

---

## NotificationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Send win notifications | Account |
| Send loss notifications | Event |
| Send organizer broadcasts | Organizer |
| Log all sent notifications | Admin |
| Respect user notification preferences | |

---


## QRCodeService

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate event QR code | Event |
| Decode scanned QR code | |
| Link QR code to event | |

---


## ImageService

| Responsibilities | Collaborators |
| :--- | :--- |
| Upload event poster | Event |
| Update event poster | Organizer |
| Delete event poster | Admin |
| Provide image browsing for admin | |

## GeoLocationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture device location | Entrant |
| Validate location against event rules  | WaitingListEntry |
| Attach location to waiting list entry | Event |
| Provide location data for map display | Organizer |