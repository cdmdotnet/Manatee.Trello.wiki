# Notification

Represents a notification.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Notification

## Constructors

### Notification(string id, TrelloAuthorization auth)

Creates a new [Notification](API-Notifications#notification) object.

**Parameter:** id

The notification&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided,
Manatee.Trello.TrelloAuthorization.Default will be used.

## Events

### Action&lt;Notification, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the notification is updated.

## Methods

### string ToString()

Returns a string that represents the notification. The content will vary based on the value of Manatee.Trello.Notification.Type.

**Returns:** A string that represents the current object.

# NotificationData

Exposes any data associated with a notification.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- NotificationData

# NotificationType

Enumerates known types of notifications.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- NotificationType

## Fields

### Unknown

Not recognized. May have been created since the current version of this API.

### AddedAttachmentToCard

Indicates an attachment was added to a card.

### AddedToBoard

Indicates the current member was added to a board.

### AddedToCard

Indicates the current member was added to a card.

### AddedToOrganization

Indicates the current member was added to an organization.

### AddedMemberToCard

Indicates another member was added to an card.

### AddAdminToBoard

Indicates the current member was added to a board as an admin.

### AddAdminToOrganization

Indicates the current member was added to an organization as an admin.

### ChangeCard

Indicates a card was changed.

### CloseBoard

Indicates a board was closed.

### CommentCard

Indicates another member commented on a card.

### CreatedCard

Indicates another member created a card.

### RemovedFromBoard

Indicates the current member was removed from a board.

### RemovedFromCard

Indicates the current member was removed from a card.

### RemovedMemberFromCard

Indicates another member was removed from a card.

### RemovedFromOrganization

Indicates the current member was removed from an organization.

### MentionedOnCard

Indicates the current member was mentioned on a card.

### UpdateCheckItemStateOnCard

Indicates a checklist item was updated.

### MakeAdminOfBoard

Indicates the current member was made an admin of a board.

### MakeAdminOfOrganization

Indicates the current member was made an admin of an organization.

### CardDueSoon

Indicates a card due date is approaching.

### All

Indicates all notification types.

# ReadOnlyNotificationCollection

A read-only collection of notifications.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Notification&gt;
- ReadOnlyNotificationCollection

