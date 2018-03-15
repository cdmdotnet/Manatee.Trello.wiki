# TrelloConfiguration

Exposes a set of run-time options for Manatee.Trello.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- TrelloConfiguration

# TrelloProcessor

Provides options and control for the internal request queue processor.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- TrelloProcessor

## Methods

### static void CancelPendingRequests()

Cancels any requests that are still pending. This applies to both downloads and uploads.

### static void Flush()

Signals the processor that the application is shutting down. The processor will perform a &quot;last call&quot; for pending requests.

# TrelloAuthorization

Contains authorization tokens needed to connect to Trello&#39;s API.

**Assembly:** Manatee.Trello.dll

**Inheritance hierarchy:**

- Object
- TrelloAuthorization

