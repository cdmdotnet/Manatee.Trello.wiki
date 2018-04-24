# Member

Represents a member.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Member

## Constructors

### Member(string id, TrelloAuthorization auth)

Creates a new instance of the [Member](API-Members-3#member) object.

**Parameter:** id

The member&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration-3#static-trelloauthorization-default--get-) will be used.

#### Remarks

The supplied ID can be either the full ID or the username.

## Properties

### static Manatee.Trello.Member+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IAction, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] Actions { get; }

Gets the collection of actions performed by the member.

### [AvatarSource](API-Members-3#avatarsource)? AvatarSource { get; }

Gets the source type for the member&#39;s avatar.

### string AvatarUrl { get; }

Gets the URL to the member&#39;s avatar.

### string Bio { get; }

Gets the member&#39;s bio.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IBoard, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] Boards { get; }

Gets the collection of boards owned by the member.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.ICard, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] Cards { get; }

Gets the collection of cards assigned to the member.

### DateTime CreationDate { get; }

Gets the creation date of the member.

### string FullName { get; }

Gets the member&#39;s full name.

### string Id { get; }

Gets the member&#39;s ID.

### string Initials { get; }

Gets or sets the member&#39;s initials.

### bool? IsConfirmed { get; }

Gets whether the member has actually join or has merely been invited (ghost).

### string Mention { get; }

Gets a string which can be used in comments or descriptions to mention another user. The user will receive notification that they&#39;ve been mentioned.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IOrganization, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] Organizations { get; }

Gets the collection of organizations to which the member belongs.

### [MemberStatus](API-Members-3#memberstatus)? Status { get; }

Gets the member&#39;s online status.

### IEnumerable&lt;string&gt; Trophies { get; }

Gets the collection of trophies earned by the member.

### string Url { get; }

Gets the member&#39;s URL.

### string UserName { get; }

Gets the member&#39;s username.

## Events

### Action&lt;IMember, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the member is updated.

## Methods

### void ApplyAction(IAction action)

Applies the changes an action represents.

**Parameter:** action

The action.

### Task Refresh(CancellationToken ct)

Refreshes the member data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

#### Filterpriority

2

# Me

Represents the current member.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Member
- Me

## Properties

### [AvatarSource](API-Members-3#avatarsource)? AvatarSource { get; set; }

Gets or sets the source type for the member&#39;s avatar.

### string Bio { get; set; }

Gets or sets the member&#39;s bio.

### Manatee.Trello.IBoardCollection Boards { get; }

Gets the collection of boards owned by the member.

### string Email { get; set; }

Gets or sets the member&#39;s email.

### string FullName { get; set; }

Gets or sets the member&#39;s full name.

### string Initials { get; set; }

Gets or sets the member&#39;s initials.

### Manatee.Trello.IReadOnlyNotificationCollection Notifications { get; }

Gets the collection of notificaitons for the member.

### Manatee.Trello.IOrganizationCollection Organizations { get; }

Gets the collection of organizations to which the member belongs.

### Manatee.Trello.IMemberPreferences Preferences { get; }

Gets the set of preferences for the member.

### string UserName { get; set; }

Gets or sets the member&#39;s username.

# AvatarSource

Enumerates the avatar sources used by Trello.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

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

**Namespace:** Manatee.Trello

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

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IMember&gt;
- ReadOnlyMemberCollection

## Properties

### Manatee.Trello.IMember this[string key] { get; }

Retrieves a member which matches the supplied key.

**Parameter:** key

The key to match.

#### Returns

The matching member, or null if none found.

#### Remarks

Matches on member ID, full name, and username. Comparison is case-sensitive.

## Methods

### void Filter(MemberFilter filter)

Adds a filter to the collection.

**Parameter:** filter

The filter value.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# MemberCollection

A collection of members.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IMember&gt;
- ReadOnlyMemberCollection
- MemberCollection

## Methods

### Task Add(IMember member, CancellationToken ct)

Adds a member to the collection.

**Parameter:** member

The member to add.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Remove(IMember member, CancellationToken ct)

Removes a member from the collection.

**Parameter:** member

The member to remove.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# MemberPreferences

Represents preferences for a member.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- MemberPreferences

## Properties

### bool? EnableColorBlindMode { get; set; }

Gets or sets whether color-blind mode is enabled.

### int? MinutesBetweenSummaries { get; set; }

Gets or sets the time between email summaries.

