# `Action`

Action objects document the things that happen to almost all objects in Trello.  Just about any action performed on an object produces an action object.

## Constructors

### `Action(string id, TrelloAuthorization auth = null)`

Downloads a new action and creates an `Action` instance for it.  The new instance is automatically cached upon instantiation.

## Properties

### `DownloadedFields (Static)`

**Type:** `Action.Fields` enumeration

This property determines which fields will be downloaded when an action is fetched.  The available values are

- `Data`
- `Date`
- `Creator`
- `Type`

These correspond to the associated instance properties.  The default is all fields.

At a minimum `Type` should be returned to ensure that [`ToString`](#tostring) works properly.

### `CreationDate`

**Type:** `DateTime`

Gets the date that the action object was created.

### `Creator`

**Type:** [`Member`](API-Members#members)

Gets the member that performed the action.

### `Data`

**Type:** [`ActionData`](#actiondata)

Gets the data associated with this action.  This object will contain information regarding other objects (boards, lists, cards, etc.) that were affected by this action.

### `Date`

**Type:** `DateTime?`

Gets the date that the action was performed.  This may be different than the date the action object was created.

### `Id`

**Type:** `String`

Gets the ID for the action object.

### `Type`

**Type:** [`ActionType`](#actiontype)

Gets the type of action that was performed.  This property can be used to determine which [`ActionData`](ActionData) properties are pertinent.

## Methods

### `Delete()`

Deletes the action from Trello.  The instance is also automatically removed from the cache.

### `ToString()`

This method has been overridden to return a string representation of the action.  Its format will change based on the action's type.

## Events

### `Updated`

**Parameters:**

- `Action action` - The action instance which raised the event.
- `IEnumerable<string>` - A list of properties which have been updated.

Raised when the action's data is updated.

# `ActionData`

The `ActionData` object contains information regarding other objects (boards, lists, cards, etc.) that were affected by this action.

## Properties

### `Attachment`

**Type:** [`Attachment`](API-Cards#attachment)

Gets the attachment, if any, that is associated with the action.

**Associated action types:**

- `AddAttachmentToCard`
- `DeleteAttachmentFromCard`

### `Board`

**Type:** [`Board`](API-Boards#boards)

Gets the board, if any, that is associated with the action.

**Associated action types:**

- `AddMemberToBoard`
- `AddToOrganizationBoard`
- `CopyBoard`
- `CreateBoard`
- `DeleteBoardInvitation`
- `MakeAdminOfBoard`
- `MakeNormalMemberOfBoard`
- `MakeObserverOfBoard`
- `RemoveFromOrganizationBoard`
- `UnconfirmedBoardInvitation`
- `UpdateBoard`

[under construction]

# `ActionType`

Lists all available action types.

## Members

### `Unknown`

Used when Trello has created a new action type not recognized by this library.

### `AddAttachmentToCard`

Indicates an attachment was added to a card.

[under construction]
