# `TrelloConfiguration`

Exposes a set of run-time options for Manatee.Trello.

## Properties

### `static ICache Cache { get; set; }`

Provides a cache to manage all Trello objects.

### `static TimeSpan ChangeSubmissionTime { get; set; }`

Specifies a length of time an object holds changes before it submits them. The timer is reset with every change. Default is 100 ms.

#### Remarks

Setting a value of 0 ms will result in instant upload of changes, dramatically increasing call volume and slowing performance.

### `static TimeSpan DelayBetweenRetries { get; set; }`

Specifies a delay between retry attempts.

### `static IDeserializer Deserializer { get; set; }`

Specifies the deserializer for the REST client.

### `static TimeSpan ExpiryTime { get; set; }`

Specifies a length of time after which each Trello object will be marked as expired. Default is 30 seconds.

### `static IJsonFactory JsonFactory { get; set; }`

Provides a factory which is used to create instances of JSON objects.

### `static ILog Log { get; set; }`

Provides logging for Manatee.Trello. The default log writes to the Console window.

### `static int MaxRetryCount { get; set; }`

Specifies a maximum number of retries allowed before an error is thrown.

### `static IRestClientProvider RestClientProvider { get; set; }`

Specifies the REST client provider.

### `static Func<IRestResponse, int, bool> RetryPredicate { get; set; }`

Specifies a predicate to execute to determine if a retry should be attempted.

#### Remarks

Arguments are: Manatee.Trello.Rest.IRestResponse - True if the call should be retried; false otherwise.

### `static IList<HttpStatusCode> RetryStatusCodes { get; }`

Specifies which HTTP response status codes should trigger an automatic retry.

### `static ISerializer Serializer { get; set; }`

Specifies the serializer for the REST client.

### `static bool ThrowOnTrelloError { get; set; }`

Specifies whether the service should throw an exception when an error is received from Trello. Default is true.

# `TrelloProcessor`

Provides options and control for the internal request queue processor.

## Properties

### `static int ConcurrentCallCount { get; set; }`

Specifies the number of concurrent calls to the Trello API that the processor can make. Default is 1.

## Methods

### `static void CancelPendingRequests()`

Cancels any requests that are still pending. This applies to both downloads and uploads.

### `static void Flush()`

Signals the processor that the application is shutting down. The processor will perform a "last call" for pending requests.

# `TrelloAuthorization`

Contains authorization tokens needed to connect to trello.com.

## Properties

### `static TrelloAuthorization Default { get; }`

Gets the default authorization.

### `string AppKey { get; set; }`

The token which identifies the application attempting to connect.

### `string UserToken { get; set; }`

The token which identifies special permissions as granted by a specific user.

