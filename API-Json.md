# ISerializer

Defines methods required by the IRestClient to serialize an object to JSON.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- ISerializer

## Methods

### string Serialize(Object obj)

Serializes an object to JSON.

**Parameter:** obj

The object to serialize.

**Returns:** An equivalent JSON string.

# IDeserializer

Defines methods required by the IRestClient to deserialize a response from JSON to an object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IDeserializer

# ManateeSerializer

Wrapper class for the Manatee.Json.Serializer for use with RestSharp.

**Assembly:** Manatee.Trello.ManateeJson.dll

**Inheritance hierarchy:**

- Object
- ManateeSerializer

## Constructors

### ManateeSerializer()

Creates and initializes a new instance of the ManateeJsonSerializer class.

## Methods

### string Serialize(Object obj)

Serializes an object to JSON.

**Parameter:** obj

The object to serialize.

**Returns:** An equivalent JSON string.

# JsonDeserializeAttribute

Declares that the JSON property should be deserialized.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Attribute
- JsonDeserializeAttribute

# JsonSerializeAttribute

Declares that the JSON property should be serialized and whether it is optional or required.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Attribute
- JsonSerializeAttribute

# JsonSpecialSerializationAttribute

Declares that the JSON property has a special serialization.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Attribute
- JsonSpecialSerializationAttribute

# IJsonFactory

Creates instances of JSON interfaces.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonFactory

# ManateeFactory

Creates instances of JSON interfaces.

**Assembly:** Manatee.Trello.ManateeJson.dll

**Inheritance hierarchy:**

- Object
- ManateeFactory

# IJsonCacheable

Defines properties required for TrelloService to cache an item.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonCacheable

# IJsonAction

Defines the JSON structure for the Action object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonAction

# IJsonActionData

Defines the JSON structure for the ActionData object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonActionData

# IJsonActionOldData

Defines the JSON structure for the ActionOldData object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonActionOldData

# IJsonAttachment

Defines the JSON structure for the Attachment object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonAttachment

# IJsonBadges

Defines the JSON structure for the Badges object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBadges

# IJsonBoard

Defines the JSON structure for the Board object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoard

# IJsonBoardBackground

Defines the JSON structure for the BoardBackground object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoardBackground

# IJsonBoardMembership

Defines the JSON structure for the BoardMembership object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoardMembership

# IJsonBoardPersonalPreferences

Defines the JSON structure for the BoardPersonalPreferences object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoardPersonalPreferences

# IJsonBoardPreferences

Defines the JSON structure for the BoardPreferences object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoardPreferences

# IJsonBoardVisibilityRestrict

Defines the JSON structure for the BoardVisibilityRestrict object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonBoardVisibilityRestrict

# IJsonCard

Defines the JSON structure for the Card object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonCard

# IJsonCheckItem

Defines the JSON structure for the CheckItem object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonCheckItem

# IJsonCheckList

Defines the JSON structure for the CheckList object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonCheckList

# IJsonImagePreview

Defines the JSON structure for the AttachmentPreview object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonImagePreview

# IJsonLabel

Defines the JSON structure for the Label object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonLabel

# IJsonList

Defines the JSON structure for the List object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonList

# IJsonMember

Defines the JSON structure for the Member object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonMember

# IJsonMemberPreferences

Defines the JSON structure for the MemberPreferences object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonMemberPreferences

# IJsonMemberSearch

Defines the JSON structure for a member search.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonMemberSearch

# IJsonNotification

Defines the JSON structure for the Notification object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonNotification

# IJsonNotificationData

Defines the JSON structure for the NotificationData object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonNotificationData

# IJsonNotificationOldData

Defines the JSON structure for the ActionOldData object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonNotificationOldData

# IJsonOrganization

Defines the JSON structure for the Organization object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonOrganization

# IJsonOrganizationMembership

Defines the JSON structure for the OrganizationMembership object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonOrganizationMembership

# IJsonOrganizationPreferences

Defines the JSON structure for the OrganizationPreferences object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonOrganizationPreferences

# IJsonParameter

Defines the JSON structure for a single-value parameter.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonParameter

# IJsonPosition

Defines the JSON structure for the Position object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonPosition

# IJsonPowerUp

Defines the JSON structure for the PowerUp object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonPowerUp

# IJsonPowerUpData

Defines the JSON structure for the PowerUpData object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonPowerUpData

# IJsonSearch

Defines the JSON structure for the Search object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonSearch

# IJsonSticker

Defines the JSON structure for the Sticker object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonSticker

# IJsonToken

Defines the JSON structure for the Token object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonToken

# TokenModelType

Enumerates the model types to which a user token may grant access.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- TokenModelType

## Fields

### Unknown

Assigned when the model type is not recognized.

### Member

Indicates the model is one or more Members.

### Board

Indicates the model is one or more Boards.

### Organization

Indicates the model is one or more Organizations.

# IJsonTokenPermission

Defines the JSON structure for the TokenPermission object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonTokenPermission

# IJsonWebhook

Defines the JSON structure for the Webhook object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonWebhook

# IJsonWebhookNotification

Defines the JSON structure for the WebhookNotification object.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IJsonWebhookNotification

