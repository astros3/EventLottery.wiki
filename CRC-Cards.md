
# Event Lottery CRC Cards

---

## Account (conceptual)

| Responsibilities | Collaborators |
| :--- | :--- |
| Stable device-scoped identity | DeviceIdManager |
| Store entrant profile in Firestore `users/{deviceId}` | Entrant |
| Store organizer profile in `organizers/{deviceId}` | Organizer |
| Store admin profile in `admins/{adminId}` | AdminProfile |
| Notification preferences on profiles | Entrant, Organizer; NotificationHelper |
| Persist FCM token on user/organizer documents | MyFirebaseMessagingService, Firestore |

---

## Entrant

| Responsibilities | Collaborators |
| :--- | :--- |
| Store user identity (name, email, phone, optional lat/lng/address) | DeviceIdManager, Firestore |
| Maintain account role | Firestore |
| Manage notification preference | NotificationHelper |
| Browse, filter, and map-view available events | Event, EventFilterCriteria, EntrantMapActivity |
| Join or leave waiting list; accept/decline lottery or private invites | Event, WaitingListEntry, EventDetailsActivity |
| View event details | Event, EventDetailsActivity |
| Scan QR code to open event | EntrantMainScreenActivity, EventDetailsActivity |
| Capture location on join when event requires geolocation | EventDetailsActivity, Event, Entrant |
| View event participation history | Event, EntrantHistoryScreenActivity |
| View in-app notifications | InAppNotification, EntrantNotificationsActivity |
| Delete own profile | EntrantProfileActivity, Firestore |

---

## Organizer

| Responsibilities | Collaborators |
| :--- | :--- |
| Create and edit events | Event, EventEditActivity |
| Delete events (only primary `organizerId`, from dashboard) | Event, OrganizerDashboardFragment |
| Upload or remove event poster | Event, EventEditActivity, Firebase Storage |
| Generate and display event QR; manage promo code | QRCodeService, QRCodeActivity, Event |
| Initiate lottery draw | LotteryDraw, WaitingListEntry, NotificationHelper |
| Replace one selected entrant from pending pool | LotteryRedrawHelper, WaitingListEntry, NotificationHelper |
| View waiting list, selected entrants, and final accepted entrants | WaitingListEntry, WaitingListFragment, SelectedList, FinalList |
| Invite entrants to private events; manage co-organizers | OrganizerInviteEntrantActivity, CoOrganizerManagementActivity, Event, NotificationHelper |
| Scan QR from organizer hub (optional) | MainActivity, EventDetailsActivity |

---

## Admin

| Responsibilities | Collaborators |
| :--- | :--- |
| View all events | Event, AdminEventControlScreenActivity |
| Delete events | Event, AdminEventControlScreenAdapter |
| Remove user profiles | Entrant, Organizer, AdminBrowseProfilesAdapter, AdminProfileControlScreenAdapter |
| Remove inappropriate event posters (clear `posterUri`) | Event, AdminBrowseImagesAdapter |
| Review system notification log | NotificationHelper, AdminNotificationLogControlScreenActivity |
| Access gated by `admins` document | AdminMainScreenActivity, DeviceIdManager, AdminProfile |

---

## Event

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details (title, description, location, times, capacity, price, flags, type, venue coords) | Organizer, EventEditActivity, Firestore |
| Maintain waiting list as subcollection | WaitingListEntry |
| Hold poster URI and QR-related fields | EventEditActivity, QRCodeActivity |
| Express registration window and geolocation requirement | Entrant, EventDetailsActivity |
| Provide event information for UI (entrant, organizer, admin) | EntrantMainScreenAdapter, EventDetailsActivity, Admin screens |

---

## WaitingListEntry

| Responsibilities | Collaborators |
| :--- | :--- |
| Represent entrant participation request | Entrant, Event |
| Store entrant device ID (document ID) | Event |
| Track status (WAITING, PENDING, SELECTED, ACCEPTED, DECLINED, CANCELLED, INVITED) | LotteryDraw, LotteryRedrawHelper, EventDetailsActivity |
| Store join timestamp | Event |
| Store invitation send time (`invitationSentMillis`) | LotteryDraw, LotteryRedrawHelper |

---

## LotteryManager 

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select entrants from PENDING pool | WaitingListEntry |
| Update selection status and invitation timestamps | WaitingListEntry |
| Notify winners and non-winners (main draw) | NotificationHelper |
| Run single replacement draw without loss notifications to others | WaitingListEntry, NotificationHelper |
| Respect pending pool size vs. requested draw count | Event, UI |

---

## NotificationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Send lottery and private-invite notifications to entrants | Entrant, WaitingListEntry, Event |
| Log notification copies for admin review | Firestore (`notificationStorageAdmin`), Admin |
| Respect notification preferences | Entrant |
| Deliver OS notifications for FCM (with service) | MyFirebaseMessagingService, Entrant |

---

## QRCodeService

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate event QR code bitmap (encodes `eventId`) | Event, QRCodeActivity |
| Generate human-readable promo codes | Event, QRCodeActivity |
| Decode scanned QR code | MainActivity, EntrantMainScreenActivity (not this class) |

---

## ImageService

| Responsibilities | Collaborators |
| :--- | :--- |
| Upload event poster to Storage and set `posterUri` | Event, EventEditActivity, Firebase Storage |
| Update or remove poster from organizer flow | EventEditActivity, Event |
| Clear poster URI (moderation) | Admin, AdminBrowseImagesAdapter, Event |
| Provide image preview in UI | Event, Glide (adapters/activities) |

---

## GeolocationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture entrant device location when joining geo-required events | Entrant, EventDetailsActivity, Event |
| Show entrant location to organizer (map / geocode) | GeolocationFragment, Entrant, Firestore |
| Show event venue on map | EventLocationFragment, Event |
| Support entrant event map and filters | EntrantMapActivity, Event |