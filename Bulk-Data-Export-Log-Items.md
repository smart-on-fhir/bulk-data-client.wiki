## Common fields in all events

| field       | type     | description                                            |
|-------------|----------|--------------------------------------------------------|
| exportId    | `string` | unique identifier for this bulk export run (see [Resumed exports](#resumed-exports)) |
| timestamp   | `string` | event time in ISO-8601 with local timezone             |
| eventId     | `string` | id of the event, one from the list below               |
| eventDetail | `object` | object describing event, see eventDetail options below |
| ...other    | `any`    | Clients can add other properties to every event        |


## Logged Events

- [**`kickoff`**              - Kick-off response (export started)](#kickoff)
- [**`status_progress`**      - Status response with response code of 202 or 200 while the export is ongoing](#status_progress)
- [**`status_page_complete`** - Manifest response received](#status_page_complete)
- [**`status_complete`**      - Status response when all files are ready for download](#status_complete)
- [**`manifest_complete`**    - Shows when all manifest pages have been downloaded](#manifest_complete)
- [**`status_error`**         - Status response with response code other than 202 and 200](#status_error)
- [**`download_request`**     - File download started](#download_request)
- [**`download_complete`**    - File download completed](#download_complete)
- [**`download_error`**       - File download failed](#download_error)
- [**`export_complete`**      - The entire export is complete](#export_complete)
- [**`client_error`**         - Proprietary event used by the bulk data client for debugging](#client_error)

<br/>
<br/>
<br/>

### kickoff

***

**Kick-off response (export started)**

eventId: `kickoff`

This even is dispatched when an export has been started (after any initial auth requests, after fetching the CapabilityStatement and after the kickoff response is received). The `timestamp` field represents request when the kickoff response is received.

**eventDetail fields:**

| field               | type                                | description                                                             |
|---------------------|-------------------------------------|-------------------------------------------------------------------------|
| exportUrl           | `string`                            | URL called for export operation (including group segment if applicable) |
| softwareName        | `string` or `null`                  | software.name from capability statement, if available                   |
| softwareVersion     | `string` or `null`                  | software.version from capability statement, if available                |
| softwareReleaseDate | `string` or `null`                  | software.releaseDate from capability statement, if available            |
| fhirVersion         | `string` or `null`                  | fhirVersion from capability statement, if available                     |
| requestParameters   | `object`                            | Object with all GET/POST KV params apart from patient                   |
| errorCode           | `number` or `null`                  | Response status code if is not 202, null otherwise                      |
| errorBody           | `string` or `object` or `null`      | Response body if status code is not 202, null otherwise                 |
| responseHeaders     | `object` with key and value strings | HTTP response headers                                                   |
| statusEndpoint      | `string` or `null`                  | The status endpoint URL (the `Content-Location` response header) if the export was started, null otherwise. Since bulk-data-client 1.4.0 |


### status_progress

***

**Status response with 202 response code, or with manifest body including a next link**

eventId: `status_progress`

timestamp represents when the response is received

**eventDetail fields:**

| field      | type                           | description                           |
|------------|--------------------------------|---------------------------------------|
| body       | `string` or `object` or `null` | response body if available            |
| xProgress  | `string` or `null`             | X-Progress header value if available  |
| retryAfter | `string` or `null`             | Retry-After header value if available |

**Note:** To reduce the log size, the body is only provided if it is `OperationOutcome`, `string`, or `null`. When the status response body contains an export manifest (manifest page), the `body` property of the `eventDetail` will be set to `null`. That is because manifests can be huge and some server implementations may decide to return the last manifest page while waiting for the next one.

### status_page_complete

***

**Status request that returns a manifest**

This event fires multiple times if partial manifests are supported, and once otherwise.

eventId: `status_page_complete`

timestamp represents when the response is received

**eventDetail fields:**

| field            | type     | description                                                |
|------------------|----------|------------------------------------------------------------|
| transactionTime  | `string` | transactionTime field from manifest                        |
| outputFileCount  | `number` | count of items in output array                             |
| deletedFileCount | `number` | count of items in deleted array, 0 if deleted is undefined |
| errorFileCount   | `number` | count of items in error array                              |


### status_complete

***

**Status request that returns a 200 response**

eventId: `status_complete`

timestamp represents when the response is received

**eventDetail fields:**

| field                 | type     | description                             |
|-----------------------|----------|-----------------------------------------|
| transactionTime       | `string` | transactionTime field from the manifest |

### manifest_complete

***

**Shows when all manifest pages have been downloaded**

eventId: `manifest_complete`

timestamp represents when the response is received

**eventDetail fields:**

| field                 | type     | description                                                       |
|-----------------------|----------|-------------------------------------------------------------------|
| transactionTime       | `string` | transactionTime field from the last manifest                      |
| totalOutputFileCount  | `number` | total count of items in output arrays from all manifests          |
| totalDeletedFileCount | `number` | total count of items in deleted arrays from all manifests         |
| totalErrorFileCount   | `number` | total count of items in error arrays from all manifests           |
| totalManifests        | `number` | total number of manifests (1 or more in case of partial manifests)|

### status_error

***

**Status response with response code other than 202 and 200**

eventId: `status_error`

`timestamp` represents when the response is received. Typically the `code` and `body` fields will show what the error is. However, in some cases the server might reply with non-error code and with seemingly valid body but it might fail some client validation rules. In that case clients can use the `message` field to log what the error has been or the `responseHeaders` field to expose headers returned by the server for debugging information.

**eventDetail fields:**




| field           | type                                | description                                                 |
|-----------------|-------------------------------------|-------------------------------------------------------------|
| body            | `string` or `object` or `null`      | response body if available (OperationOutcome or plain text) |
| code            | `number` or `null`                  | `number` or `null` HTTP response code                       |
| message         | `string` or `null`                  | error message if available                                  |
| responseHeaders | `object` with key and value strings | HTTP response headers (object with key and value strings)   |
| attempt         | `number`                            | Optional. Present if the client retries failed status requests. See below |
| limit           | `number`                            | Optional. The maximum number of retries the client will make. See below   |
| delay           | `number` or `null`                  | Optional. Milliseconds the client will wait before retrying, or `null` if it will not retry. See below |

**Retries (since bulk-data-client 1.4.0):** A status request can fail for temporary reasons (expired access token, network error, `429`, `5xx`, etc.). Clients that retry such requests log a `status_error` event for every failed attempt:

- An event with a numeric `delay` means the client will retry. `attempt` is the number of this retry (starting from 1) and `limit` is the maximum number of retries.
- An event with `delay: null` is the last one for this export: the client stopped checking the status. `attempt` is the number of retries made before giving up (0 if the error is not one that the client retries).
- Events without these fields come from clients that don't retry, or from errors unrelated to retrying (e.g. an invalid manifest), and also end the export.

The retry count is reset after every successful status response, so `attempt` counts consecutive failures only.


### download_request

***

**File download start (including output, deleted, error or attachment files)**

eventId: `download_request`

**eventDetail fields:**

| field        | type               | description                                                                                                       |
|--------------|--------------------|-------------------------------------------------------------------------------------------------------------------|
| fileUrl      | `string`           | url being retrieved                                                                                               |
| itemType     | `string`           | `output` or `deleted` or `error` or `attachment`                                                                  |
| resourceType | `string` or `null` | The `type` value from output array (`Bundle` for deleted, `OperationOutcome` for error) or `null` for attachments |


### download_complete

***

**File download completed**

eventId: `download_complete`

**eventDetail fields:**

| field         | type               | description                                                        |
|---------------|--------------------|--------------------------------------------------------------------|
| fileUrl       | `string`           | url being retrieved                                                |
| resourceCount | `number` or `null` | count of (non-empty) lines in NDJSON file, or null for attachments |
| fileSize      | `number`           | size in bytes (after decompression)                                |

### download_error

***

**File download failed**

eventId: `download_error`

Typically the `code` and `body` fields will show what the error is. However, in some cases the server might reply with non-error code and with seemingly valid body but it might fail some client validation rules. In that case clients can use the `message` field to log what the error has been or the `responseHeaders` field to expose headers returned by the server for debugging information.

**eventDetail fields**:

| field           | type                                | description                                                 |
|-----------------|-------------------------------------|-------------------------------------------------------------|
| fileUrl         | `string`                            | url being retrieved                                         |
| code            | `number` or `null`                  | response HTTP status code if available                      |
| body            | `string` or `object` or `null`      | response body if available (OperationOutcome or plain text) |
| message         | `string` or `null`                  | optional error message                                      |
| responseHeaders | `object` with key and value strings | HTTP response headers                                       |


### export_complete

***

**The entire export is complete** dispatched after the last file download is completed.

NOTE: If the client is unable to provide some of these stats, it should report `null` instead of `0` or omitting them.

**eventDetail fields**:

| field       | type               | description                               |
|-------------|--------------------|-------------------------------------------|
| files       | `number` or `null` | Total number of NDJSON files downloaded   |
| resources   | `number` or `null` | Total number of FHIR resources downloaded |
| bytes       | `number` or `null` | Total bytes downloaded                    |
| attachments | `number` or `null` | Total number of attachments processed     |
| duration    | `number` or `null` | Total duration in milliseconds            |


### client_error

***

Proprietary event used by the bulk data client for debugging. Since bulk-data-client 1.4.0, it is also logged when the client is stopped by a signal (`SIGINT` from Ctrl+C, `SIGHUP` when the terminal or SSH session closes, or `SIGTERM`). In that case `error` is a plain message that names the signal and, if the export was started, how to resume it with `--status`. An export that ends with such an event may still be running on the server.

**eventDetail fields**:

| field | type     | description                                                  |
|-------|----------|--------------------------------------------------------------|
| error | `string` | The stack trace of the error as occurred on the client side, or a message if the client was stopped by a signal |


## Resumed exports

_Since bulk-data-client 1.4.0. Older versions log a resumed run under a new `exportId`, without a `kickoff` event._

An export that was interrupted (for example by a `client_error` caused by a signal) can be resumed by running the client again with `--status <statusEndpoint>`. The resumed run does not log another `kickoff`. Instead, the client finds the original `kickoff` event in the log (by its `statusEndpoint` field, or by the `Content-Location` response header for logs written before that field was added) and logs the resumed run under the same `exportId`. If the original kickoff is not found, the resumed run gets a new `exportId` and has no `kickoff` event.

As a result, one `exportId` can contain:

- events from multiple runs of the client, possibly days apart
- more than one `client_error` event
- `status_progress` and `status_error` events logged after a `client_error`

Log consumers should not assume that a `client_error` ends an export, and should compute the export's total duration from the `kickoff` and `export_complete` timestamps. The `duration` field of `export_complete` only covers the last run.

