# Action

Documents all of the activities in Trello.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Action

## Constructors

### Action(string id, TrelloAuthorization auth)

Creates a new [Action](API-Actions#action) instance.

**Parameter:** id

The action&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, Manatee.Trello.TrelloAuthorization.Default will be used.

## Events

### Action&lt;Action, IEnumerable&lt;string&gt;&gt; Updated

Raised when any data on the [Action](API-Actions#action) instance is updated.

# ActionData

Exposes any data associated with an action.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ActionData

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

Indicates a [CheckItem](API-Cards#checkitem) item was converted to [Card](API-Cards#card).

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

Indictes the default set of values returned by Manatee.Trello.Card.Actions.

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

Indicates a[List](API-Lists#list) was updated.

### UpdateListClosed

Indicates a [List](API-Lists#list) was archived.

### UpdateListName

Indicates the name of a [List](API-Lists#list) was updated.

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

A collection of [Action](API-Actions#action)s of types [ActionType.CommentCard](API-Actions#commentcard) and [ActionType.CopyCommentCard](API-Actions#copycommentcard).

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

