# TrelloConfiguration

Exposes a set of run-time options for Manatee.Trello.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- TrelloConfiguration

## Properties

### static Manatee.Trello.ICache Cache { get; set; }

Provides a cache to manage all Trello objects.

### static TimeSpan ChangeSubmissionTime { get; set; }

Specifies a length of time an object holds changes before it submits them. The timer is reset with every change. Default is 100 ms.

#### Remarks

Setting a value of 0 ms will result in instant upload of changes, dramatically increasing call volume and slowing performance.

### static TimeSpan DelayBetweenRetries { get; set; }

Specifies a delay between retry attempts.

### static [IDeserializer](API-Json-3#ideserializer) Deserializer { get; set; }

Specifies the deserializer for the REST client.

### static [IJsonFactory](API-Json-3#ijsonfactory) JsonFactory { get; set; }

Provides a factory which is used to create instances of JSON objects.

### static Manatee.Trello.ILog Log { get; set; }

Provides logging for Manatee.Trello. The default log writes to the Console window.

### static int MaxRetryCount { get; set; }

Specifies a maximum number of retries allowed before an error is thrown.

### static bool RemoveDeletedItemsFromCache { get; set; }

Specifies whether deleted items should be removed from the cache. The default is true.

### static [IRestClientProvider](API-Rest-3#irestclientprovider) RestClientProvider { get; set; }

Specifies the REST client provider.

### static Func&lt;IRestResponse, int, bool&gt; RetryPredicate { get; set; }

Specifies a predicate to execute to determine if a retry should be attempted. The default simply uses [TrelloConfiguration.MaxRetryCount](API-Configuration-3#static-int-maxretrycount--get-set-) and [TrelloConfiguration.DelayBetweenRetries](API-Configuration-3#static-timespan-delaybetweenretries--get-set-).

#### Remarks

Parameters:

- [IRestResponse](API-Rest-3#irestresponse) - The response object from the REST provider. Will need to be cast to the appropriate type.
- System.Int32 - The number of retries attempted.

Return value:

- System.Boolean - True if the call should be retried; false otherwise.

### static IList&lt;HttpStatusCode&gt; RetryStatusCodes { get; }

Specifies which HTTP response status codes should trigger an automatic retry.

### static [ISerializer](API-Json-3#iserializer) Serializer { get; set; }

Specifies the serializer for the REST client.

### static bool ThrowOnTrelloError { get; set; }

Specifies whether the service should throw an exception when an error is received from Trello. Default is true.

# TrelloProcessor

Provides options and control for the internal request queue processor.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- TrelloProcessor

## Methods

### static Task Flush()

Signals the processor that the application is shutting down. The processor will perform a &quot;last call&quot; for pending requests.

### static void ProcessNotification(string content, TrelloAuthorization auth)

Processes webhook notification content.

**Parameter:** content

The string content of the notification.

**Parameter:** auth

The [TrelloAuthorization](API-Configuration-3#trelloauthorization) under which the notification should be processed

# TrelloAuthorization

Contains authorization tokens needed to connect to Trello&#39;s API.

**Assembly:** Manatee.Trello.dll

**Namespace:** Manatee.Trello

**Inheritance hierarchy:**

- Object
- TrelloAuthorization

## Properties

### static [TrelloAuthorization](API-Configuration-3#trelloauthorization) Default { get; }

Gets the default authorization.

### string AppKey { get; set; }

The token which identifies the application attempting to connect.

### string UserToken { get; set; }

The token which identifies special permissions as granted by a specific user.

