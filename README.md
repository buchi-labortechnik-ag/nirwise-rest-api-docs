# NIRWise REST API — General Information

**Browse the full documentation: https://buchi-labortechnik-ag.github.io/nirwise-rest-api-docs/** (API reference, authentication, data sync, file endpoints and OData guides, plus the OpenAPI spec `swagger.json`)

Overview of transport, protocol, and security features of the NIRWise REST API service.


## Transport — HTTP & HTTPS

The NIRWise REST service supports both **plain HTTP** and **TLS-encrypted HTTPS**.
The active endpoints are determined by the server-side Kestrel configuration defined in `appsettings.json`.

| Protocol | Default Port | Notes |
| --- | --- | --- |
| **HTTP** | `46733` | Plain-text. Suitable for trusted local networks or development. |
| **HTTPS** | `46734` | TLS encrypted. Requires a valid certificate configured on the server. |

### Configuration

Kestrel endpoints are configured in `appsettings.json` under the `Kestrel:Endpoints` section.
The default protocol is `Http1AndHttp2`.
The HTTPS endpoint references a certificate from the local certificate store (by subject name or thumbprint).
By default, only the HTTP endpoint is active; uncomment the HTTPS section to enable TLS.

```
"Kestrel": {
  "EndpointDefaults": {
    "Protocols": "Http1AndHttp2"
  },
  "Endpoints": {
    "Http": {
      "Url": "http://0.0.0.0:46733"
    },
    "Https": {
      "Url": "https://0.0.0.0:46734",
      "Protocols": "Http1AndHttp2",
      "Certificate": {
        "Source": "Store",
        "Location": "CurrentUser",
        "Store": "My",
        "AllowInvalid": true,
        "Subject": "buchi-proximate"
      },
      "ClientCertificateMode": "AllowCertificate"
    }
  }
}
```

When connecting to an HTTPS endpoint that uses a **self-signed certificate**, the REST client
must either add the certificate to its trusted root store or suppress certificate validation (development only).




## Protocol — HTTP/1.1 & HTTP/2

The NIRWise REST service supports both **HTTP/1.1** and **HTTP/2**.
The protocol version is negotiated automatically between the client and the server.

| Version | Transport | Negotiation | Notes |
| --- | --- | --- | --- |
| **HTTP/1.1** | HTTP or HTTPS | Default fallback | Universally supported. Used automatically when HTTP/2 is not available. |
| **HTTP/2** | HTTPS (h2) or HTTP cleartext (h2c) | ALPN (TLS) or upgrade header | Multiplexed requests, header compression. Recommended for streaming endpoints. |

### Streaming Endpoints

Endpoints such as `odata/v1.0/MeasExtStream`, `odata/v1.0/MeasStream`,
and `odata/v1.0/PropResultExtStream` use **async streaming**
(`IAsyncEnumerable` / `IEnumerable`) to return results incrementally.
HTTP/2 is particularly beneficial for these endpoints as it allows the connection to remain
open and receive data as it is produced, without buffering the full result set in memory.

### Client Configuration (.NET)

```
var handler = new HttpClientHandler();
// For self-signed certificates (development only):
// handler.ServerCertificateCustomValidationCallback = (_, _, _, _) => true;

var client = new HttpClient(handler)
{
    BaseAddress = new Uri("https://<nirwise-host>:46734/"),
    DefaultRequestVersion = HttpVersion.Version20,
    DefaultVersionPolicy = HttpVersionPolicy.RequestVersionOrLower  // falls back to 1.1
};
```




## Authentication — HMAC-SHA256 Challenge / Response

When password protection is enabled on the server, every REST client must authenticate before
calling protected endpoints. Authentication uses a **two-step challenge / response**
scheme based on **HMAC-SHA256**. On success the server issues a **bearer token**
that must be included in subsequent requests.

If **no password** is configured on the server, authentication is not required and
all API endpoints are accessible without a token.

### Authentication Flow

1. **Request a challenge nonce**  
   `POST api/v1.0/auth/challenge`  
   Send the client's current UTC timestamp in the request body (`AuthChallengeRequest`).
   The server validates that the clock drift is within ±10 seconds. On success it returns a
   **single-use nonce** valid for 60 seconds and the server's unique `ServerKey`
   (`AuthChallengeResponse`).
2. **Compute the HMAC-SHA256 proof**  
   Using the nonce received in step 1, compute the proof locally:

   proof = Base64( HMAC‑SHA256( key = UTF8(password), data = UTF8(nonce) ) )
3. **Authenticate and obtain a bearer token**  
   `POST api/v1.0/auth/login`  
   Send the `nonce` and the computed `proof` in the request body (`AuthLoginRequest`).
   On success the server returns an `AuthLoginResponse` containing the **bearer token**.
4. **Include the token in subsequent requests**  
   Add the `Authorization` HTTP header to every protected API call:

   ```
   Authorization: Bearer <token>
   ```

   The token has **sliding expiration** and is bound to the client's IP address.
   Each successful authenticated request resets the expiration timer.
5. **Logout (optional)**  
   `POST api/v1.0/auth/logout`  
   Invalidates the current bearer token immediately. The client must re-authenticate to obtain a new token.

### Request / Response Models

| Step | Endpoint | Request Model | Response Model |
| --- | --- | --- | --- |
| 1 — Challenge | `POST api/v1.0/auth/challenge` | `AuthChallengeRequest` | `AuthChallengeResponse` |
| 2 — Login | `POST api/v1.0/auth/login` | `AuthLoginRequest` | `AuthLoginResponse` |
| 3 — Logout | `POST api/v1.0/auth/logout` | — | `200 OK` |

### Example (.NET)

```
// Step 1 — Challenge
var challengeResp = await client.PostAsJsonAsync("api/v1.0/auth/challenge",
    new { TimestampUtc = DateTime.UtcNow });
var challenge = await challengeResp.Content.ReadFromJsonAsync<AuthChallengeResponse>();

// Step 2 — Compute HMAC-SHA256 proof
using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(password));
var proof = Convert.ToBase64String(
    hmac.ComputeHash(Encoding.UTF8.GetBytes(challenge!.Nonce)));

// Step 3 — Login
var loginResp = await client.PostAsJsonAsync("api/v1.0/auth/login",
    new { Nonce = challenge.Nonce, Proof = proof });
var login = await loginResp.Content.ReadFromJsonAsync<AuthLoginResponse>();

// Step 4 — Use the token
client.DefaultRequestHeaders.Authorization =
    new AuthenticationHeaderValue("Bearer", login!.Token);
```

### Token Behaviour

* The token has **sliding expiration** — each authenticated request extends the token's lifetime.
* The token is **bound to the client IP address**. Requests from a different IP are rejected even if the token is valid.
* A nonce is **single-use** and expires after 60 seconds; request a new challenge for each login attempt.
* If the server clock and client clock differ by more than **±10 seconds**, the challenge request returns `400 Bad Request`.




## Operation Synchronization & 503 Busy Response

The NIRWise system runs on hardware with limited CPU and RAM resources. During certain critical
operations (parallel measurements, calibration) NIRWise acquires an exclusive lock to ensure
adequate system resources are available.

### Behaviour

* While NIRWise holds the lock, incoming REST requests **wait up to 1 500 ms** for the lock to be released.
* If the lock is not released within that window, the service returns **HTTP 503 Service Unavailable** together with a `BusyResponse` body indicating how long the client should wait before retrying.
* NIRWise itself waits **indefinitely** for any in-progress REST request to complete before acquiring the lock.
* Synchronization can be **disabled** by setting the environment variable `NIRWise.RestApi.SyncAccess` to `false`.

### Client Retry Strategy

When the client receives a `503` response, it should inspect the `BusyResponse`
body for the recommended retry delay and back off accordingly before retrying.

```
// Pseudocode — retry on 503 BusyResponse
var response = await client.GetAsync("api/v1.0/proximate-state");
if ((int)response.StatusCode == 503)
{
    var busy = await response.Content.ReadFromJsonAsync<BusyResponse>();
    await Task.Delay(busy.TimeToWaitMs);
    // retry the request…
}
```

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `NIRWise.RestApi.SyncAccess` | `true` | Set to `false` to disable operation synchronization entirely. |
| `NirWise.RestClient.LockAcquisition.WillingTimeToWaitMs` | `1500` | Maximum milliseconds a REST client waits to acquire the lock (valid range: 100–5000). |




## Base URLs

| Scope | URL Pattern | Example |
| --- | --- | --- |
| REST API | `http(s)://<host>:<port>/api/v1.0/` | `http://192.168.1.10:46733/api/v1.0/proximate-state` |
| OData API | `http(s)://<host>:<port>/odata/v1.0/` | `http://192.168.1.10:46733/odata/v1.0/MeasExtList` |
| API Version | `http(s)://<host>:<port>/api/api-version` | `http://192.168.1.10:46733/api/api-version` |