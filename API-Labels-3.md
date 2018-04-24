# Label

A label.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- Label

## Properties

### static Manatee.Trello.Label+Fields DownloadedFields { get; set; }

Specifies which fields should be downloaded.

### Manatee.Trello.IBoard Board { get; }

Gets the board on which the label is defined.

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

## Methods

### Task Delete(CancellationToken ct)

Deletes the label. All usages of the label will also be removed.

**Parameter:** ct

(Optional) A cancellation token for async processing.

#### Remarks

This permanently deletes the label from Trello&#39;s server, however, this object will remain in memory and all properties will remain accessible.

### Task Refresh(CancellationToken ct)

Refreshes the label data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns a string that represents the current object.

**Returns:** A string that represents the current object.

# BoardLabelCollection

A collection of labels for boards.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ILabel&gt;
- BoardLabelCollection

## Methods

### void Filter(LabelColor labelColor)

Adds a filter to the collection.

**Parameter:** labelColor

The filter value.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# CardLabelCollection

A collection of labels for cards.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;ILabel&gt;
- CardLabelCollection

## Methods

### Task Add(ILabel label, CancellationToken ct)

Adds a label to the collection.

**Parameter:** label

The label to add.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Remove(ILabel label, CancellationToken ct)

Removes a label from the collection.

**Parameter:** label

The label to add.

**Parameter:** ct

(Optional) A cancellation token for async processing.

