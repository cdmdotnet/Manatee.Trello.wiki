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

### `CreationDate`

**Type:** `DateTime`

Gets the date that the action object was created.

### `Creator`

**Type:** [`Member`](API-Members)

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

## Events

### `Updated`

**Parameters:**

- `Action action` - The action instance which raised the event.
- `IEnumerable<string>` - A list of properties which have been updated.

Raised when the action's data is updated.

# `ActionData`

# `ActionType`