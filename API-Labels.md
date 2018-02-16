# Label

A label.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Label

## Properties

### [Board](API-Boards#board) Board { get; }

Gets the [Board](API-Labels#board-board--get-) on which the label is defined.

### LabelColor? Color { get; set; }

Gets and sets the color. Use null for no color.

### DateTime CreationDate { get; }

Gets the creation date of the label.

### string Id { get; }

Gets the label&#39;s ID.

### string Name { get; set; }

Gets and sets the label&#39;s name.

### int? Uses { get; }

Gets the number of cards which use this label.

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

Adds a label to the collection.

**Parameter:** label

The label to add.

### void Remove(Label label)

Removes a label from the collection.

**Parameter:** label

The label to add.

