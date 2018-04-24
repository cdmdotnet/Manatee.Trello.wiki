# Token

Represents a user token.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Token

## Constructors

### Token(string id, TrelloAuthorization auth)

Creates a new instance of the [Token](API-Tokens-3#token) object.

**Parameter:** id

The token&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration-3#static-trelloauthorization-default--get-) will be used.

#### Remarks

The supplied ID can be either the full ID or the token itself.

## Properties

### static Manatee.Trello.Token+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### string AppName { get; }

Gets the name of the application associated with the token.

### Manatee.Trello.ITokenPermission BoardPermissions { get; }

Gets the permissions on boards granted by the token.

### DateTime CreationDate { get; }

Gets the creation date of the token.

### DateTime? DateCreated { get; }

Gets the date and time the token was created.

### DateTime? DateExpires { get; }

Gets the date and time the token expires, if any.

### string Id { get; }

Gets the token&#39;s ID.

### Manatee.Trello.IMember Member { get; }

Gets the member for which the token was issued.

### Manatee.Trello.ITokenPermission MemberPermissions { get; }

Gets the permissions on members granted by the token.

### Manatee.Trello.ITokenPermission OrganizationPermissions { get; }

Gets the permissions on organizations granted by the token.

## Methods

### Task Delete(CancellationToken ct)

Deletes the token.

**Parameter:** ct

(Optional) A cancellation token for async processing.

#### Remarks

This permanently deletes the token from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the token data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

# TokenPermission

Represents permissions granted by a token.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- TokenPermission

## Properties

### bool? CanRead { get; }

Gets whether a token can read values.

### bool? CanWrite { get; }

Gets whether a token can write values.

