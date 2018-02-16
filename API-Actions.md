# Action

Represents an action performed on Trello objects.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Action

## Constructors

### Action(string id, TrelloAuthorization auth)

Creates a new [Action](API-Actions#action) object.

**Parameter:** id

The action&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided,
[TrelloAuthorization.Default](API-Configuration#static-trelloauthorization-default--get-) will be used.

## Properties

### DateTime CreationDate { get; }

Gets the creation date of the action.

### [Member](API-Members#member) Creator { get; }

Gets the member who performed the action.

### [ActionData](API-Actions#actiondata) Data { get; }

Gets any data associated with the action.

### DateTime? Date { get; }

Gets the date and time at which the action was performed.

### string Id { get; }

Gets the action&#39;s ID.

### [ActionType](API-Actions#actiontype)? Type { get; }

Gets the type of action.

## Events

### Action&lt;Action, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the action is updated.

# ActionData

Exposes any data associated with an action.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ActionData

## Properties

### [Attachment](API-Attachments#attachment) Attachment { get; }

Gets an assocated attachment.

### [Board](API-Boards#board) Board { get; }

Gets an assocated board.

### [Board](API-Boards#board) BoardSource { get; }

Gets an assocated board.

### [Board](API-Boards#board) BoardTarget { get; }

Gets an assocated board.

### [Card](API-Cards#card) Card { get; }

Gets an assocated card.

### [Card](API-Cards#card) CardSource { get; }

Gets an assocated card.

### [CheckItem](API-Cards#checkitem) CheckItem { get; }

Gets an assocated checklist item.

### [CheckList](API-Cards#checklist) CheckList { get; }

Gets an assocated checklist.

### DateTime? LastEdited { get; }

Gets the date/time a comment was last edited.

### [List](API-Lists#list) List { get; }

Gets an assocated list.

### [List](API-Lists#list) ListAfter { get; }

Gets the current list.

#### Remarks

For some action types, this information may be in the [List](API-Actions#list-list--get-)
or [OldList](API-Actions#list-oldlist--get-) properties.

### [List](API-Lists#list) ListBefore { get; }

Gets the previous list.

#### Remarks

For some action types, this information may be in the [List](API-Actions#list-list--get-)
or [OldList](API-Actions#list-oldlist--get-) properties.

### [Member](API-Members#member) Member { get; }

Gets an assocated member.

### string OldDescription { get; }

Gets the previous description.

### [List](API-Lists#list) OldList { get; }

Gets the previous list.

#### Remarks

For some action types, this information may be in the [ListAfter](API-Actions#list-listafter--get-)
or [ListBefore](API-Actions#list-listbefore--get-) properties.

### [Position](API-Common-Types#position) OldPosition { get; }

Gets the previous position.

### string OldText { get; }

Gets the previous text value.

### [Organization](API-Organizations#organization) Organization { get; }

Gets an associated organization.

### [PowerUpBase](API-Power-Ups#powerupbase) PowerUp { get; }

Gets an associated power-up.

### string Text { get; set; }

Gets assocated text.

### string Value { get; }

Gets a custom value associate with the action if any.

### bool? WasArchived { get; }

Gets whether the object was previously archived.

# ActionType

Enumerates known types of [Action](API-Actions#action)s.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- ActionType

## Fields

### AddAttachmentToCard

Indicates an [Attachment](API-Attachments#attachment) was added to a [Card](API-Cards#card).

### AddChecklistToCard

Indicates a [CheckList](API-Cards#checklist) was added to a [Card](API-Cards#card).

### AddMemberToBoard

Indicates a [Member](API-Members#member) was added to a [Board](API-Boards#board).

### AddMemberToCard

Indicates a [Member](API-Members#member) was added to a [Card](API-Cards#card).

### AddMemberToOrganization

Indicates a [Member](API-Members#member) was added to an [Organization](API-Organizations#organization).

### AddToOrganizationBoard

Indicates a [Organization](API-Organizations#organization) was added to a [Board](API-Boards#board).

### All

Indicates all action types

### CommentCard

Indicates a comment was added to a [Card](API-Cards#card).

### ConvertToCardFromCheckItem

Indicates a [CheckList](API-Cards#checklist) item was converted to [Card](API-Cards#card).

### CopyBoard

Indicates a [Board](API-Boards#board) was copied.

### CopyCard

Indicates a [Card](API-Cards#card) was copied.

### CopyCommentCard

Indicates a comment was copied from one [Card](API-Cards#card) to another.

### CreateBoard

Indicates a [Board](API-Boards#board) was created.

### CreateCard

Indicates a [Card](API-Cards#card) was created.

### CreateList

Indicates a [List](API-Lists#list) was created.

### CreateOrganization

Indicates an [Organization](API-Organizations#organization) was created.

### DefaultForCardActions

Indictes the default set of values returned by [Actions](API-Cards#readonlyactioncollection-actions--get-).

### DeleteAttachmentFromCard

Indicates an [Attachment](API-Attachments#attachment) was deleted from a [Card](API-Cards#card).

### DeleteBoardInvitation

Indicates an invitation to a [Board](API-Boards#board) was rescinded.

### DeleteCard

Indicates a [Card](API-Cards#card) was deleted.

### DeleteOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations#organization) was rescinded.

### DisablePlugin

Indicates a plugin was disabled.

### DisablePowerUp

Indicates a power-up was disabled.

### EmailCard

Indicates a [Card](API-Cards#card) was created via email.

### EnablePlugin

Indicates a plugin was enabled.

### EnablePowerUp

Indicates a power-up was enabled.

### MakeAdminOfBoard

Indicates a [Member](API-Members#member) was made an admin of a [Board](API-Boards#board).

### MakeNormalMemberOfBoard

Indicates a [Member](API-Members#member) was made a normal [Member](API-Members#member) of a [Board](API-Boards#board).

### MakeNormalMemberOfOrganization

Indicates a [Member](API-Members#member) was made a normal [Member](API-Members#member) of an [Organization](API-Organizations#organization).

### MakeObserverOfBoard

Indicates a [Member](API-Members#member) was made an observer of a [Board](API-Boards#board).

### MemberJoinedTrello

Indicates a [Member](API-Members#member) joined Trello.

### MoveCardFromBoard

Indicates a [Card](API-Cards#card) was moved from one [Board](API-Boards#board) to another.

### MoveCardToBoard

Indicates a [Card](API-Cards#card) was moved from one [Board](API-Boards#board) to another.

### MoveListFromBoard

Indicates a [List](API-Lists#list) was moved from one [Board](API-Boards#board) to another.

### MoveListToBoard

Indicates a [List](API-Lists#list) was moved from one [Board](API-Boards#board) to another.

### RemoveChecklistFromCard

Indicates a [CheckList](API-Cards#checklist) was removed from a [Card](API-Cards#card).

### RemoveFromOrganizationBoard

Indicates an [Organization](API-Organizations#organization) was removed from a [Board](API-Boards#board).

### RemoveMemberFromCard

Indicates a [Member](API-Members#member) was removed from a [Card](API-Cards#card).

### UnconfirmedBoardInvitation

Indicates an invitation to a [Board](API-Boards#board) was created.

### UnconfirmedOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations#organization) was created.

### Unknown

Not recognized. May have been created since the current version of this API.

#### Remarks

This value is not supported by Trello&#39;s API.

### UpdateBoard

Indicates a [Board](API-Boards#board) was updated.

### UpdateCard

Indicates a [Card](API-Cards#card) was updated.

### UpdateCardClosed

Indicates a [Card](API-Cards#card) was archived or unarchived.

### UpdateCardDesc

Indicates a [Card](API-Cards#card) description was updated.

### UpdateCardIdList

Indicates a [Card](API-Cards#card) was moved to a new [List](API-Lists#list).

### UpdateCardName

Indicates a [Card](API-Cards#card) name was updated.

### UpdateCheckItemStateOnCard

Indicates a [CheckItem](API-Cards#checkitem) was checked or unchecked.

### UpdateChecklist

Indicates a [CheckList](API-Cards#checklist) was updated.

### UpdateList

Indicates a [Member](API-Members#member) updated a [List](API-Lists#list).

### UpdateListClosed

Indicates a [Member](API-Members#member) archived a [List](API-Lists#list).

### UpdateListName

Indicates a [Member](API-Members#member) updated the name of a [List](API-Lists#list).

### UpdateMember

Indicates a [Member](API-Members#member) was updated.

### UpdateOrganization

Indicates an [Organization](API-Organizations#organization) was updated.

# ReadOnlyActionCollection

A read-only collection of actions.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Action&gt;
- ReadOnlyActionCollection

# CommentCollection

A collection of comment actions.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Action&gt;
- ReadOnlyActionCollection
- CommentCollection

## Methods

### [Action](API-Actions#action) Add(string text)

Posts a new comment to a card.

**Parameter:** text

The content of the comment.

**Returns:** The [Action](API-Actions#action) associated with the comment.

