# IRestClientProvider

Defines methods required to create an instance of IRestClient.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestClientProvider

## Methods

### [IRestClient](API-Rest#irestclient) CreateRestClient(string apiBaseUrl)

Creates an instance of IRestClient.

**Parameter:** apiBaseUrl

The base URL to be used by the client

**Returns:** An instance of IRestClient.

# WebApiClientProvider

Implements IRestClientProvider for WebApi.

**Assembly:** Manatee.Trello.WebApi.dll

**Inheritance hierarchy:**

- Object
- WebApiClientProvider

## Constructors

### WebApiClientProvider()

Creates a new instance of the [WebApiClientProvider](API-Rest#webapiclientprovider) class.

## Methods

### [IRestClient](API-Rest#irestclient) CreateRestClient(string apiBaseUrl)

Creates an instance of IRestClient.

**Parameter:** apiBaseUrl

The base URL to be used by the client

**Returns:** An instance of IRestClient.

# IRestClient

Defines methods required to make RESTful calls.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestClient

## Methods

### Execute(IRestRequest request)

Makes a RESTful call and ignores any return data.

**Parameter:** request

The request.

### Execute(IRestRequest request)

Makes a RESTful call and ignores any return data.

**Type Parameter:** T (no constraints)

**Parameter:** request

The request.

# IRestRequestProvider

Defines methods to generate IRequest objects used to make RESTful calls.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestRequestProvider

# WebApiRequestProvider

Implements IRestRequestProvider for WebApi.

**Assembly:** Manatee.Trello.WebApi.dll

**Inheritance hierarchy:**

- Object
- WebApiRequestProvider

# IRestRequest

Defines properties and methods required to make RESTful requests.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestRequest

## Methods

### void AddBody(Object body)

Adds a body to the request.

**Parameter:** body

The body.

### void AddParameter(string name, Object value)

Explicitly adds a parameter to the request.

**Parameter:** name

The name.

**Parameter:** value

The value.

# RestMethod

Enumerates the RESTful call methods required by TrelloService.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- ValueType
- Enum
- RestMethod

## Fields

### Get

Indicates an HTTP GET operation.

### Put

Indicates an HTTP PUT operation.

### Post

Indicates an HTTP POST operation.

### Delete

Indicates an HTTP DELETE operation.

# RestFile

Defines a file to be included in a REST request.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- RestFile

## Fields

### static string ParameterKey

Defines a key to be used when attaching a file to a REST request.

# IRestResponse

Defines properties required for objects returned by RESTful calls.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestResponse

# IRestResponse&lt;T&gt;

Defines required properties returned by RESTful calls.

**Type Parameter:** T (no constraints)

The type expected to be returned by the call.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- IRestResponse&lt;T&gt;

