# Token

Represents a user token.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Token

## Constructors

### Token(string id, TrelloAuthorization auth)

Creates a new instance of the [Token](API-Tokens#token) object.

**Parameter:** id

The token&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, Manatee.Trello.TrelloAuthorization.Default will be used.

#### Remarks

The supplied ID can be either the full ID or the token itself.

## Methods

### void Delete()

Permanently deletes the token from Trello.

#### Remarks

This instance will remain in memory and all properties will remain accessible.

### void Refresh()

Marks the token to be refreshed the next time data is accessed.

### string ToString()

Returns the Manatee.Trello.Token.AppName.

**Returns:** A string that represents the current object.

# TokenPermission

Represents permissions granted by a token.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- TokenPermission

