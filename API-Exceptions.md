# TrelloInteractionException

Thrown when Trello reports an error with a request.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Exception
- TrelloInteractionException

## Constructors

### TrelloInteractionException(Exception innerException)

Creates a new instance of the TrelloInteractionException class.

**Parameter:** innerException

The exception which occurred during the call.

### TrelloInteractionException(string message, Exception innerException)

Creates a new instance of the TrelloInteractionException class.

**Parameter:** message

A custom message.

**Parameter:** innerException

The exception which occurred during the call.

### Exception(string message, Exception innerException)

Creates a new instance of the TrelloInteractionException class.

**Parameter:** message

A custom message.

**Parameter:** innerException

The exception which occurred during the call.

# ValidationException&lt;T&gt;

**Type Parameter:** T

Thrown when validation fails on a Trello object property.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- Exception
- ValidationException&lt;T&gt;

## Properties

### IEnumerable&lt;string&gt; Errors { get; }

Gets a collection of errors that occurred while validating the value.

