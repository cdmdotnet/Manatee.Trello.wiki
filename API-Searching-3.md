# Search

Performs a search.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Search

## Properties

### IEnumerable&lt;IAction&gt; Actions { get; }

Gets the collection of actions returned by the search.

### IEnumerable&lt;IBoard&gt; Boards { get; }

Gets the collection of boards returned by the search.

### IEnumerable&lt;ICard&gt; Cards { get; }

Gets the collection of cards returned by the search.

### IEnumerable&lt;IMember&gt; Members { get; }

Gets the collection of members returned by the search.

### IEnumerable&lt;IOrganization&gt; Organizations { get; }

Gets the collection of organizations returned by the search.

### string Query { get; }

Gets the query.

## Methods

### Task Refresh(CancellationToken ct)

Refreshes the search results.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# SearchQuery

Provides an easy mechanism to build search queries.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- SearchQuery

## Methods

### Manatee.Trello.ISearchQuery CreatedWithinDay()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past 24 hours.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery CreatedWithinDays(int days)

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past *days* days.

**Parameter:** days

The number of days.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery CreatedWithinMonth()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past month.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery CreatedWithinWeek()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past week.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery DueWithinDay()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the next 24 hours.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery DueWithinDays(int days)

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the next *days* hours.

**Parameter:** days

The number of days.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery DueWithinMonth()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the next month.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery DueWithinWeek()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the next week.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery EditedWithinDay()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past 24 hours.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery EditedWithinDays(int days)

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past *days* days.

**Parameter:** days

The number of days.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery EditedWithinMonth()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past month.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery EditedWithinWeek()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items due in the past week.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery IsArchived()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only archived items.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery IsOpen()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only unarchived items.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery IsStarred()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only starred items.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery Label(ILabel label)

Creates a new Manatee.Trello.ISearchQuery specifying a label search parameter.

**Parameter:** label

The label to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery Label(LabelColor labelColor)

Creates a new Manatee.Trello.ISearchQuery specifying a label color search parameter.

**Parameter:** labelColor

The label color to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery Member(IMember member)

Creates a new Manatee.Trello.ISearchQuery specifying a member search parameter.

**Parameter:** member

The member to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery Overdue()

Creates a new Manatee.Trello.ISearchQuery specifying a search parameter to restrict to only items which are overdue.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery Text(string text)

Creates a new Manatee.Trello.ISearchQuery specifying a text search parameter.

**Parameter:** text

The text to search for.

**Returns:** 

### Manatee.Trello.ISearchQuery TextInCheckLists(string text)

Creates a new Manatee.Trello.ISearchQuery specifying a text search parameter specific to check lists.

**Parameter:** text

The text to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery TextInComments(string text)

Creates a new Manatee.Trello.ISearchQuery specifying a text search parameter specific to card comments.

**Parameter:** text

The text to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery TextInDescription(string text)

Creates a new Manatee.Trello.ISearchQuery specifying a text search parameter specific to card descriptions.

**Parameter:** text

The text to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### Manatee.Trello.ISearchQuery TextInName(string text)

Creates a new Manatee.Trello.ISearchQuery specifying a text search parameter specific to card names.

**Parameter:** text

The text to search for.

**Returns:** A new Manatee.Trello.ISearchQuery parameter list.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

#### Filterpriority

2

# SearchModelType

Enumerates the model types for which one can search.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- SearchModelType

## Fields

### Actions

Indicates the search should return actions.

### Boards

Indicates the search should return boards.

### Cards

Indicates the search should return cards.

### Members

Indicates the search should return members.

### Organizations

Indicates the search should return organizations.

### All

Indicates the search should return all model types.

