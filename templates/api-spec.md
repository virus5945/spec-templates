# API Spec Template (OpenAPI mindset)

<!--
Fill in one section per endpoint. Duplicate this file for each new endpoint.
Tip: agree on the error shape first — it is the hardest thing to change later.
-->

## Endpoint
- Method: GET/POST/PUT/DELETE
- Path: /v1/...

## Request
- Headers / Query / Body
- Fields: type / required / default
- Example: ...

## Response
- Success (2xx): fields + example
- Error (4xx/5xx): unified error shape
  - code: string
  - message: string
  - traceId: string
