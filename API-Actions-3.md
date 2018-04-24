# Action

Represents an action performed on Trello objects.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Action

## Constructors

### Action(string id, TrelloAuthorization auth)

Creates a new [Action](API-Actions-3#action) instance.

**Parameter:** id

The action&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration-3#static-trelloauthorization-default--get-) will be used.

## Properties

### static Manatee.Trello.Action+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### DateTime CreationDate { get; }

Gets the creation date of the action.

### Manatee.Trello.IMember Creator { get; }

Gets the member who performed the action.

### Manatee.Trello.IActionData Data { get; }

Gets any data associated with the action.

### DateTime? Date { get; }

Gets the date and time at which the action was performed.

### string Id { get; }

Gets an ID on which matching can be performed.

### [ActionType](API-Actions-3#actiontype)? Type { get; }

Gets the type of action.

## Events

### Action&lt;IAction, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the action is updated.

## Methods

### Task Delete(CancellationToken ct)

Deletes the action.

**Parameter:** ct

#### Remarks

This permanently deletes the action from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the action data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

# ActionData

Exposes any data associated with an action.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ActionData

## Properties

### Manatee.Trello.IAttachment Attachment { get; }

Gets an assocated attachment.

#### Associated Action Types

- AddAttachmentToCard
- DeleteAttachmentFromCard

### Manatee.Trello.IBoard Board { get; }

Gets an assocated board.

#### Associated Action Types

- AddMemberToBoard
- AddToOrganizationBoard
- CreateBoard
- DeleteBoardInvitation
- MakeAdminOfBoard
- MakeNormalMemberOfBoard
- MakeObserverOfBoard
- RemoveFromOrganizationBoard
- UnconfirmedBoardInvitation
- UpdateBoard

### Manatee.Trello.IBoard BoardSource { get; }

Gets an assocated board.

#### Associated Action Types

- CopyBoard

### Manatee.Trello.IBoard BoardTarget { get; }

Gets an assocated board.

#### Associated Action Types

- CopyBoardx

### Manatee.Trello.ICard Card { get; }

Gets an assocated card.

#### Associated Action Types

- AddAttachmentToCard
- AddChecklistToCard
- AddMemberToCard
- CommentCard
- ConvertToCardFromCheckItem
- CopyCommentCard
- CreateCard
- DeleteAttachmentFromCard
- DeleteCard
- EmailCard
- MoveCardFromBoard
- MoveCardToBoard
- RemoveChecklistFromCard
- RemoveMemberFromCard
- UpdateCard
- UpdateCardClosed
- UpdateCardDesc
- UpdateCardIdList
- UpdateCardName
- UpdateCheckItemStateOnCard

### Manatee.Trello.ICard CardSource { get; }

Gets an assocated card.

#### Associated Action Types

- CopyCard

### Manatee.Trello.ICheckItem CheckItem { get; }

Gets an assocated checklist item.

#### Associated Action Types

- ConvertToCardFromCheckItem
- UpdateCheckItemStateOnCard

### Manatee.Trello.ICheckList CheckList { get; }

Gets an assocated checklist.

#### Associated Action Types

- AddChecklistToCard
- RemoveChecklistFromCard
- UpdateChecklist

### Manatee.Trello.ICustomFieldDefinition CustomField { get; }

Gets an associated custom field definition.

#### Associated Action Types

- UpdateCustomField
- UpdateCustomFieldItem

### Manatee.Trello.ILabel Label { get; }

Gets the associated label.

#### Associated Action Types

- AddLabelToCard
- CreateLabel
- DeleteLabel
- RemoveLabelFromCard
- UpdateLabel

### DateTime? LastEdited { get; }

Gets the date/time a comment was last edited.

### Manatee.Trello.IList List { get; }

Gets an assocated list.

#### Associated Action Types

- CreateList
- MoveListFromBoard
- MoveListToBoard
- UpdateList
- UpdateListClosed
- UpdateListName

### Manatee.Trello.IList ListAfter { get; }

Gets the current list.

#### Associated Action Types

- UpdateCardIdList

#### Remarks

For some action types, this information may be in the [List](API-Actions-3#manateetrelloilist-list--get-) or [OldList](API-Actions-3#manateetrelloilist-oldlist--get-) properties.

### Manatee.Trello.IList ListBefore { get; }

Gets the previous list.

#### Associated Action Types

- UpdateCardIdList

#### Remarks

For some action types, this information may be in the [List](API-Actions-3#manateetrelloilist-list--get-) or [OldList](API-Actions-3#manateetrelloilist-oldlist--get-) properties.

### Manatee.Trello.IMember Member { get; }

Gets an assocated member.

#### Associated Action Types

- AddMemberToBoard
- AddMemberToCard
- AddMemberToOrganization
- MakeNormalMemberOfBoard
- MakeNormalMemberOfOrganization
- MemberJoinedTrello
- RemoveMemberFromCard
- UpdateMember

### string OldDescription { get; }

Gets the previous description.

#### Associated Action Types

- UpdateCard
- UpdateCardDesc

### Manatee.Trello.IList OldList { get; }

Gets the previous list.

#### Associated Action Types

- UpdateCard
- UpdateCardIdList

#### Remarks

For some action types, this information may be in the [ListAfter](API-Actions-3#manateetrelloilist-listafter--get-) or [ListBefore](API-Actions-3#manateetrelloilist-listbefore--get-) properties.

### [Position](API-Common-Types-3#position) OldPosition { get; }

Gets the previous position.

#### Associated Action Types

- UpdateCard
- UpdateList
- UpdateCustomField

### string OldText { get; }

Gets the previous text value.

#### Associated Action Types

- UpdateCard
- CommentCard

### Manatee.Trello.IOrganization Organization { get; }

Gets an associated organization.

#### Associated Action Types

- AddMemberToOrganization
- AddToOrganizationBoard
- CreateOrganization
- DeleteOrganizationInvitation
- MakeNormalMemberOfOrganization
- RemoveFromOrganizationBoard
- UnconfirmedOrganizationInvitation
- UpdateOrganization

### Manatee.Trello.IPowerUp PowerUp { get; }

Gets an associated power-up.

#### Associated Action Types

- DisablePowerUp
- EnablePowerUp

### string Text { get; set; }

Gets assocated text.

#### Associated Action Types

- CommentCard

### string Value { get; }

Gets a custom value associate with the action if any.

### bool? WasArchived { get; }

Gets whether the object was previously archived.

#### Associated Action Types

- UpdateCardClosed
- UpdateListClosed

# ActionType

Enumerates known types of [Action](API-Actions-3#action)s.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ValueType
- ActionType

## Fields

### static [ActionType](API-Actions-3#actiontype) AddAdminToBoard

Indicates a [Member](API-Members-3#member) was added to a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) AddAdminToOrganization

Indicates a [Member](API-Members-3#member) was added to a [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) AddAttachmentToCard

Indicates an [Attachment](API-Attachments-3#attachment) was added to a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) AddBoardsPinnedToMember

Indicates a [Member](API-Members-3#member) pinned a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) AddChecklistToCard

Indicates a [CheckList](API-CheckLists-3#checklist) was added to a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) AddLabelToCard

Indicates a [Label](API-Labels-3#label) was added to a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) AddMemberToBoard

Indicates a [Member](API-Members-3#member) was added to a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) AddMemberToCard

Indicates a [Member](API-Members-3#member) was added to a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) AddMemberToOrganization

Indicates a [Member](API-Members-3#member) was added to an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) AddToOrganizationBoard

Indicates a [Organization](API-Organizations-3#organization) was added to a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) CommentCard

Indicates a comment was added to a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) ConvertToCardFromCheckItem

Indicates a [CheckList](API-CheckLists-3#checklist) item was converted to [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) CopyBoard

Indicates a [Board](API-Boards-3#board) was copied.

### static [ActionType](API-Actions-3#actiontype) CopyCard

Indicates a [Card](API-Cards-3#card) was copied.

### static [ActionType](API-Actions-3#actiontype) CopyChecklist

Indicates a [CheckList](API-CheckLists-3#checklist) was copied.

### static [ActionType](API-Actions-3#actiontype) CopyCommentCard

Indicates a comment was copied from one [Card](API-Cards-3#card) to another.

### static [ActionType](API-Actions-3#actiontype) CreateBoard

Indicates a [Board](API-Boards-3#board) was created.

### static [ActionType](API-Actions-3#actiontype) CreateBoardInvitation

Indicates a [Member](API-Members-3#member) was invided to a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) CreateBoardPreference

Indicates a [Board](API-Boards-3#board) preference was created.

### static [ActionType](API-Actions-3#actiontype) CreateCard

Indicates a [Card](API-Cards-3#card) was created.

### static [ActionType](API-Actions-3#actiontype) CreateChecklist

Indicates a [CheckList](API-CheckLists-3#checklist) was created.

### static [ActionType](API-Actions-3#actiontype) CreateLabel

Indicates a [Label](API-Labels-3#label) was created.

### static [ActionType](API-Actions-3#actiontype) CreateList

Indicates a [List](API-Lists-3#list) was created.

### static [ActionType](API-Actions-3#actiontype) CreateOrganization

Indicates an [Organization](API-Organizations-3#organization) was created.

### static [ActionType](API-Actions-3#actiontype) CreateOrganizationInvitation

Indicates a [Member](API-Members-3#member) was invided to an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) DeleteAttachmentFromCard

Indicates an [Attachment](API-Attachments-3#attachment) was deleted from a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) DeleteBoardInvitation

Indicates an invitation to a [Board](API-Boards-3#board) was rescinded.

### static [ActionType](API-Actions-3#actiontype) DeleteCard

Indicates a [Card](API-Cards-3#card) was deleted.

### static [ActionType](API-Actions-3#actiontype) DeleteCheckItem

Indicates a [CheckItem](API-CheckLists-3#checkitem) was deleted.

### static [ActionType](API-Actions-3#actiontype) DeleteLabel

Indicates a [Label](API-Labels-3#label) was deleted.

### static [ActionType](API-Actions-3#actiontype) DeleteOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations-3#organization) was rescinded.

### static [ActionType](API-Actions-3#actiontype) DisablePlugin

Indicates a power-up was disabled.

### static [ActionType](API-Actions-3#actiontype) DisablePowerUp

Indicates a power-up was disabled.

### static [ActionType](API-Actions-3#actiontype) EmailCard

Indicates a [Card](API-Cards-3#card) was created via email.

### static [ActionType](API-Actions-3#actiontype) EnablePlugin

Indicates a power-up was enabled.

### static [ActionType](API-Actions-3#actiontype) EnablePowerUp

Indicates a power-up was enabled.

### static [ActionType](API-Actions-3#actiontype) MakeAdminOfBoard

Indicates a [Member](API-Members-3#member) was made an admin of a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) MakeAdminOfOrganization

Indicates a [Member](API-Members-3#member) was made an admin of an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) MakeNormalMemberOfBoard

Indicates a [Member](API-Members-3#member) was made a normal [Member](API-Members-3#member) of a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) MakeNormalMemberOfOrganization

Indicates a [Member](API-Members-3#member) was made a normal [Member](API-Members-3#member) of an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) MakeObserverOfBoard

Indicates a [Member](API-Members-3#member) was made an observer of a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) MemberJoinedTrello

Indicates a [Member](API-Members-3#member) joined Trello.

### static [ActionType](API-Actions-3#actiontype) MoveCardFromBoard

Indicates a [Card](API-Cards-3#card) was moved from one [Board](API-Boards-3#board) to another.

### static [ActionType](API-Actions-3#actiontype) MoveCardToBoard

Indicates a [Card](API-Cards-3#card) was moved from one [Board](API-Boards-3#board) to another.

### static [ActionType](API-Actions-3#actiontype) MoveListFromBoard

Indicates a [List](API-Lists-3#list) was moved from one [Board](API-Boards-3#board) to another.

### static [ActionType](API-Actions-3#actiontype) MoveListToBoard

Indicates a [List](API-Lists-3#list) was moved from one [Board](API-Boards-3#board) to another.

### static [ActionType](API-Actions-3#actiontype) RemoveAdminFromBoard

Indicates a [Member](API-Members-3#member) was removed as an admin from a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) RemoveAdminFromOrganization

Indicates a [Member](API-Members-3#member) was removed as an admin from an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) RemoveBoardsPinnedFromMember

Indicates an [Member](API-Members-3#member) unpinnned a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) RemoveChecklistFromCard

Indicates a [CheckList](API-CheckLists-3#checklist) was removed from a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) RemoveFromOrganizationBoard

Indicates an [Organization](API-Organizations-3#organization) was removed from a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) RemoveLabelFromCard

Indicates a [Label](API-Labels-3#label) was removed from a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) RemoveMemberFromBoard

Indicates a [Member](API-Members-3#member) was removed from a [Board](API-Boards-3#board).

### static [ActionType](API-Actions-3#actiontype) RemoveMemberFromCard

Indicates a [Member](API-Members-3#member) was removed from a [Card](API-Cards-3#card).

### static [ActionType](API-Actions-3#actiontype) RemoveMemberFromOrganization

Indicates a [Member](API-Members-3#member) was removed from an [Organization](API-Organizations-3#organization).

### static [ActionType](API-Actions-3#actiontype) UnconfirmedBoardInvitation

Indicates an invitation to a [Board](API-Boards-3#board) was created.

### static [ActionType](API-Actions-3#actiontype) UnconfirmedOrganizationInvitation

Indicates an invitation to an [Organization](API-Organizations-3#organization) was created.

### static [ActionType](API-Actions-3#actiontype) Unknown

Not recognized. May have been created since the current version of this API.

#### Remarks

This value is not supported by Trello&#39;s API.

### static [ActionType](API-Actions-3#actiontype) UpdateBoard

Indicates a [Board](API-Boards-3#board) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateCard

Indicates a [Card](API-Cards-3#card) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateCheckItem

Indicates a [CheckItem](API-CheckLists-3#checkitem) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateCheckItemStateOnCard

Indicates a [CheckList](API-CheckLists-3#checklist) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateChecklist

Indicates a [CheckList](API-CheckLists-3#checklist) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateCustomField

Indicates that a Manatee.Trello.CustomField was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateCustomFieldItem

Indicates that a Manatee.Trello.CustomField was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateLabel

Indicates a [Label](API-Labels-3#label) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateList

Indicates a [List](API-Lists-3#list) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateMember

Indicates a [Member](API-Members-3#member) was updated.

### static [ActionType](API-Actions-3#actiontype) UpdateOrganization

Indicates an [Organization](API-Organizations-3#organization) was updated.

### static [ActionType](API-Actions-3#actiontype) VoteOnCard

Indicates a [Member](API-Members-3#member) voted for a [Card](API-Cards-3#card).

## Properties

### static [ActionType](API-Actions-3#actiontype) All { get; }

Indicates all action types

### static [ActionType](API-Actions-3#actiontype) DefaultForCardActions { get; }

Indictes the default set of values returned by [Actions](API-Cards-3#manateetrelloireadonlycollection1manateetrelloiaction-manateetrello-version3000-cultureneutral-publickeytokenf502fcc17fc907d6-actions--get-).

## Methods

### static String[] GetNames()

Gets the names of this ActionType enumerated type.

**Returns:** 

### static Manatee.Trello.ActionType[] GetValues()

Gets all the values of this ActionType enumerated type.

**Returns:** 

### static [ActionType](API-Actions-3#actiontype) op_BitwiseAnd(ActionType lhs, ActionType rhs)

AND operator. And together ActionType instances.

**Parameter:** lhs



**Parameter:** rhs



**Returns:** 

### static [ActionType](API-Actions-3#actiontype) op_BitwiseOr(ActionType lhs, ActionType rhs)

OR operator. Or together ActionType instances.

**Parameter:** lhs



**Parameter:** rhs



**Returns:** 

### static bool op_Equality(ActionType lhs, ActionType rhs)

Equality operator.

**Parameter:** lhs



**Parameter:** rhs



**Returns:** 

### static [ActionType](API-Actions-3#actiontype) op_ExclusiveOr(ActionType lhs, ActionType rhs)

XOR operator. Xor together ActionType instances.

**Parameter:** lhs



**Parameter:** rhs



**Returns:** 

### static bool op_Inequality(ActionType lhs, ActionType rhs)

Inequality operator.

**Parameter:** lhs



**Parameter:** rhs



**Returns:** 

### int CompareTo(ActionType other)

Compares based on highest bit set. Instance with higher
bit set is bigger.

**Parameter:** other



**Returns:** 

### bool Equals(Object obj)

Overridden. Compares equality with another object.

**Parameter:** obj



**Returns:** 

### bool Equals(ActionType other)

Strongly-typed equality method.

**Parameter:** other



**Returns:** 

### bool Equals(Object obj)

Overridden. Compares equality with another object.

**Parameter:** obj



**Returns:** 

### bool Equals(Object obj)

Overridden. Compares equality with another object.

**Parameter:** obj



**Returns:** 

### IEnumerable&lt;ActionType&gt; GetFlags()

Gets all of the flags that are active in this instance.

**Returns:** 

### int GetHashCode()

Overridden. Gets the hash code of the internal BitArray.

**Returns:** 

### TypeCode GetTypeCode()

Returns TypeCode.Object.

**Returns:** 

### bool HasFlag(ActionType flags)

Checks *flags* to see if all the bits set in that flags are also set in this flags.

**Parameter:** flags



**Returns:** 

### string ToString()

Overridden. Returns a comma-separated string.

**Returns:** 

# ReadOnlyActionCollection

A read-only collection of actions.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IAction&gt;
- ReadOnlyActionCollection

## Methods

### void Filter(ActionType actionType)

Adds a filter to the collection.

**Parameter:** actionType

The action type.

### Task Refresh(CancellationToken ct)

Refreshes the collection.

**Parameter:** ct

**Returns:** A task.

### Task Refresh(CancellationToken ct)

Refreshes the collection.

**Parameter:** ct

**Returns:** A task.

# CommentCollection

A collection of [Action](API-Actions-3#action)s of types [ActionType.CommentCard](API-Actions-3#static-actiontype-commentcard) and [ActionType.CopyCommentCard](API-Actions-3#static-actiontype-copycommentcard).

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IAction&gt;
- ReadOnlyActionCollection
- CommentCollection

## Methods

### Task&lt;IAction&gt; Add(string text, CancellationToken ct)

Posts a new comment to a card.

**Parameter:** text

The content of the comment.

**Parameter:** ct

(Optional) A cancellation token for async processing.

**Returns:** The Manatee.Trello.IAction associated with the comment.

