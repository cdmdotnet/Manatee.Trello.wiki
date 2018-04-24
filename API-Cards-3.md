# Card

Represents a card.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Card

## Constructors

### Card(string id, TrelloAuthorization auth)

Creates a new instance of the [Card](API-Cards-3#card) object.

**Parameter:** id

The card&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration-3#static-trelloauthorization-default--get-) will be used.

#### Remarks

The supplied ID can be either the full or short ID.

## Properties

### static Manatee.Trello.Card+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IAction, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] Actions { get; }

Gets the collection of actions performed on this card.

#### Remarks

By default imposed by Trello, this contains actions of type [ActionType.CommentCard](API-Actions-3#static-actiontype-commentcard).

### Manatee.Trello.IAttachmentCollection Attachments { get; }

Gets the collection of attachments contained in the card.

### Manatee.Trello.IBadges Badges { get; }

Gets the badges summarizing the card&#39;s content.

### Manatee.Trello.IBoard Board { get; }

Gets the board to which the card belongs.

### Manatee.Trello.ICheckListCollection CheckLists { get; }

Gets the collection of checklists contained in the card.

### Manatee.Trello.ICommentCollection Comments { get; }

Gets the collection of comments made on the card.

### DateTime CreationDate { get; }

Gets the creation date of the card.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.ICustomField, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] CustomFields { get; }

Gets the collection of custom field values for the card.

### string Description { get; set; }

Gets or sets the card&#39;s description.

### DateTime? DueDate { get; set; }

Gets or sets the card&#39;s due date.

### string Id { get; }

Gets the card&#39;s ID.

### bool? IsArchived { get; set; }

Gets or sets whether the card is archived.

### bool? IsComplete { get; set; }

Gets or sets whether the card is complete. Associated with [DueDate](API-Cards-3#datetime-duedate--get-set-).

### bool? IsSubscribed { get; set; }

Gets or sets whether the current member is subscribed to the card.

### Manatee.Trello.ICheckList this[string key] { get; }

Retrieves a check list which matches the supplied key.

**Parameter:** key

The key to match.

#### Returns

The matching check list, or null if none found.

#### Remarks

Matches on checklist ID and name. Comparison is case-sensitive.

### Manatee.Trello.ICheckList this[int index] { get; }

Retrieves the check list at the specified index.

**Parameter:** index

The index.

**Exception:** System.ArgumentOutOfRangeException

*index* is less than 0 or greater than or equal to the number of elements in the collection.

#### Returns

The check list.

### Manatee.Trello.ICardLabelCollection Labels { get; }

Gets the collection of labels on the card.

### DateTime? LastActivity { get; }

Gets the most recent date of activity on the card.

### Manatee.Trello.IList List { get; set; }

Gets or sets the list to the card belongs.

### Manatee.Trello.IMemberCollection Members { get; }

Gets the collection of members who are assigned to the card.

### string Name { get; set; }

Gets or sets the card&#39;s name.

### [Position](API-Common-Types-3#position) Position { get; set; }

Gets or sets the card&#39;s position.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IPowerUpData, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] PowerUpData { get; }

Gets card-specific power-up data.

### int? ShortId { get; }

Gets the card&#39;s short ID.

### string ShortUrl { get; }

Gets the card&#39;s short URL.

#### Remarks

Because this value does not change, it can be used as a permalink.

### Manatee.Trello.ICardStickerCollection Stickers { get; }

Gets the collection of stickers which appear on the card.

### string Url { get; }

Gets the card&#39;s full URL.

#### Remarks

Trello will likely change this value as the name changes. You can use [ShortUrl](API-Cards-3#string-shorturl--get-) for permalinks.

### Manatee.Trello.IReadOnlyCollection`1[[Manatee.Trello.IMember, Manatee.Trello, Version=3.0.0.0, Culture=neutral, PublicKeyToken=f502fcc17fc907d6]] VotingMembers { get; }

Gets all members who have voted for this card.

## Events

### Action&lt;ICard, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the card is updated.

## Methods

### void ApplyAction(IAction action)

Applies the changes an action represents.

**Parameter:** action

The action.

### Task Delete(CancellationToken ct)

Deletes the card.

**Parameter:** ct

(Optional) A cancellation token for async processing.

#### Remarks

This permanently deletes the card from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the card data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

# ReadOnlyCardCollection

A read-only collection of cards.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ICard&gt;
- ReadOnlyCardCollection

## Properties

### Manatee.Trello.ICard this[string key] { get; }

Retrieves a card which matches the supplied key.

**Parameter:** key

The key to match.

#### Returns

The matching card, or null if none found.

#### Remarks

Matches on card ID and name. Comparison is case-sensitive.

## Methods

### void Filter(CardFilter filter)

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

# CardCollection

A collection of cards.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ICard&gt;
- ReadOnlyCardCollection
- CardCollection

## Methods

### Task&lt;ICard&gt; Add(ICard source, CancellationToken ct)

Creates a new card by copying a card.

**Parameter:** source

A card to copy. Default is null.

**Parameter:** ct

(Optional) A cancellation token for async processing.

**Returns:** The Manatee.Trello.ICard generated by Trello.

### Task&lt;ICard&gt; Add(string name, string sourceUrl, CancellationToken ct)

Creates a new card by importing data from a URL.

**Parameter:** name

The name of the card to add.

**Parameter:** sourceUrl



**Parameter:** ct

(Optional) A cancellation token for async processing.

**Returns:** The Manatee.Trello.ICard generated by Trello.

# Badges

Represents a collection of badges which summarize the contents of a card.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Badges

## Properties

### int? Attachments { get; }

Gets the number of attachments on this card.

### int? CheckItems { get; }

Gets the number of check items on this card.

### int? CheckItemsChecked { get; }

Gets the number of check items on this card which are checked.

### int? Comments { get; }

Gets the number of comments on this card.

### DateTime? DueDate { get; }

Gets the due date for this card.

### string FogBugz { get; }

Gets some FogBugz information.

### bool? HasDescription { get; }

Gets whether this card has a description.

### bool? HasVoted { get; }

Gets whether the current member has voted for this card.

### bool? IsComplete { get; }

Gets wheterh this card has been marked complete.

### bool? IsSubscribed { get; }

Gets whether the current member is subscribed to this card.

### int? Votes { get; }

Gets the number of votes for this card.

# CheckList

Represents a checklist.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- CheckList

## Constructors

### CheckList(string id, TrelloAuthorization auth)

Creates a new instance of the [CheckList](API-CheckLists-3#checklist) object.

**Parameter:** id

The check list&#39;s ID.

**Parameter:** auth

(Optional) Custom authorization parameters. When not provided, [TrelloAuthorization.Default](API-Configuration-3#static-trelloauthorization-default--get-) will be used.

## Properties

### static Manatee.Trello.CheckList+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### Manatee.Trello.IBoard Board { get; }

Gets the board on which the checklist belongs.

### Manatee.Trello.ICard Card { get; set; }

Gets or sets the card on which the checklist belongs.

### Manatee.Trello.ICheckItemCollection CheckItems { get; }

Gets the collection of items in the checklist.

### DateTime CreationDate { get; }

Gets the creation date of the checklist.

### string Id { get; }

Gets the checklist&#39;s ID.

### Manatee.Trello.ICheckItem this[string key] { get; }

Retrieves a check list item which matches the supplied key.

**Parameter:** key

The key to match.

#### Returns

The matching check list item, or null if none found.

#### Remarks

Matches on checkitem ID and name. Comparison is case-sensitive.

### Manatee.Trello.ICheckItem this[int index] { get; }

Retrieves the check list item at the specified index.

**Parameter:** index

The index.

**Exception:** System.ArgumentOutOfRangeException

*index* is less than 0 or greater than or equal to the number of elements in the collection.

#### Returns

The check list item.

### string Name { get; set; }

Gets the checklist&#39;s name.

### [Position](API-Common-Types-3#position) Position { get; set; }

Gets the checklist&#39;s position.

## Events

### Action&lt;ICheckList, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the check list is updated.

## Methods

### Task Delete(CancellationToken ct)

Deletes the checklist.

**Parameter:** ct

(Optional) A cancellation token for async processing.

#### Remarks

This permanently deletes the checklist from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the checklist data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

# CheckListCollection

A collection of checklists.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ICheckList&gt;
- ReadOnlyCheckListCollection
- CheckListCollection

## Methods

### Task&lt;ICheckList&gt; Add(string name, ICheckList source, CancellationToken ct)

Creates a new checklist, optionally by copying a checklist.

**Parameter:** name

The name of the checklist to add.

**Parameter:** source

A checklist to use as a template.

**Parameter:** ct

(Optional) A cancellation token for async processing.

**Returns:** The Manatee.Trello.ICheckList generated by Trello.

# CheckItem

Represents a checklist item.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- CheckItem

## Properties

### static Manatee.Trello.CheckItem+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### Manatee.Trello.ICheckList CheckList { get; set; }

Gets or sets the checklist to which the item belongs.

### DateTime CreationDate { get; }

Gets the creation date of the checklist item.

### string Id { get; }

Gets or sets the checklist item&#39;s ID.

### string Name { get; set; }

Gets or sets the checklist item&#39;s name.

### [Position](API-Common-Types-3#position) Position { get; set; }

Gets or sets the checklist item&#39;s position.

### [CheckItemState](API-CheckLists-3#checkitemstate)? State { get; set; }

Gets or sets the checklist item&#39;s state.

## Events

### Action&lt;ICheckItem, IEnumerable&lt;string&gt;&gt; Updated

Raised when data on the checklist item is updated.

## Methods

### Task Delete(CancellationToken ct)

Deletes the checklist item.

**Parameter:** ct

(Optional) A cancellation token for async processing.

#### Remarks

This permanently deletes the checklist item from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the checklist item data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

#### Filterpriority

2

# CheckItemCollection

A collection of checklist items.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ICheckItem&gt;
- ReadOnlyCheckItemCollection
- CheckItemCollection

## Methods

### Task&lt;ICheckItem&gt; Add(string name, CancellationToken ct)

Creates a new checklist item.

**Parameter:** name

The name of the checklist item to add.

**Parameter:** ct

(Optional) A cancellation token for async processing.

**Returns:** The Manatee.Trello.ICheckItem generated by Trello.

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

