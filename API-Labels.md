# Label

A label.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Label

## Methods

### void Delete()

Permanently deletes the label and all of its usages from Trello.

#### Remarks

This instance will remain in memory and all properties will remain accessible. Any cards that have the label assigned will update as normal.

### void Refresh()

Marks the label to be refreshed the next time data is accessed.

### string ToString()

Returns the Manatee.Trello.Label.Name and Manatee.Trello.Label.Color.

**Returns:** A string that represents the current object.

# BoardLabelCollection

A collection of labels for boards.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Label&gt;
- BoardLabelCollection

# CardLabelCollection

A collection of labels for cards.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;Label&gt;
- CardLabelCollection

## Methods

### void Add(Label label)

Adds an existing label to the card.

**Parameter:** label

The label to add.

### void Remove(Label label)

Removes a label from the collection.

**Parameter:** label

The label to add.

