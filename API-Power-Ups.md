# PowerUpBase

Provides a base implementation for Trello Power-Ups.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- PowerUpBase

## Methods

### string ToString()

Returns the Manatee.Trello.PowerUpBase.Name

**Returns:** A string that represents the current object.

# UnknownPowerUp

Provides an implementation for an unknown power-up.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- PowerUpBase
- UnknownPowerUp

# ReadOnlyPowerUpCollection

A read-only collection of power-ups.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;IPowerUp&gt;
- ReadOnlyPowerUpCollection

#### Remarks

If a power-up hasn&#39;t been registered, it will be instantiated using [UnknownPowerUp](API-Power-Ups#unknownpowerup).

# PowerUpData

Represents the data associated with a power-up.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- PowerUpData

# ReadOnlyPowerUpDataCollection

A read-only collection of power-up data.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;PowerUpData&gt;
- ReadOnlyPowerUpDataCollection

# OrganizationMembershipCollection

A collection of organization memberships.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ReadOnlyCollection&lt;OrganizationMembership&gt;
- ReadOnlyOrganizationMembershipCollection
- OrganizationMembershipCollection

## Methods

### void Add(Member member, OrganizationMembershipType membership)

Adds a member to an organization with specified privileges.

**Parameter:** member

The member to add.

**Parameter:** membership

The membership type.

### void Remove(Member member)

Removes a member from an organization.

**Parameter:** member

The member to remove.

# OrganizationPreferences

Represents the preferences for an organization.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- OrganizationPreferences

