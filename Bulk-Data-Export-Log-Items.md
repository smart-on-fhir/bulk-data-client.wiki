## Common fields in all events

| field       | type                                            |
|-------------|-------------------------------------------------|
| exportId    | unique identifier for this bulk export run      |
| timestamp   | event time in ISO-8601 with local timezone      |
| eventId     | string, see events below                        |
| eventDetail | object, see events below                        |
| ...other    | Clients can add other properties to every event |


## Logged Events

- [**`kickoff`**           - Kick-off response (export started)](#kickoff)
- [**`status_progress`**   - Status response with response code of 202](#status_progress)
- [**`status_complete`**   - Status response with response code of 200](#status_complete)
- [**`status_error`**      - Status response with response code other than 202 and 200](#status_error)
- [**`download_request`**  - File download started](#download_request)
- [**`download_complete`** - File download completed](#download_complete)
- [**`download_error`**  - File download failed](#download_error)
- [**`export_complete`**   - The entire export is complete](#export_complete)

<br/>
<br/>
<br/>

### kickoff

***

**Kick-off response (export started)**

eventId: `kickoff`

This even is dispatched when an export has been started (after any initial auth requests, after fetching the CapabilityStatement and after the kickoff response is received). The `timestamp` field represents request when the kickoff response is received.

**eventDetail fields:**

| field               | type                                                                    |
|---------------------|-------------------------------------------------------------------------|
| exportUrl           | URL called for export operation (including group segment if applicable) |
| softwareName        | software.name from capability statement                                 |
| softwareVersion     | software.version from capability statement                              |
| softwareReleaseDate | software.releaseDate from capability statement                          |
| fhirVersion         | fhirVersion from capability statement                                   |
| requestParameters   | Object with all GET/POST KV params apart from patient                   |
| errorCode           | Response status code if is not 202, null otherwise                      |
| errorBody           | Response body if status code is not 202, null otherwise                 |
| responseHeaders     | HTTP response headers (object with key and value strings)               |


### status_progress

***

**Status response with 202 response code**

eventId: `status_progress`

timestamp represents when the response is received

**eventDetail fields:**

| field      | type                               |
|------------|------------------------------------|
| body       | response body or `null`            |
| xProgress  | X-Progress header value or `null`  |
| retryAfter | Retry-After header value or `null` |


### status_complete

***

**Status request that returns a 200 response**

eventId: `status_complete`

timestamp represents when the response is received

**eventDetail fields:**

| field            | type                                |
|------------------|-------------------------------------|
| transactionTime  | transactionTime field from manifest |
| outputFileCount  | count of items in output array      |
| deletedFileCount | count of items in deleted array     |
| errorFileCount   | count of items in error array       |

### status_error

***

**Status response with response code other than 202 and 200**

eventId: `status_error`

`timestamp` represents when the response is received. Typically the `code` and `body` fields will show what the error is. However, in some cases the server might reply with non-error code and with seemingly valid body but it might fail some client validation rules. In that case clients can use the `message` field to log what the error has been or the `responseHeaders` field to expose headers returned by the server for debugging information.

**eventDetail fields:**

| field           | type                                                       |
|-----------------|------------------------------------------------------------|
| body            | response body or `null`                                    |
| code            | `number` or `null` HTTP response code                      |
| message         | error message if available                                 |
| responseHeaders | HTTP response headers (object with key and value strings)  |


### download_request

***

**File download start (including output, deleted, error or attachment files)**

eventId: `download_request`

**eventDetail fields:**

| field        | type                                                                                                                                   |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------|
| fileUrl      | `string` - url being retrieved                                                                                                         |
| itemType     | `string` - `output` or `deleted` or `error` or `attachment`                                                                            |
| resourceType | `string` or `null` - The `type` value from output array (`Bundle` for deleted, `OperationOutcome` for error) or `null` for attachments |


### download_complete

***

**File download completed**

eventId: `download_complete`

**eventDetail fields:**

| field         | type                                                                                    |
|---------------|-----------------------------------------------------------------------------------------|
| fileUrl       | `string` - url being retrieved                                                          |
| resourceCount | `number` or `null` - count of (non-empty) lines in NDJSON file, or null for attachments |
| fileSize      | `number` - size in bytes (after decompression)                                          |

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

| field       | type               | description        |
|-------------|--------------------|--------------------|
| files       | `number` or `null` | Total number of NDJSON files downloaded 
| resources   | `number` or `null` | Total number of FHIR resources downloaded 
| bytes       | `number` or `null` | Total bytes downloaded
| attachments | `number` or `null` | Total number of attachments processed
| duration    | `number` or `null` | Total duration in milliseconds



