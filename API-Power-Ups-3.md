# PowerUpBase

Provides a base implementation for Trello Power-Ups.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- PowerUpBase

## Properties

### string AdditionalInfo { get; }

Gets a URI that provides JSON-formatted data about the plugin.

### string Id { get; }

Gets the power-up&#39;s ID.

### bool? IsPublic { get; }

Gets or sets whether this power-up is closed.

### string Name { get; }

Gets the name of the power-up.

## Methods

### Task Refresh(CancellationToken ct)

Refreshes the power-up data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### string ToString()

Returns the [Name](API-Power-Ups-3#string-name--get-)

**Returns:** A string that represents the current object.

# UnknownPowerUp

Provides an implementation for an unknown power-up.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- PowerUpBase
- UnknownPowerUp

# ReadOnlyPowerUpCollection

A read-only collection of power-ups.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IPowerUp&gt;
- ReadOnlyPowerUpCollection

#### Remarks

If a power-up hasn&#39;t been registered, it will be instantiated using [UnknownPowerUp](API-Power-Ups-3#unknownpowerup).

## Methods

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# PowerUpData

Represents the data associated with a plugin.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- PowerUpData

## Properties

### string Id { get; }

Gets the ID associated with this particular data instance.

### string PluginId { get; }

Gets the ID for the power-up with which this data is associated.

### string Value { get; }

Gets the data as a string. This data will be JSON-encoded.

## Methods

### Task Refresh(CancellationToken ct)

Refreshes the power-up data... data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

# ReadOnlyPowerUpDataCollection

A read-only collection of power-up data.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IPowerUpData&gt;
- ReadOnlyPowerUpDataCollection

## Methods

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

### Task Refresh(CancellationToken ct)

Manually updates the collection&#39;s data.

**Parameter:** ct

(Optional) A cancellation token for async processing.

