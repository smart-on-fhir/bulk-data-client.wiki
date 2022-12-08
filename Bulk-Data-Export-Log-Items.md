#### Common fields in all items

| field       | type                                       |
|-------------|--------------------------------------------|
| exportId    | unique identifier for this bulk export run |
| timestamp   | event time in ISO-8601 with local timezone |
| eventId     | string, see events below                   |
| eventDetail | object, see events below                   |


#### Kick-off event (start of export)

eventId: `kickoff`

timestamp represents request start

eventDetail fields:

| field               | type                                                                    |
|---------------------|-------------------------------------------------------------------------|
| siteId              | site identifier if configured, null if not                              |
| exportUrl           | URL called for export operation (including group segment if applicable) |
| softwareName        | software.name from capability statement                                 |
| softwareVersion     | software.version from capability statement                              |
| softwareReleaseDate | software.releaseDate from capability statement                          |
| fhirVersion         | fhirVersion from capability statement                                   |
| requestParameters   | Object with all GET/POST KV params apart from patient                   |
| errorCode           | Response status code if is not 202, null otherwise                      |
| errorBody           | Response body if status code is not 202, null otherwise                 |


#### Status response with 202 response code
eventId: `status_progress`

timestamp represents when the response is received

eventDetail fields:

| field      | type                               |
|------------|------------------------------------|
| body       | response body or `null`            |
| xProgress  | X-Progress header value or `null`  |
| retryAfter | Retry-After header value or `null` |


#### Status response with response code other than 202 and 200
eventId: `status_error`

timestamp represents when the response is received

eventDetail fields:

| field      | type                                  |
|------------|---------------------------------------|
| body       | response body or `null`               |
| code       | `number` or `null` HTTP response code |


#### Status request that returns a 200 response

eventId: `status_complete`

timestamp represents when the response is received

eventDetail fields:

| field            | type                                |
|------------------|-------------------------------------|
| transactionTime  | transactionTime field from manifest |
| outputFileCount  | count of items in output array      |
| deletedFileCount | count of items in deleted array     |
| errorFileCount   | count of items in error array       |

#### File download start (output, deleted, or error file)
eventId: `download_request`

eventDetail fields:

| field        | type                                                                                               |
|--------------|----------------------------------------------------------------------------------------------------|
| fileUrl      | `string` - url being retrieved                                                                     |
| itemType     | `string` - `output` or `deleted` or `error` or `attachment`                                        |
| resourceType | `string` or `null` - The `type` value from output array (`Bundle` for deleted, `OperationOutcome` for error) or `null` for attachments|

### File download error
**eventId**: `download_error`

**eventDetail fields**:

| field   | type
|---------|---------------------------|
| fileUrl | `string` - url being retrieved
| code    | `number` - response http status code
| body    | `string` or `object` - response body if available (OperationOutcome or plain text)

#### File download complete
eventId: `download_complete`

eventDetail fields:

| field         | type                                          |
|---------------|-----------------------------------------------|
| fileUrl       | `string` - url being retrieved                |
| resourceCount | `number` or `null` - count of (non-empty) lines in NDJSON file, or null for attachments |
| fileSize      | `number` - size in bytes (after decompression)|