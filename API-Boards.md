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

### [ReadOnlyActionCollection](API-Actions#readonlyactioncollection) Actions { get; }

Gets the collection of actions performed on and within this board.

### [ReadOnlyCardCollection](API-Cards#readonlycardcollection) Cards { get; }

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

### [BoardLabelCollection](API-Labels#boardlabelcollection) Labels { get; }

Gets the collection of labels for this board.

### [ListCollection](API-Lists#listcollection) Lists { get; }

Gets the collection of lists on this board.

#### Remarks

This property only exposes unarchived lists.

### [ReadOnlyMemberCollection](API-Members#readonlymembercollection) Members { get; }

Gets the collection of members on this board.

### [BoardMembershipCollection](API-Boards#boardmembershipcollection) Memberships { get; }

Gets the collection of members and their privileges on this board.

### string Name { get; set; }

Gets or sets the board's name.

### [Organization](API-Organizations#organization) Organization { get; set; }

Gets or sets the organization to which this board belongs.

#### Remarks

Setting null makes the board's first admin the owner.

### [BoardPersonalPreferences](API-Boards#boardpersonalpreferences) PersonalPreferences { get; }

Gets the set of preferences for the board.

### [ReadOnlyPowerUpDataCollection](API-Power-Ups#readonlypowerupdatacollection) PowerUpData { get; }

Gets specific data regarding power-ups.

### [ReadOnlyPowerUpCollection](API-Power-Ups#readonlypowerupcollection) PowerUps { get; }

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

# ReadOnlyBoardCollection

A read-only collectin of boards.

# BoardCollection

A collection of boards.

# BoardMembership

Represents the permission level a member has on a board.

## Properties

### DateTime CreationDate { get; }

Gets the creation date of the membership.

### string Id { get; }

Gets the membership definition's ID.

### bool? IsDeactivated { get; }

Gets whether the member has accepted the invitation to join Trello.

### [Member](API-Members#member) Member { get; }

Gets the member.

### [BoardMembershipType](API-Boards#boardmembershiptype)? MemberType { get; set; }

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

### static Admin

Indicates the member is an admin of the board.

### static Ghost

Indicates the member has been invited, but has not yet joined Trello.

### static Normal

Indicates the member is a normal member of the board.

### static Observer

Indicates the member is may only view the board.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardMembershipCollection

A collection of board memberships.

# BoardPreferences

Represents the preferences for a board.

## Properties

### bool? AllowSelfJoin { get; set; }

Gets or sets whether any Trello member may join the board themselves or if an invitation must be sent.

### [BoardBackground](API-Boards#boardbackground) Background { get; set; }

Gets or sets the background of the board.

### [CardAgingStyle](API-Boards#cardagingstyle)? CardAgingStyle { get; set; }

Gets or sets the card aging style for the Card Aging power up.

### [BoardCommentPermission](API-Boards#boardcommentpermission)? Commenting { get; set; }

Gets or sets whether commenting is enabled and which members are allowed to add comments.

### [BoardInvitationPermission](API-Boards#boardinvitationpermission)? Invitations { get; set; }

Gets or sets which members may invite others to the board.

### bool? IsCalendarFeedEnabled { get; set; }

Gets or sets whether the calendar feed is enabled.

### [BoardPermissionLevel](API-Boards#boardpermissionlevel)? PermissionLevel { get; set; }

Gets or sets the general visibility of the board.

### bool? ShowCardCovers { get; set; }

Gets or sets whether card covers are shown.

### [BoardVotingPermission](API-Boards#boardvotingpermission)? Voting { get; set; }

Gets or sets whether voting is enabled and which members are allowed to vote.

# CardAgingStyle

Enumerates the various styles of aging for the Card Aging power up.

## Fields

### static Pirate

Indicates that cards will age using a treasure map effect.

### static Regular

Indicates that cards will age by fading.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardCommentPermission

Enumerates known board commenting permission levels.

## Fields

### static Disabled

Indicates that no members may comment on cards.

### static Members

Indicates that only members of the board may comment on cards.

### static Observers

Indicates that observers may make comments on cards.

### static Org

Indicates that only members of the organization to which the board belongs may comment on cards.

### static Public

Indicates that any Trello member may comment on cards.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardInvitationPermission

Enumerates known board invitation permission levels.

## Fields

### static Admins

Indicates that only admins of the board may extend an invitation to joni the board.

### static Members

Indicates that any member of the board may extend an invitation to join the board.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardPermissionLevel

Enumerates known values for board permission levels

## Fields

### static Org

Indicates that the board may be viewed by any member of the organization to which the board belongs.

### static Private

Indicates that the board can only be viewed by its members.

### static Public

Indicates that anyone (even non-Trello users) may view the board.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardVotingPermission

Enumerates known voting permission levels for a board

## Fields

### static Disabled

Indicates that no members may vote on cards.

### static Members

Indicates that only members of the board may vote on cards.

### static Org

Indicates that only members of the organization to which the board belongs may vote on cards.

### static Public

Indicates that any Trello member may vote on cards.

### static Unknown

Not recognized. May have been created since the current version of this API.

# BoardPersonalPreferences

Represents the user-specific preferences for a board.

## Properties

### [List](API-Lists#list) EmailList { get; set; }

Gets or sets the [List](API-Lists#list) which will be used to post new cards submitted by email.

### [Position](API-Common-Types#position) EmailPosition { get; set; }

Gets or sets the [Position](API-Common-Types#position) within a [List](API-Lists#list) which will be used to post new cards submitted by email.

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

### [WebColor](API-Boards#webcolor) Color { get; }

Gets the color of a stock solid-color background.

### string Id { get; }

Gets the background's ID.

### string Image { get; }

Gets the image of a background.

### bool? IsTiled { get; }

Gets whether the image is tiled when displayed.

### [ReadOnlyBoardBackgroundScalesCollection](API-Boards#readonlyboardbackgroundscalescollection) ScaledImages { get; }

Gets a collections of scaled background images.

# ReadOnlyBoardBackgroundScalesCollection

A read-only collection of scaled versions of board backgrounds.

# WebColor

Defines a color in the RGB space.

## Constructors

### WebColor(ushort red, ushort green, ushort blue)

Creates a new instance of the [WebColor](API-Boards#webcolor) class.

**Parameter:** red

The red component.

**Parameter:** green

The green component.

**Parameter:** blue

The blue component.

### WebColor(string serialized)

Creates a new isntance of the [WebColor](API-Boards#webcolor) class.

**Parameter:** serialized

A string representation of RGB values in the format "#RRGGBB".

## Properties

### ushort Blue { get; }

Gets the blue component.

### ushort Green { get; }

Gets the green component.

### ushort Red { get; }

Gets the red component.

## Methods

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

#### Filterpriority

2

