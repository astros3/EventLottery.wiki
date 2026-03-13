# Event Lottery CRC Cards

---

## Account (Abstract)

| Responsibilities | Collaborators |
| :--- | :--- |
| Store user identity (name, email, phone) | Entrant, Organizer, Admin |
| Maintain account role | Entrant, Organizer, Admin |
| Manage notification preferences | NotificationService |
| Support device-based identification | DeviceIdManager |
| Delete user profile | Admin |

---

## Entrant

| Responsibilities | Collaborators |
| :--- | :--- |
| View available events | Event |
| Join event waiting list | Event, WaitingListEntry |
| Leave waiting list | WaitingListEntry |
| Accept invitation | WaitingListEntry |
| Decline invitation | WaitingListEntry |
| View event details | Event |
| Scan QR code to open event | QRCodeService |
| View event participation history | Event |

---

## Organizer

| Responsibilities | Collaborators |
| :--- | :--- |
| Create events | Event |
| Edit event information | Event |
| Delete events created by that device ID| Event |
| Upload event poster | ImageService |
| Generate event QR code | QRCodeService |
| Initiate lottery draw | LotteryManager |
| View waiting list | WaitingListEntry |
| View selected entrants | WaitingListEntry |
| View final accepted entrants | WaitingListEntry |

---

## Admin

| Responsibilities | Collaborators |
| :--- | :--- |
| View all events | Event |
| Delete events | Event |
| Remove user profiles | Account |
| Remove inappropriate event posters | ImageService |
| Review system notifications | NotificationService |

---

## Event

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details (title, description, location) | Organizer |
| Maintain waiting list | WaitingListEntry |
| Maintain selected entrants | LotteryManager |
| Maintain accepted entrants | WaitingListEntry |
| Enforce capacity limits | LotteryManager |
| Store event poster URI | ImageService |
| Provide event information for UI | Entrant |

---

## WaitingListEntry

| Responsibilities | Collaborators |
| :--- | :--- |
| Represent entrant participation request | Entrant |
| Store entrant device ID | Event |
| Track waiting list status (PENDING, SELECTED, ACCEPTED, DECLINED, CANCELLED) | LotteryManager |
| Store join timestamp | Event |
| Store optional geolocation data | GeoLocationService |

---

## LotteryManager

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select entrants | WaitingListEntry |
| Enforce event capacity | Event |
| Update entrant selection status | WaitingListEntry |
| Handle replacement selections | NotificationService |

---

## NotificationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Send invitation notifications | Entrant |
| Send rejection notifications | Entrant |
| Send organizer broadcasts | Organizer |
| Log notification history | Admin |
| Respect notification preferences | Account |

---

## QRCodeService

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate event QR code | Event |
| Decode scanned QR code | Entrant |
| Link QR code to event ID | Event |

---

## ImageService

| Responsibilities | Collaborators |
| :--- | :--- |
| Upload event poster | Event |
| Update event poster | Organizer |
| Delete event poster | Admin |
| Provide image preview for UI | Event |

---

## GeoLocationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture entrant device location | Entrant |
| Attach location to waiting list entry | WaitingListEntry |
| Validate location requirements | Event |
| Provide map display data | Organizer |