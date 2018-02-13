# Board

Represents a board.

## Constructors

### Board(string id, TrelloAuthorization auth)

Creates a new instance of the [Board](API-Boards#board) object.

**Parameter:** id

The board's ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration#static-trelloauthorization-default--get-) will be used.

## Properties

### Manatee.Trello.ReadOnlyActionCollection Actions { get; }

Gets the collection of actions performed on and within this board.

### Manatee.Trello.ReadOnlyCardCollection Cards { get; }

Gets the collection of cards contained within this board.

#### Remarks

This property only exposes unarchived cards.

### DateTime CreationDate { get; }

Gets the creation date of the board.

### string Description { get; set; }

Gets or sets the board's description.

### string Id { get; }

Gets the board's ID.

### bool? IsClosed { get; set; }

Gets or sets whether this board is closed.

### bool? IsSubscribed { get; set; }

Gets or sets whether the current member is subscribed to this board.

### [BoardLabelCollection](API-Boards#boardlabelcollection) Labels { get; }

Gets the collection of labels for this board.

### [ListCollection](API-Boards#listcollection) Lists { get; }

Gets the collection of lists on this board.

#### Remarks

This property only exposes unarchived lists.

### Manatee.Trello.ReadOnlyMemberCollection Members { get; }

Gets the collection of members on this board.

### [BoardMembershipCollection](API-Boards#boardmembershipcollection) Memberships { get; }

Gets the collection of members and their privileges on this board.

### string Name { get; set; }

Gets or sets the board's name.

### Manatee.Trello.Organization Organization { get; set; }

Gets or sets the organization to which this board belongs.

#### Remarks

Setting null makes the board's first admin the owner.

### [BoardPersonalPreferences](API-Boards#boardpersonalpreferences) PersonalPreferences { get; }

Gets the set of preferences for the board.

### Manatee.Trello.ReadOnlyPowerUpDataCollection PowerUpData { get; }

Gets specific data regarding power-ups.

### Manatee.Trello.ReadOnlyPowerUpCollection PowerUps { get; }

Gets metadata about any active power-ups.

### [BoardPreferences](API-Boards#boardpreferences) Preferences { get; }

Gets the set of preferences for the board.

### string Url { get; }

Gets the board's URI.

## Events

### Action<Board, IEnumerable<string>> Updated

Raised when data on the board is updated.

## Methods

### void Delete()

Deletes the card.

#### Remarks

This permanently deletes the card from Trello's server, however, this object will remain in memory and all properties will remain accessible.

### void Refresh()

Marks the board to be refreshed the next time data is accessed.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

#### Filterpriority

2

# BoardLabelCollection

A collection of labels for boards.

# ListCollection

A collection of lists.

# BoardBackground

Represents a background image for a board.

## Properties

### static [BoardBackground](API-Boards#boardbackground) Blue { get; }

The standard blue board background.

### static [BoardBackground](API-Boards#boardbackground) Green { get; }

The standard green board background.

### static [BoardBackground](API-Boards#boardbackground) Grey { get; }

The standard grey board background.

### static [BoardBackground](API-Boards#boardbackground) Lime { get; }

The standard bright green board background.

### static [BoardBackground](API-Boards#boardbackground) Orange { get; }

The standard orange board background.

### static [BoardBackground](API-Boards#boardbackground) Pink { get; }

The standard pink board background.

### static [BoardBackground](API-Boards#boardbackground) Purple { get; }

The standard purple board background.

### static [BoardBackground](API-Boards#boardbackground) Red { get; }

The standard red board background.

### static [BoardBackground](API-Boards#boardbackground) Sky { get; }

The standard light blue board background.

### Manatee.Trello.WebColor Color { get; }

Gets the color of a stock solid-color background.

### string Id { get; }

Gets the background's ID.

### string Image { get; }

Gets the image of a background.

### bool? IsTiled { get; }

Gets whether the image is tiled when displayed.

### Manatee.Trello.ReadOnlyBoardBackgroundScalesCollection ScaledImages { get; }

Gets a collections of scaled background images.

# BoardMembershipCollection

A collection of board memberships.

# BoardMembership

Represents the permission level a member has on a board.

## Properties

### DateTime CreationDate { get; }

Gets the creation date of the membership.

### string Id { get; }

Gets the membership definition's ID.

### bool? IsDeactivated { get; }

Gets whether the member has accepted the invitation to join Trello.

### Manatee.Trello.Member Member { get; }

Gets the member.

### BoardMembershipType? MemberType { get; set; }

Gets the membership's permission level.

## Events

### Action<BoardMembership, IEnumerable<string>> Updated

Raised when data on the membership is updated.

## Methods

### void Refresh()

Marks the board membership to be refreshed the next time data is accessed.

# BoardMembershipType

Enumerates known board membership types.

## Fields

### static [BoardMembershipType](API-Boards#boardmembershiptype) Admin

Indicates the member is an admin of the board.

### static [BoardMembershipType](API-Boards#boardmembershiptype) Ghost

Indicates the member has been invited, but has not yet joined Trello.

### static [BoardMembershipType](API-Boards#boardmembershiptype) Normal

Indicates the member is a normal member of the board.

### static [BoardMembershipType](API-Boards#boardmembershiptype) Observer

Indicates the member is may only view the board.

### static [BoardMembershipType](API-Boards#boardmembershiptype) Unknown

Not recognized. May have been created since the current version of this API.

# BoardPreferences

Represents the preferences for a board.

## Properties

### bool? AllowSelfJoin { get; set; }

Gets or sets whether any Trello member may join the board themselves or if an invitation must be sent.

### [BoardBackground](API-Boards#boardbackground) Background { get; set; }

Gets or sets the background of the board.

### CardAgingStyle? CardAgingStyle { get; set; }

Gets or sets the card aging style for the Card Aging power up.

### BoardCommentPermission? Commenting { get; set; }

Gets or sets whether commenting is enabled and which members are allowed to add comments.

### BoardInvitationPermission? Invitations { get; set; }

Gets or sets which members may invite others to the board.

### bool? IsCalendarFeedEnabled { get; set; }

Gets or sets whether the calendar feed is enabled.

### BoardPermissionLevel? PermissionLevel { get; set; }

Gets or sets the general visibility of the board.

### bool? ShowCardCovers { get; set; }

Gets or sets whether card covers are shown.

### BoardVotingPermission? Voting { get; set; }

Gets or sets whether voting is enabled and which members are allowed to vote.

# BoardPersonalPreferences

Represents the user-specific preferences for a board.

## Properties

### Manatee.Trello.List EmailList { get; set; }

Gets or sets the Manatee.Trello.List which will be used to post new cards submitted by email.

### Manatee.Trello.Position EmailPosition { get; set; }

Gets or sets the Manatee.Trello.Position within a Manatee.Trello.List which will be used to post new cards submitted by email.

### bool? ShowListGuide { get; set; }

Gets or sets whether to show the list guide.

#### Remarks

It appears that this may be deprecated by Trello.

### bool? ShowSidebar { get; set; }

Gets or sets whether to show the side bar.

### bool? ShowSidebarActivity { get; set; }

Gets or sets whether to show the activity list in the side bar.

#### Remarks

It appears that this may be deprecated by Trello.

### bool? ShowSidebarBoardActions { get; set; }

Gets or sets whether to show the board action list in the side bar.

#### Remarks

It appears that this may be deprecated by Trello.

### bool? ShowSidebarMembers { get; set; }

Gets or sets whether to show the board members in the side bar.

#### Remarks

It appears that this may be deprecated by Trello.

