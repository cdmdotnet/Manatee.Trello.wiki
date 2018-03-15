# Member

Represents a member.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Member

## Constructors

### Member(string id, TrelloAuthorization auth)

Creates a new instance of the [Member](API-Members#member) object.

**Parameter:** id

The member&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, Manatee.Trello.TrelloAuthorization.Default will be used.

#### Remarks

The supplied ID can be either the full ID or the username.

## Events

### Action&lt;Member, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the member is updated.

## Methods

### void ApplyAction(Action action)

Applies the changes an action represents.

**Parameter:** action

The action.

### void Refresh()

Marks the member to be refreshed the next time data is accessed.

### string ToString()

Returns the Manatee.Trello.Member.FullName.

**Returns:** A string that represents the current object.

# Me

Represents the current member.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Member
- Me

# AvatarSource

Enumerates the avatar sources used by Trello.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- AvatarSource

## Fields

### Unknown

Indicates the avatar source is not recognized.

### None

Indicates there is no avatar.

### Upload

Indicates the avatar has been uploaded by the user.

### Gravatar

Indicates the avatar is supplied by Gravatar.

# MemberStatus

Enumerates known values for a member&#39;s activity status.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- MemberStatus

## Fields

### Unknown

Not recognized. May have been created since the current version of this API.

### Disconnected

Indicates the member is not connected to the website.

### Idle

Indicates the member is connected to the website but inactive.

### Active

Indicates the member is actively using the website.

# ReadOnlyMemberCollection

A read-only collection of members.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Member&gt;
- ReadOnlyMemberCollection

## Properties

### [Member](API-Members#member) this[string key] { get; }

Retrieves a member which matches the supplied key.

**Parameter:** key

The key to match.

#### Returns

The matching member, or null if none found.

#### Remarks

Matches on Manatee.Trello.Member.Id, Manatee.Trello.Member.FullName, and Manatee.Trello.Member.UserName. Comparison is case-sensitive.

# MemberCollection

A collection of members.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Member&gt;
- ReadOnlyMemberCollection
- MemberCollection

## Methods

### void Add(Member member)

Adds a member to the collection.

**Parameter:** member

The member to add.

### void Remove(Member member)

Removes a member from the collection.

**Parameter:** member

The member to remove.

# MemberPreferences

Represents preferences for a member.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- MemberPreferences

