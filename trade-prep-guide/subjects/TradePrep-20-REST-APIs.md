# TradePrep  /  REST APIs and Integrations

Subject 20  •  12 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [20.01–07  Client, server and resource contracts](#ch-20-01)

- [20.08–12  HTTP methods and business intent](#ch-20-08)

- [20.13–19  Parameters, representations and error classification](#ch-20-13)

- [20.20–24  Authentication, authorization and credentials](#ch-20-20)

- [20.25–29  OAuth, OpenID Connect, JWT and HTTPS](#ch-20-25)

- [20.30–33  Stable pagination and shared rate limits](#ch-20-30)

- [20.34–38  Deadlines, jitter and idempotent writes](#ch-20-34)

- [20.39–42  Push delivery, polling and stream recovery](#ch-20-39)

- [20.43–47  Versioning, OpenAPI and reproducible client tests](#ch-20-43)

- [20.48–50  Python integration, failures and monitoring](#ch-20-48)

- [20.51–54  REST, FIX, WebSocket, SOAP and gRPC](#ch-20-51)

- [20.55–58  Order API design and a lost-response incident](#ch-20-55)

---

<a id="ch-20-01"></a>

## 20.01–07  Client, server and resource contracts

An order ticket travels from an application through an API gateway to an order service. A well-defined interface describes what the caller can rely on even as implementation changes.

### Which properties make an interface RESTful?

**Syllabus**  20.01  Client-server architecture · 20.02  API fundamentals · 20.03  REST principles

An application programming interface defines operations, representations, preconditions, errors and outcomes. In a client-server model the caller sends a request and the service owns the authoritative state. An intermediary may route, authorize or cache under the contract. Representational State Transfer (REST) describes constraints including separation of client and server, stateless requests, cacheability, a uniform interface and layered components. Code on demand is optional.

Stateless means a request supplies the context needed to interpret it. Servers still persist orders, permissions and deduplication records. A uniform interface identifies resources, exchanges representations, makes messages self-describing and can use links to indicate available actions. Many practical JSON-over-HTTP services apply only part of this style.

**Interview follow-up**  Can a REST-style service store an open order?

Yes. Resource state persists. Each later request still identifies its target and supplies the credentials and preconditions needed to act.

### How would you name order resources?

**Syllabus**  20.04  Resources and endpoints · 20.05  URI and URL

A URI identifies a resource. A URL is a locator that also describes how to reach it. In https://example.invalid/v1/orders/101?include=fills the scheme is HTTPS, host example.invalid, path /v1/orders/101 and query include=fills. Fragments after a hash are handled by the client and are not sent in the ordinary HTTP request target. An endpoint contract combines a method, target and agreed semantics.

Expose a collection of orders, a resource for each order and a nested collection of executions. A separate cancellation request can have its own identity and outcome, preserving the original order and distinguishing a request from a terminal cancellation.

**Interview follow-up**  Should a caller’s account in the path be trusted?

No. Resolve the authenticated principal, verify tenant and object-level access and apply the correct account filter to every operation.

### What crosses the wire in an order lookup?

**Syllabus**  20.06  HTTP request structure · 20.07  HTTP response structure

~~~http
GET /v1/orders/101 HTTP/1.1
Host: example.invalid
Accept: application/json
X-Request-ID: demo-7

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
ETag: "rev-4"

{"id":"101","state":"PARTIAL","filled":400,"leaves":600}
~~~

This is a readable HTTP/1.1 illustration with credentials and response framing omitted. A request carries method, target, headers and optional content. A response carries a status, headers and possibly a representation. HTTP/2 and HTTP/3 encode the exchange differently while retaining HTTP semantics. A correlation ID locates this interaction. The order ID identifies the business object across interactions.

**Interview follow-up**  Why choose no-store for a sensitive order response?

It instructs compliant caches not to store the response. Authorization, encrypted transport and safe application logging remain necessary.

### Quick revision

Separate request identity, business identity, representation revision and authorization scope.

### Solved practice

**A second server receives a status lookup after load balancing. Which state must it find?**

Hint — The request is self-contained, but business data is shared.

**Solution**  It needs authenticated context, authorization and an appropriate authoritative resource view. It should not depend on a prior request landing on the same worker.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

---

<a id="ch-20-08"></a>

## 20.08–12  HTTP methods and business intent

A support engineer receives a timeout on an amendment. The method helps assess retry semantics but cannot answer whether a venue accepted the amendment.

### Why use GET for retrieval and POST for submission?

**Syllabus**  20.08  GET · 20.09  POST

GET requests a representation and is defined as safe and idempotent. Incidental logging can still happen. Avoid actions such as releasing an order through a GET link because automated retrieval may occur. POST asks the target to process a representation according to its own semantics. Creating a new order, recording a cancel request and initiating an export are possible contracts.

A POST can return 201 with a Location identifying the created request, or 202 for accepted asynchronous processing. Neither alone proves an exchange fill. Repeating a POST without an idempotency contract can create a second order.

**Interview follow-up**  Can an HTTP 200 contain a business rejection?

Yes if the endpoint returns the status of a completed operation or an order resource whose state is REJECTED. Inspect the documented business state and reason.

### How do PUT, PATCH and DELETE differ on a live order?

**Syllabus**  20.10  PUT · 20.11  PATCH · 20.12  DELETE

PUT requests creation or replacement of the target state using the supplied representation. Repeated identical requests have an idempotent intended effect. PATCH applies a change document. Setting a value can be idempotent under a particular patch contract, while incrementing by 100 twice changes it twice. Use a strong validator with If-Match for supported optimistic concurrency and handle failed preconditions by rereading.

DELETE requests removal of the target association and is idempotent in intended effect even if a second response changes from success to 404. A trading cancellation is often better represented as a new cancel request linked to a durable order. Preserve the order journal, process late fills and wait for a terminal business response.

~~~http
PATCH /v1/drafts/101 HTTP/1.1
Host: example.invalid
If-Match: "rev-4"
Content-Type: application/merge-patch+json
Content-Length: 11

{"qty":800}
~~~

**Interview follow-up**  Why avoid automatically replacing If-Match with the latest ETag after a failure?

The user’s change was based on an older state. Reevaluate concurrent changes and authorization before constructing a new request.

### Quick revision

Safe concerns requested side effects. Idempotent concerns repeated intended effect. Neither guarantees the same response body or final venue state.

### Solved practice

**An order was 1,000 with 400 filled when a user asked to reduce total to 600. A new fill of 300 precedes the change. What now?**

Hint — Recompute cumulative size before amendment.

**Solution**  Cumulative is already 700. Reject or escalate the stale request according to contract. Do not send negative leaves or silently reinterpret 600 as remaining quantity.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / PATCH method](https://www.rfc-editor.org/rfc/rfc5789.html)

---

<a id="ch-20-13"></a>

## 20.13–19  Parameters, representations and error classification

A client reports “the API failed.” First identify whether the error concerns transport, syntax, authorization, state, throttling or downstream processing.

### Where does each input belong?

**Syllabus**  20.13  HTTP headers · 20.14  Query parameters · 20.15  Path parameters · 20.16  Request bodies

A path parameter selects a resource. Query parameters shape a collection or representation, such as a symbol filter, cursor or limit. Encode values with a URL builder so special characters stay data. Headers carry metadata such as accepted format, authorization, tracing and conditions. A body carries structured content. Avoid secrets in URLs because histories, proxy logs and analytics can retain them.

Validate path, query and body consistently. Refuse conflicting account keys, invalid sizes, unknown mandatory fields and unsupported media types. Distinguish an omitted update field from one deliberately set to null. GET request content has no generally defined semantics and is poorly portable.

**Interview follow-up**  Why use opaque string IDs?

Leading zeroes and large numeric identifiers can be lost by clients that coerce to limited-precision numbers. A documented string preserves identity.

### How do you keep JSON and XML interpretations consistent?

**Syllabus**  20.17  JSON · 20.18  XML

JSON provides objects, arrays, numbers, strings, booleans and null. Use a schema to constrain fields, enums, lengths and ranges. For price choose a documented decimal string or scaled integer with currency. Disallow ambiguous duplicate keys and invalid numeric values. XML supports namespaced elements, attributes and schema-based contracts. Handle namespaces explicitly, limit depth and size and disallow unwanted external resource resolution.

~~~json
{"clientOrderId":"C017","symbol":"ALD","side":"BUY","qty":1000,"limitCents":2500}
~~~

**Interview follow-up**  Why reject a Boolean where quantity is expected?

Some languages treat true as an integer-like value. Require an explicit integer domain and test fractional, huge, zero, negative and Boolean inputs.

### Which status codes change the next action?

**Syllabus**  20.19  HTTP status codes

| Status | Interpretation | Action |
|---|---|---|
| 200, 201, 202, 204 | Success, created, accepted or no content | Read operation state and Location when present. Avoid parsing 204 as JSON |
| 301, 302, 307, 308 | Redirection with differing method rules | Validate destination and method before following, especially for writes |
| 400, 415, 422 | Bad request, unsupported media or unprocessable content | Repair representation or field meanings |
| 401, 403, 404 | Authentication needed, access refused or resource unavailable | Verify credentials, scope and path without disclosing other tenants |
| 409, 412 | State conflict or failed precondition | Read current state and check revision or key conflict |
| 429 | Too many requests | Respect the retry instructions and shared quota |
| 500, 502, 503, 504 | Internal failure, bad upstream response, unavailable service or gateway timeout | Identify the failing hop and resolve uncertain effects before retrying |

Use a stable machine-readable error type and a safe correlation ID. RFC 9457 problem details can carry type, title, status, detail and instance. Client logic should use the documented type or code rather than matching changing human text.

**Interview follow-up**  Is every 5xx safe to retry?

No. A backend can commit before a proxy produces 504. A read may be retried within its budget. A mutation needs outcome reconciliation or an explicit repeat-safe contract.

### Quick revision

Parse status, headers, error schema and resource state as separate evidence. Protect confidential identifiers in every diagnostic.

### Solved practice

**A client receives 204 and fails JSON decoding. Did the business operation fail?**

Hint — Check the response contract.

**Solution**  204 has no response content. The parser failed after a successful HTTP response. Skip decoding, retain the response metadata and confirm any asynchronous state separately.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)

---

<a id="ch-20-20"></a>

## 20.20–24  Authentication, authorization and credentials

A user can read their own desk’s orders. That does not imply permission to cancel every order under the same client organization.

### Which checks protect an order operation?

**Syllabus**  20.20  Authentication · 20.21  Authorization

Authentication establishes a principal. Authorization decides whether that principal can perform this operation on this object now. Check tenant membership, account, desk, role, entitlement, instrument, order state and current restrictions. Derive identity from validated credentials. Scope lookups to the authorized tenant before returning data. A permitted read and a permitted cancel can differ.

Record the principal, policy version, decision, resource and request ID in protected audit logs. Avoid storing access tokens. Ensure the same controls apply to searches, exports, status endpoints and duplicate-response lookup.

**Interview follow-up**  How do you test this defensively?

Use synthetic users and owned local fixtures with an explicit permission matrix. Verify allowed actions, denied cross-account operations and absence of unintended data in responses and logs.

### How should a client handle API keys, Basic credentials and bearer tokens?

**Syllabus**  20.22  API keys · 20.23  Basic authentication · 20.24  Bearer tokens

An API key typically identifies an integration or project and may also grant access. Restrict its scope, issuer, lifetime and storage. HTTP Basic carries an encoded username and password with each request. Encoding provides no confidentiality. Use only inside approved protected transport when required by an integration. A bearer token permits use by its holder within the token’s scope and validity.

Use a managed secret store or workload identity, protect in transit, rotate and revoke on exposure, keep credentials out of URLs and sanitize traces. A 401 may justify a documented refresh. A 403 usually needs an entitlement decision. Avoid refresh loops and preserve the original business key across any allowed retry.

**Interview follow-up**  Why avoid sharing one privileged key among environments?

It widens exposure and prevents attribution or independent revocation. Separate test and production principals and grant only the actions each needs.

### Quick revision

Verify the principal, then authorize the exact resource and operation. Do not infer business authority from connectivity.

### Solved practice

**A token can read account 7 and the request body names account 8. What should the service do?**

Hint — Which authority controls the requested object?

**Solution**  Reject the unauthorized scope without returning account 8 details. Record the policy decision using the validated principal and a safe request reference.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)

---

<a id="ch-20-25"></a>

## 20.25–29  OAuth, OpenID Connect, JWT and HTTPS

An integration sends a valid identity token to an order API and receives 401. Check who issued the credential, its intended recipient and its purpose.

### How does delegated authorization differ from sign-in?

**Syllabus**  20.25  OAuth 2.0 · 20.26  OpenID Connect overview

OAuth 2.0 defines roles for client, resource owner, authorization server and resource server. In an interactive authorization-code flow with PKCE, the client sends the user to an authorization server, receives a code through a registered callback and exchanges it using the verifier. The API receives an access token scoped to protected resources. A confidential service can use an approved client-credentials flow for its own service authority where supported.

OpenID Connect adds an identity layer and an ID token for the relying client. The ID token conveys authentication claims for that client. An API ordinarily needs an access token intended for that resource server. A refresh token belongs with the authorized client and token endpoint. Keep it away from resource requests.

**Interview follow-up**  Why can client credentials be inappropriate for a user action?

They ordinarily represent the service itself. If the action requires delegated user authority, use the approved delegation flow and retain both identities in the audit chain.

### What must be verified before accepting a JWT?

**Syllabus**  20.27  JWT

A JSON Web Token is a claims format. In a common signed representation it has encoded header, payload and signature components. An access token may instead be opaque. Decoding a token cannot establish trust. Use a maintained validation library and trusted issuer configuration to verify the expected token type, allowed algorithms, signature, issuer, audience, expiry and other required claims. Apply bounded clock skew and issuer-approved key rotation. Check permissions after validation.

Signed claims can still be readable. Avoid secrets in payloads, logs or support tickets. On an unknown signing key, use the issuer’s trusted refresh mechanism with bounds and fail closed when identity remains unresolved.

**Interview follow-up**  Why can a correctly signed token still be wrong?

It may target another audience, be expired or represent a different token type or scope. Authenticity is only one acceptance condition.

### What happens before an API can interpret content?

**Syllabus**  20.28  HTTPS · 20.29  Content negotiation

HTTPS authenticates the expected service and protects traffic using TLS. Check hostname, trust, validity time, negotiated protocol and mutual certificate requirements. Reverse-proxy termination creates another backend protection decision. Keep peer verification enabled at each required boundary.

Content-Type describes what was sent and Accept describes acceptable response representations. A client asking for JSON can still receive a gateway-generated HTML error. Check status and media type before decoding, account for allowed problem-detail types and keep bounded redacted evidence. A server can return 406 when it cannot provide an acceptable representation.

**Interview follow-up**  What if all clients fail after identity-provider rotation?

Check deployment times, issuer metadata, key-refresh status, clocks and trust configuration. Restore trusted configuration through the approved path without bypassing validation.

### Quick revision

Use the right credential at the right audience. Validate trust, token purpose, scope and representation separately.

### Solved practice

**TLS succeeds and the token signature is valid, but its audience names the web frontend. Should the trading API accept it?**

Hint — Which recipient is trusted?

**Solution**  No. Obtain a valid access token for the API and check order permissions. Do not reuse an ID token as a generic API credential.

### Further reading

- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Foundation / OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)

---

<a id="ch-20-30"></a>

## 20.30–33  Stable pagination and shared rate limits

A morning reconciliation must enumerate 12,500 executions while other processes share the same provider quota.

### How do you prevent missing or duplicate pages?

**Syllabus**  20.30  Pagination · 20.31  Filtering and sorting

Offset pagination is simple for small stable collections. Live inserts and deletions can shift offsets. With keyset pagination sort by an immutable pair such as recorded time and event ID. Request entries strictly after the last tuple. A server-provided opaque cursor may also preserve a snapshot token. Treat it as opaque and keep tenant, filters and ordering unchanged.

Choose a source boundary, validate cursor progression and retain a durable page checkpoint after committing its rows. Deduplicate across adjacent pages and document handling of corrections received after the boundary. Limit response sizes. A client filter applied after pagination can hide the existence of later matches.

**Filtering and sorting**  Treat a pagination cursor as bound to the original tenant, filters, sort direction and stable tie-break. Changing status from open to all while reusing the old cursor can skip orders. Start a new traversal for a changed query and recheck authorization on every page. Record an as-of boundary for a consistent export.

**Interview follow-up**  What happens if the cursor expires halfway through?

Resume from a supported durable watermark or start a new consistent export and reconcile overlap by event identity. Avoid mixing two snapshots silently.

### How do you cooperate with a provider’s quota?

**Syllabus**  20.32  Rate limiting · 20.33  Throttling

A rate limit expresses allowed consumption over time. Throttling can delay, shape or reject excess work. A token bucket can permit bursts while refilling at a bounded average. A concurrency cap independently limits in-flight requests. Coordinate across workers and reserve capacity for higher-priority status and risk checks. Respect the provider’s actual accounting unit and any 429 Retry-After response.

At 250 rows per page the export needs 50 requests. If the quota allows 5 requests/s and two are reserved each second, the long-run budget leaves 3/s. Plan about 17 seconds of service capacity plus response delays, cursor dependencies and retries. Do not assume cursors can be parallelized.

**Interview follow-up**  What if adding workers increases total completion time?

They may exhaust a shared bucket, trigger retries and queue behind each other. Measure successful pages per second, 429 rate and time waiting for permits.

### Quick revision

Use a stable snapshot and cursor. Budget rate, concurrency and deadlines together across the whole client fleet.

### Solved practice

**A service allows 120 requests per minute. Four workers each send one per second. What is the excess?**

Hint — Convert both rates to the same units.

**Solution**  Demand is 240 per minute, twice the quota. Allocate fewer than two requests per second in aggregate if other work also needs capacity. Coordinate retries globally.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

---

<a id="ch-20-34"></a>

## 20.34–38  Deadlines, jitter and idempotent writes

A gateway accepts a request and loses the reply. A support process must preserve intent during uncertainty.

### What does a retry budget control?

**Syllabus**  20.34  Timeouts · 20.35  Retries · 20.36  Exponential backoff

Measure time waiting for a pool, establishing TCP and TLS, uploading, waiting for first response and reading the body. Bound each relevant phase and maintain a total deadline. Per-read inactivity limits alone can allow an indefinitely slow response. A timeout does not necessarily cancel remote work.

Classify failures by operation and stage. Retry suitable transient reads with a capped exponential delay, for example a random delay between zero and min(2 s, 0.1 s × 2 raised to the attempt index). Honor provider delays and stop when insufficient time remains. Permanent validation errors need changed input. Multiple nested retry layers can multiply attempts.

**Interview follow-up**  How many requests can three layers of three total attempts produce?

In the worst case 3 × 3 × 3 gives 27 underlying calls. Assign one owner for retries and propagate a deadline.

### How do you make order creation repeat-safe?

**Syllabus**  20.37  Idempotency · 20.38  Idempotency keys

Idempotency concerns the intended effect of repeated identical requests. A client creates and durably stores one key per business intent before sending. The server scopes uniqueness to the authenticated tenant and operation, validates the canonical payload and atomically creates a record plus delivery intent. A duplicate with the same content returns the existing identity or current progress. Changed content under that key is a conflict.

**Lost reply**  Persist key and intent → Send request → Commit order and outbox → Response lost → Look up original key → Reconcile accepted state

Define simultaneous duplicate behavior, outcome lookup, retention and expiry. Deduplication must outlive every legitimate retry or delayed replay. The outbox worker needs its own downstream identity. Local API idempotency alone cannot guarantee a single external submission after a worker crash.

**Interview follow-up**  Why not deduplicate on symbol, side, quantity and price?

Two legitimate decisions can have identical economics. A business key identifies intent. The payload comparison protects that key from accidental reuse.

### Quick revision

Bound waiting and retries. On a mutation timeout retain the original identity, resolve uncertainty and keep external effects separately controlled.

### Solved practice

**The client has 500 ms left, the provider requests a two-second wait, and the last POST result is unknown. What now?**

Hint — A deadline cannot be met by violating the retry policy.

**Solution**  Return a pending or unknown outcome with the original key, schedule authorized reconciliation outside the request deadline and prevent a fresh order until state is resolved.

**A retry carries the original request key but increases quantity from 20 to 25. What should the server return?**

Hint — Separate retransmission from changed economics.

**Solution**  Return the documented key-conflict result, preserve the original order and expose its status to the authorized caller. Any change must follow the explicit amendment workflow and current risk checks.

### Five-stage interview · An order POST times out after acceptance

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The client saw a timeout. What is the order state?

Unknown from the client’s perspective. The server may have committed and lost its response. Keep the original business reference, request identity and authorized account. Check the application’s status and retry contract before another submission.

#### 2. Which fields define an equivalent retry?

Scope the key to caller, account and operation. Canonicalize material fields including instrument, side, size, price scale, time in force and destination restrictions. A formatting change may be equivalent. A size change is a new intent and must conflict under the old key.

#### 3. How do two concurrent copies get one order ID?

Claim a unique scoped key in durable storage. Commit its payload fingerprint, order and result reference together, or expose an explicit in-progress state. Return the prior reference for identical retries and surface a documented conflict for different terms. Record downstream dispatch independently.

#### 4. A 202 response exists but the venue has no record yet. Can you retry with a new key?

Acceptance for processing leaves routing unresolved. Inspect durable work, dispatch sequence and broker evidence. Keep the original key, apply a bounded status-poll deadline and escalate uncertainty. A fresh key could create a second executable instruction.

#### 5. How long should deduplication evidence live?

Cover client retry windows, outages, delayed delivery and operational replay. Bound storage through archived lookup or tombstones. After expiry require authoritative intent resolution before automation retries. A recovery drill should include acknowledged, ambiguous and expired keys.

### Further reading

- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)

---

<a id="ch-20-39"></a>

## 20.39–42  Push delivery, polling and stream recovery

A dashboard needs prices in near real time and a downstream service needs durable fill notifications. They have different refresh and delivery guarantees.

### How do you receive a webhook reliably?

**Syllabus**  20.39  Webhooks

A provider invokes the consumer’s endpoint when an event occurs. Follow the provider’s authenticated delivery contract. Validate the raw body and required metadata with its approved library, enforce freshness and identify the intended tenant before processing. Store a unique event ID and payload durably, then acknowledge within the required deadline and process asynchronously. Redeliveries and out-of-order callbacks need idempotent handlers and version checks.

An acknowledgement before durable intake can lose events. Acknowledging only after slow downstream work risks unnecessary redelivery. Track lag, duplicate rates, quarantine and failures. Reconcile periodically against an authoritative status interface.

**Interview follow-up**  What if the consumer finishes a payment or booking and crashes before returning success?

The provider may retry. Match the delivery and economic identity, return the stored outcome and avoid reapplying the effect.

### Which stream fits the interaction?

**Syllabus**  20.40  WebSocket · 20.41  Server-sent events overview

WebSocket creates a persistent full-duplex framed channel suited to subscriptions, control messages and continuous updates. Application contracts still define message type, heartbeats, sequence, replay and slow-consumer policy. Server-sent events (SSE) deliver a one-way UTF-8 event stream over HTTP with event IDs and browser reconnection support. Last-Event-ID helps only if the server retains and honors replay positions.

A reconnect establishes a new delivery path. Buffer updates around a snapshot boundary, drop covered messages and verify continuity before declaring the view current. Bound per-client queues. Coalesce replaceable quotes only when the contract allows. Do not collapse independent executions into one latest display update.

**Interview follow-up**  Can a WebSocket keepalive prove the subscription is current?

No. Check acknowledged subscriptions, source timestamps, event sequences and freshness for the requested instruments.

### How much does polling cost?

**Syllabus**  20.42  Polling versus streaming

With N consumers polling every T seconds the average request rate is N/T. A uniformly timed change waits about T/2 before the next poll plus network and processing delay. Conditional requests may reduce bytes, while request count remains. Streaming reduces repeated reads but creates long-lived state, fan-out, backpressure and reconnect storms. A common design uses REST snapshots, a stream of changes and periodic independent verification.

**Interview follow-up**  When is polling preferable?

For infrequent, tolerant status checks where a bounded snapshot is simpler to operate and well within quota. Add jitter so clients do not all poll simultaneously.

### Quick revision

Choose direction, latency target, event retention and loss policy before selecting a transport.

### Solved practice

**Two thousand clients poll every five seconds. What average traffic and detection delay result?**

Hint — Assume uniformly distributed updates and phases.

**Solution**  About 400 requests/s and 2.5 seconds average wait before network time. Synchronized clients can create bursts of 2,000 requests. Spread polls or use push where the latency budget requires it.

### Further reading

- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [WHATWG / Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-20-43"></a>

## 20.43–47  Versioning, OpenAPI and reproducible client tests

A new API release adds an order state. The JSON remains valid, but an existing client marks every unfamiliar state complete. Compatibility includes meaning.

### What belongs in the contract?

**Syllabus**  20.43  API versioning · 20.44  API documentation · 20.45  OpenAPI and Swagger

Choose a documented version policy, for example /v1 in the path, and state compatibility, deprecation and migration dates. Removing a field, making an optional field mandatory, changing units or altering retry semantics is breaking. Adding an enum value can break exhaustive consumers. Teach clients to represent unknown state safely and query authoritative status before acting.

OpenAPI describes paths, operations, parameters, request and response schemas, security requirements and examples. Swagger tools can render, edit or exercise the description. The contract also needs prose for state transitions, retry windows, pagination and failure timing. Validate examples and use consumer contract tests as well as syntax checks.

~~~yaml
openapi: 3.1.1
info: {title: Practice orders, version: "1.0"}
paths:
  /orders/{id}:
    get:
      parameters:
        - {in: path, name: id, required: true, schema: {type: string}}
      responses:
        "200":
          description: Current order representation
          content:
            application/json:
              schema:
                type: object
                required: [id, state]
                properties:
                  id: {type: string}
                  state: {type: string}
        "404": {description: No visible order}
~~~

This is a minimal training description. A deployed service also needs its explicit authentication scheme, scopes, error schema, headers and authorization rules.

**Interview follow-up**  How do you roll out a renamed field?

Introduce the replacement while supporting the old contract, test consistency and adoption, provide migration guidance and retire the old behavior only under the announced version policy.

### How do you create a support reproduction?

**Syllabus**  20.46  Postman · 20.47  curl

In Postman, use a dedicated synthetic environment and named request collection. Define base URL, method, parameters, expected status, media type and required fields. Keep private values out of shared exports. Test success, absent objects, stale revisions, repeated keys and invalid sizes against an authorized mock. Save a sanitized example and convert it to a minimal curl command.

~~~bash
# Optional local lab only. Requires your own mock listener.
curl --silent --show-error --include --connect-timeout 1 --max-time 3 \
  -H 'Accept: application/json' http://127.0.0.1:8080/orders/101
~~~

Check HTTP status explicitly. A successful transfer can carry a 404. Record the request ID, latency and sanitized body. A local connection refusal simply means the demonstration listener is absent or refused the connection. The Python simulator below runs independently.

**Interview follow-up**  Why might Postman work while the application fails?

Compare selected environment, encoded URL, proxy, trust store, timeout, headers, token audience, redirect handling and serialized types one difference at a time.

### Quick revision

Version the business contract and test the generated request as well as the schema. Reproductions need synthetic data and explicit expectations.

### Solved practice

**An older client receives state PENDING_REVIEW and knows only OPEN, FILLED and REJECTED. What is a safe default?**

Hint — Unknown does not imply terminal.

**Solution**  Preserve the exact new value, flag unsupported state, prevent automatic resubmission and retrieve authoritative status. Add a contract test before deployment.

### Further reading

- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
- [Postman / Sending API requests](https://learning.postman.com/docs/sending-requests/requests/)
- [curl / Command options](https://curl.se/docs/manpage.html)

---

<a id="ch-20-48"></a>

## 20.48–50  Python integration, failures and monitoring

A service that returns 200 with the wrong order ID is unsafe even when its latency chart looks excellent. Verify the response against the request.

### What should a Python client validate?

**Syllabus**  20.48  Python API integration

Keep base address and transport configuration under application control. Encode path IDs, pass an explicit timeout and accept only the expected media and schema. Inject the transport so tests can simulate HTTP errors and late responses without live requests. This sample expects a requests-compatible Session with trusted configuration. It is a read-only adapter for a fictional local mock.

~~~python
from urllib.parse import quote
def fetch_order(session,order_id):
    if not isinstance(order_id,str) or not order_id.isascii() or not order_id.isdigit():
        raise ValueError("expected digits")
    url = "http://127.0.0.1:8080/orders/" + quote(order_id,safe="")
    with session.get(url,headers={"Accept":"application/json"},
                     timeout=(1,3),allow_redirects=False) as r:
        if r.status_code != 200:
            raise RuntimeError(f"status {r.status_code}")
        if r.headers.get("Content-Type","").split(";")[0].strip().lower() != "application/json":
            raise ValueError("unexpected media type")
        obj = r.json()
        if not isinstance(obj,dict) or obj.get("id")!=order_id:
            raise ValueError("wrong order")
        if obj.get("state") not in ("OPEN","PARTIAL","FILLED","REJECTED","CANCELED"):
            raise ValueError("unknown state")
        return obj
~~~

The tuple specifies connect and read timeouts in this interface. It is not a whole-request deadline. A real implementation needs protected HTTPS, an authorization provider, bounded response size, an explicit total time budget and richer error mapping.

**Interview follow-up**  Why inject a session rather than create a new client per call?

It enables deterministic tests, centralized trust settings and connection reuse. Scope clients to compatible credentials and lifecycle.

### Which errors and metrics should be kept separate?

**Syllabus**  20.49  API error handling · 20.50  API monitoring

Classify DNS, connection, TLS, write, read timeout, HTTP status, decoding, schema and business rejection failures. Map each to a retry policy and safe client message. Log method, route template, elapsed time, upstream request reference, attempt and status without credentials or sensitive bodies. Use low-cardinality metric labels. Put request IDs in protected logs or traces.

Monitor rate, error ratio, tail latency, saturation, throttling, retry amplification, outstanding unknown outcomes and time to terminal acknowledgement. Track HTTP success separately from business success. A fast 202 with an hour-old queue can meet the front-end metric while missing the desk deadline.

**Interview follow-up**  How would you calculate a meaningful success rate?

Define the denominator, for example unique valid requests due for resolution. Count each once and report known rejections, unknowns and late outcomes separately from transport attempts.

### Quick revision

Validate identity and semantics. Measure both network exchanges and eventual business outcomes.

### Solved practice

**100 unique requests produce 120 HTTP attempts, 95 confirmed outcomes and five still unknown. What should appear on the dashboard?**

Hint — Choose denominators before calculating.

**Solution**  Resolution is 95%, unknowns 5% and attempts per request 1.2. HTTP success and proportion filled require additional data. Never report 120 distinct orders.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-20-51"></a>

## 20.51–54  REST, FIX, WebSocket, SOAP and gRPC

A trading platform can use several interfaces because business vocabulary, delivery behavior and service invocation are separate design choices.

### Which responsibilities do FIX and WebSocket take away from a REST client?

**Syllabus**  20.51  REST versus FIX · 20.52  REST versus WebSocket

A classic FIX session defines directional sequencing, heartbeats and recovery conventions together with standard business messages and agreed profiles. A REST-style order API often relies on explicit client keys, resource versions and status queries. Neither supplies automatic exactly-once business processing. FIX integrations also need economic deduplication, corrections and independent reconciliation.

WebSocket provides a persistent two-way message channel. A subscription service built on it must define replay, auth renewal, sequence gaps and slow-client policy. REST works well for bounded requests, configuration, history and snapshots. A WebSocket can deliver incremental changes between snapshots. Session continuity is a separate application contract.

**Interview follow-up**  Would replacing FIX with WebSocket alone retain order recovery?

No. The new service must define durable identities, states, replay, reject behavior, gap handling and reconciliation equivalent to its requirements.

### When would SOAP or gRPC be appropriate?

**Syllabus**  20.53  REST versus SOAP · 20.54  gRPC overview

SOAP defines an XML message envelope with headers, body and fault model. Enterprise integrations often use WSDL for service definitions and specific policy extensions. It can fit existing contract-heavy back-office workflows. REST emphasizes resources and HTTP semantics and is not limited to JSON.

gRPC commonly defines typed services and messages with Protocol Buffers and generated stubs. Unary, server-streaming, client-streaming and bidirectional calls support different interactions. Standard deployments typically use HTTP/2, deadlines and status codes. Coordinate schema evolution, cancellation, proxy support and retries. A deadline can expire after the server applied the effect.

| Need | Candidate | Extra responsibility |
|---|---|---|
| Broker execution and replay | FIX profile | Counterparty certification and trade reconciliation |
| Historical orders | REST | Stable pagination and authorization |
| Live dashboard | WebSocket or SSE | Gap recovery and bounded client queues |
| Established XML service | SOAP | Schema, policy and fault mapping |
| Typed internal risk checks | gRPC | Deadline propagation and compatibility |

**Interview follow-up**  How would you compare performance fairly?

Use equivalent payloads, concurrency, transport security, serialization, connection reuse, business checks and failure paths. Compare tail latency and correct completions under burst load.

### Quick revision

Identify what the protocol standardizes and what the application must still guarantee.

### Solved practice

**An institution offers FIX order entry and REST history. FIX disconnects after a send and history is delayed. Which source wins?**

Hint — Establish authority and freshness for each channel.

**Solution**  Use the broker’s documented recovery and order-status procedure, restore the FIX stream and compare independent records at a common cutoff. An empty delayed history page proves no absence.

### Further reading

- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [gRPC / Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [W3C / SOAP messaging framework](https://www.w3.org/TR/soap12-part1/)

---

<a id="ch-20-55"></a>

## 20.55–58  Order API design and a lost-response incident

A client sends 1,000 ALD shares at $25. The server commits the order, then the connection fails. Design a recovery path that cannot turn uncertainty into an accidental second order.

### What should a trading order API persist before returning success?

**Syllabus**  20.55  Trading order API design

Authenticate the caller, authorize account and instrument, validate quantity, side, currency, tick, trading phase and constraints, then reserve risk under a consistent authority. Generate a server order ID and bind the authenticated tenant, operation, client intent key and canonical economics. Commit the initial state, audit record and dispatch intent together. Return the order location and a precise state such as recorded. Publish later state through events and an authoritative lookup.

**Order states**  Recorded → Risk accepted → Dispatched → Acknowledged → Partial fills → Filled or canceled → Reconciled

Rejection can occur at several stages. A cancel request does not stop a race with fills. Preserve cumulative, remaining and canceled quantities, last event version and reason codes. Use integer or exact decimal units and times with an agreed source.

**Interview follow-up**  Why might a synchronous order response still leave execution pending?

The service can commit intent before the broker receives the order. Distinguish local receipt, venue acceptance and terminal execution in the response.

### How do concurrent submissions avoid duplicate creation?

**Syllabus**  20.56  Duplicate order prevention

Protect one durable uniqueness constraint over the authorized business scope and request key. Only the winner creates the dispatch intent. A matching replay returns the existing ID with a consistent state. A different payload under the same key returns a conflict. An exception after commit must not erase deduplication evidence. Set expiration according to the full recovery horizon. A request correlation ID can change on retry while the economic key stays the same.

The standalone order_api.py below uses a single SQLite writer, one operation per tenant and fixed synthetic inputs. It simulates the API contract entirely in memory. It does not send a trade. Production needs authenticated access, independent risk checks, downstream acknowledgement and concurrency testing against the actual data store.

**Practice file**  order_api.py

~~~python
"""Offline API contract simulation. No sockets, authentication or external trading."""
import json
import sqlite3
from contextlib import closing

def submit(db, tenant, key, order, *, lose_reply=False):
    # One connection, one writer, no nested transactions. Tenant supplied by trusted fixture.
    if not key or not tenant or not isinstance(order,dict):
        return 400, {"error":"bad envelope"}
    if (set(order)!={"symbol","side","qty","limitCents"} or
        order["symbol"]!="ALD" or order["side"] not in ("buy","sell") or
        any(type(order[k]) is not int or not 0<order[k]<10**8 for k in ("qty","limitCents"))):
        return 422, {"error":"invalid order"}
    body = json.dumps(order,sort_keys=True,separators=(",",":"))
    with db:
        db.execute("BEGIN IMMEDIATE")
        previous = db.execute("SELECT id,payload FROM intent WHERE tenant=? AND request_key=?",
                              (tenant,key)).fetchone()
        if previous:
            if previous[1]!=body:
                return 409, {"error":"key already used for a different order"}
            return 200, {"id":previous[0],"state":"recorded"}
        cur=db.execute("INSERT INTO intent(tenant,request_key,payload) VALUES(?,?,?)",
                       (tenant,key,body))
        oid=cur.lastrowid
        db.execute("INSERT INTO outbox(order_id) VALUES (?)",(oid,))
    if lose_reply:
        raise TimeoutError("reply lost after commit")
    return 201, {"id":oid,"state":"recorded"}

def lookup(db,tenant,key):
    return db.execute("SELECT id FROM intent WHERE tenant=? AND request_key=?",
                      (tenant,key)).fetchone()

def run(db):
    db.executescript("""
    CREATE TABLE intent(id INTEGER PRIMARY KEY, tenant TEXT NOT NULL,
      request_key TEXT NOT NULL,payload TEXT NOT NULL,UNIQUE(tenant,request_key));
    CREATE TABLE outbox(order_id INTEGER PRIMARY KEY REFERENCES intent(id));
    """)
    order=dict(symbol="ALD",side="buy",qty=1000,limitCents=2500)
    try:
        submit(db,"A","K1",order,lose_reply=True)
    except TimeoutError:
        found=lookup(db,"A","K1")
        print("Unknown reply, lookup found",found)
        assert found==(1,)
    replay=submit(db,"A","K1",dict(reversed(list(order.items()))))
    conflict=submit(db,"A","K1",{**order,"qty":999})
    invalid=submit(db,"A","K2",{**order,"qty":True})
    assert [r[0] for r in (replay,conflict,invalid)]==[200,409,422]
    assert lookup(db,"B","K1") is None
    for table in ("intent","outbox"):
        assert db.execute("SELECT COUNT(*) FROM "+table).fetchone()==(1,)
    print(replay,conflict,invalid)
    print("One intent, one outbox item, no exchange submission.")

if __name__=="__main__":
    with closing(sqlite3.connect(":memory:")) as c:
        c.execute("PRAGMA foreign_keys=ON")
        run(c)
~~~

**Interview follow-up**  How does the script handle a second tenant presenting the same key?

Lookups are scoped by tenant. A lookup for B cannot reveal A’s order. Real services must derive the tenant from verified identity and enforce authorization before returning any prior outcome.

### How do you resolve an unknown order after a timeout?

**Syllabus**  20.57  Unknown order status after timeout

At t=0 the client durably records K1. At 15 ms the service commits order 1 and one outbox item. At 20 ms the reply is lost. At 500 ms the client deadline expires. Mark K1 unknown, preserve risk, query the authoritative K1 lookup and compare any subsequent broker acknowledgement. If it exists, attach to that order. If absent on an eventually consistent reader, seek an authoritative answer. Follow the documented same-key retry path only when still protected.

The script returns existing ID 1 for an equivalent reordered payload, conflict 409 for 999 shares under K1, and 422 for a Boolean quantity. Both tables retain one row. These status choices are this exercise’s contract. No exchange outcome is implied.

**Interview follow-up**  What if the outbox worker already sent before crashing?

Recover its stable broker request ID, inspect session and broker records and deduplicate downstream. A single local row cannot prove a single network delivery.

### How would you give a senior incident update?

**Syllabus**  20.58  API integration troubleshooting

“Order K1 has a confirmed local record. Its response was lost and venue acceptance remains unverified. We have paused repeat submission and retained exposure. We are checking the outbound record, broker acknowledgement and independent execution feed. The next update will include confirmed filled and working quantities or an explicit unresolved status.”

Correlate request, trace, order, outbox and external identifiers. Compare queue age, proxy deadline, service commit time and downstream response. Resolve discrepancies, reconcile positions, validate new traffic through an approved check and monitor repeats. Test crash points before commit, after commit, after send and after venue response. Document the owner and residual risk.

**Interview follow-up**  What would demonstrate successful remediation?

Replay identical, concurrent and changed requests in an isolated environment. Verify one authorized intent per key, consistent status after restart, no duplicated downstream economic effect and visible recovery deadlines.

### Quick revision

An unknown order is a risk state. Preserve the original intent and prove the outcome at every boundary before allowing a new decision.

### Solved practice

**Run python3 order_api.py. Why does reordering the JSON fields return the same ID while changing quantity yields 409?**

Hint — Check the canonical representation and unique scope.

**Solution**  The simulation validates fields and sorts object keys before comparison. Field order has no meaning. Changing 1,000 to 999 changes economics under an existing key. The server retains the original record and one outbox item.

**A broker confirms a 400-share fill while the original POST is still unknown. The desk wants to send another 1,000. What do you say?**

Hint — Bound both known and potentially live exposure.

**Solution**  The 400 is a confirmed execution. Up to 600 of the original request may still be working under these assumptions. Reconcile status and obtain an authorized decision on the residual before releasing anything else.

### Further reading

- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

### Mock interview • The missing acknowledgement

The broker confirms 600 filled on O17 and 400 still working. The original K17 lookup maps to that order. The client proposes a new 1,000-share request with a fresh key. The reporting view now agrees with the two unique fills.

#### Scenario • Give a final desk update. How much could be bought if the proposed repeat also fills?

I would report 600 confirmed at $14,980 gross and 400 still working under O17. No repeat is authorized by the timeout. If both the original residual and a fresh 1,000 execute, total purchases reach 2,000, exceeding the intended 1,000 by 1,000. I would keep the original identity, communicate the remaining exposure and request an explicit desk decision on it. The response worker missed the proxy deadline. Confirm latency recovery, position agreement, reliable report delivery and a tested same-key retry policy before closing.

**Follow-up**  What would you put in the post-incident action list?

Bound response queue age, separate critical acknowledgements from bulk work, expose authoritative lookup by client key and test lost responses after commit. Track owners and acceptance evidence for projection checkpointing, config history, stale reports and duplicate suppression.
