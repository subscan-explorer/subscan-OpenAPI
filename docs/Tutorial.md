# Getting Started

Subscan supports two separate onboarding paths:

- **Free access through PubFi:** create a PubFi API key and call an eligible Subscan route through the PubFi Gateway.
- **Direct paid access through Subscan:** purchase or upgrade a plan on the Subscan API Platform, create a new direct
  Subscan API key under that plan, and call the network-specific Subscan API host.

Subscan no longer issues new free API keys from the Subscan API Platform, but the direct platform remains the supported
place to purchase, upgrade, renew, and manage paid Subscan plans and to create new direct API keys under those plans.
PubFi credentials and direct Subscan credentials are not interchangeable.

## Choose an access path

| Requirement | Access path |
|-------------|-------------|
| New free access | Create a PubFi account and use a PubFi API key with an eligible `:free` Subscan route. |
| Direct Subscan paid access | Purchase a plan on the [Subscan Pricing page](https://pro.subscan.io/pricing), then create a new direct API key and manage it on the [API Service page](https://pro.subscan.io/api_service). |
| Upgrade or renew an existing direct plan | Use the plan, subscription, and renewal controls on the Subscan API Platform. |
| PubFi metered access | Follow the selected PubFi route's current billing policy. |

## Free access through PubFi

This section uses the PubFi production Dashboard and API base URL:

- Dashboard: [pubfi.ai/dashboard](https://pubfi.ai/dashboard)
- API base URL: `https://api.pubfi.ai`

The live Registry and Runtime OpenAPI are the authority for the routes and limits that are available at any given time.

### 1. Sign in to PubFi

Open the [PubFi sign-in page](https://pubfi.ai/login). Use the email or Google sign-in flow to create or access your
PubFi account. After authentication, open the [PubFi Dashboard](https://pubfi.ai/dashboard).

![PubFi sign-in page](https://raw.githubusercontent.com/subscan-explorer/subscan-OpenAPI/main/docs/images/pubfi-login.jpg)

### 2. Create a PubFi API key

1. In the Dashboard, find the **API keys** section.
2. Select **Create key**.
3. Enter a descriptive name, such as `subscan-local-dev`, and submit the form.
4. Copy the complete secret immediately and store it in a secret manager.

The complete secret is displayed only once. Later, the Dashboard shows a shortened preview rather than the full key.
API-key management requires an authenticated Dashboard session with Owner or Admin membership.

![PubFi Dashboard API keys section](https://raw.githubusercontent.com/subscan-explorer/subscan-OpenAPI/main/docs/images/pubfi-dashboard-api-keys.jpg)

If the key is lost, revoke it from the Dashboard and create a replacement. Never put a real key in source code,
documentation, screenshots, shell history, logs, or a public issue.

### 3. Load the PubFi key securely

For a short local test, load the key into an environment variable. Replace the placeholder locally; never commit the
resulting value:

```shell
export PUBFI_API_KEY='<copy the PubFi API key here>'
export PUBFI_API_BASE='https://api.pubfi.ai'
```

### 4. Verify the key and account binding

The following private, read-only request confirms that the key is valid and shows the billing account bound to it. It
does not create billing state:

```shell
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer ${PUBFI_API_KEY}" \
  "${PUBFI_API_BASE}/v1/auth/context"
```

The response has this shape; values are account-specific:

```json
{
  "principal_id": "<stable execution principal>",
  "billing_account_id": "<billing account for this key>",
  "actor_subject_id": null
}
```

PubFi uses the `Authorization: Bearer ...` header for API-key access. The direct Subscan `X-API-Key` header is not a
substitute for a PubFi API key.

### 5. Find a current Subscan route

Before calling an endpoint, inspect the current public contracts:

```shell
curl --fail --silent --show-error \
  "${PUBFI_API_BASE}/v1/capabilities" > pubfi-capabilities.json

curl --fail --silent --show-error \
  "${PUBFI_API_BASE}/openapi.json" > pubfi-openapi.json
```

Use the response to find a capability whose `provider_key` is `subscan` and whose readiness status is `ready`. Check
the exact HTTP method, path, request policy, and billing mode before making the request.

Do not infer execution from the Subscan Discovery page, an old example, or a saved route. Discovery is useful for
source evaluation; the live Registry and Runtime OpenAPI decide whether a route can run. See
[PubFi API Key and Runtime](https://docs.pubfi.ai/getting-started/api-key-runtime) for the current runtime contract
instead of relying on a screenshot that can become outdated.

### 6. Call Subscan through the PubFi Gateway

Use the exact gateway path published by the current Runtime OpenAPI. Do not construct a path by inserting the direct
Subscan network name unless that complete path is present in the runtime contract. The currently published metadata
route is:

```text
https://api.pubfi.ai/v1/gateway/subscan/api/scan/metadata
```

For example, the current Runtime OpenAPI exposes a ready metadata route with a free variant. Verify that it is still
present before using it:

```shell
export PUBFI_GATEWAY_PATH='/v1/gateway/subscan/api/scan/metadata:free'

curl --fail-with-body --silent --show-error \
  --request POST \
  --header "Authorization: Bearer ${PUBFI_API_KEY}" \
  "${PUBFI_API_BASE}${PUBFI_GATEWAY_PATH}"
```

The literal `:free` suffix selects the advertised free variant. Square brackets are documentation notation only: never
send `[:free]` as part of a URL. Append `:free` only when the matching capability advertises `free_rate_limit` or the
matching OpenAPI operation contains `x-pubfi-free-variant`. A free route still requires the normal PubFi Bearer key; it
is not anonymous and it is not an x402 request.

For a route that does not advertise a free variant, use the exact path and method from the current contract and follow
its billing policy. Remove `:free` only when the normal route is ready and the account has the required allocation or
Credits.

#### Free and billed URLs

For the currently published metadata operation, use one of these complete URLs:

```text
Free variant:
https://api.pubfi.ai/v1/gateway/subscan/api/scan/metadata:free

Billed variant:
https://api.pubfi.ai/v1/gateway/subscan/api/scan/metadata
```

Do not copy `[:free]` into a request URL. The live Registry remains authoritative for whether either exact route,
method, request policy, and billing mode is currently available.

#### Free-route limits

Free-route limits are controlled by PubFi and may be scoped to a provider or route. Read the current
`free_rate_limit` object instead of carrying forward the old Subscan free-plan limit. A free request does not consume
Credits, but it can still be rejected by the account-level request window, concurrency limit, or quota. On `429`,
honor `Retry-After` when it is present and inspect the response code before retrying.

### 7. Manage and rotate PubFi keys

Use the **Edit** and **Revoke** actions in the Dashboard to manage a key. Revocation is irreversible for that key. If a
key may have been exposed, revoke it immediately, create a replacement, update the secret store, and restart clients
that use the old value.

### PubFi troubleshooting

| Status | Meaning in the PubFi flow | Next step |
|--------|---------------------------|-----------|
| `401` | The PubFi key is missing or invalid. | Check the Bearer header and secret. |
| `402` | The selected route requires a billing or admission action. | Inspect the current billing mode and account allocation. |
| `403` | The account is not authorized for the selected route. | Recheck route readiness and account membership. |
| `404` | No active Registry route matches the method and path. | Fetch the current Registry and use an exact ready path. |
| `429` | A free-route, concurrency, or other rate limit was reached. | Honor `Retry-After` and the current limit/quota policy. |
| `503`/`504` | Registry, credential, health, or upstream availability/timeout issue. | Retry with backoff after checking the current runtime status. |

## Direct paid access through Subscan

Use this path when you need to purchase a direct Subscan plan, increase the quota of an existing direct plan, or keep
calling network-specific `*.api.subscan.io` hosts with a direct Subscan API key.

### 1. Sign in to the Subscan API Platform

Open the [Subscan API Platform](https://pro.subscan.io/login), sign in, or create an account and complete email
verification when required.

![Subscan API Platform sign-in](https://api.apidog.com/api/v1/projects/384478/resources/338719/image-preview)

### 2. Purchase or upgrade a paid plan

Review the current plans on the [Subscan Pricing page](https://pro.subscan.io/pricing). Select the plan that matches
your request quota, API-key count, page-size, history, support, and SLA requirements. The direct Developer, Advanced,
Professional, and Enterprise plan paths remain available independently of PubFi.

The Pricing page currently lists Fiat (USD) and Crypto (DOT) payment options and an annual-payment discount. Treat the
live Pricing and checkout pages as authoritative because plan names, quotas, prices, payment options, and discounts may
change.

![Subscan plan payment options](https://api.apidog.com/api/v1/projects/384478/resources/338524/image-preview)

Existing customers can use the platform's upgrade controls to move to an eligible higher plan.

![Upgrade a direct Subscan plan](https://api.apidog.com/api/v1/projects/384478/resources/338525/image-preview)

Enterprise customers should use the contact option shown on the Pricing page for custom requirements.

### 3. Create and manage a direct Subscan API key

After the paid plan is active, open the [API Service page](https://pro.subscan.io/api_service) to create a new direct
API key under that plan and review its plan and status.

![Create a direct Subscan API key](https://api.apidog.com/api/v1/projects/384478/resources/338522/image-preview)

Store the complete secret in a secret manager. If a key is no longer needed or may have been exposed, revoke it from
the API Service page. Revocation is irreversible for that key.

![Revoke a direct Subscan API key](https://api.apidog.com/api/v1/projects/384478/resources/338523/image-preview)

### 4. Call the direct Subscan API

Direct Subscan API requests use the network-specific host and the `X-API-Key` or `x-api-key` header:

```shell
export SUBSCAN_API_KEY='<copy the direct Subscan API key here>'

curl --fail-with-body --silent --show-error \
  --request POST \
  --header "X-API-Key: ${SUBSCAN_API_KEY}" \
  'https://polkadot.api.subscan.io/api/scan/metadata'
```

The direct key's quota and endpoint access follow its active Subscan plan. Do not use a PubFi Bearer key on a direct
Subscan API host.

### 5. Manage subscription and renewal

Use the Subscan API Platform to manage the paid plan's subscription and renewal. The controls available to an account
depend on its current plan and payment method; use the live platform and checkout terms as the authority.

![Manage a direct Subscan subscription](https://api.apidog.com/api/v1/projects/384478/resources/338526/image-preview)

![Renew a direct Subscan plan](https://api.apidog.com/api/v1/projects/384478/resources/338527/image-preview)

## Try the API in this documentation

For direct Subscan requests, open an endpoint and click **Try it**:

1. Select **Polkadot** for the supplied examples, or choose the network required by your application.
2. Enter your own direct Subscan API key in **Credentials** / **Auth**. Endpoints using the same authentication
   scheme can reuse it, so you do not need to rebuild the header for each request.
3. Select a named request example. Start with the minimal example rather than filling every optional field.
4. Click **Send** and inspect both the HTTP status and the JSON `code` / `message` fields.

The [account lookup](https://support.subscan.io/api-36910915),
[token balances](https://support.subscan.io/api-36910912),
[balance history](https://support.subscan.io/api-36910906), and
[transfers](https://support.subscan.io/api-36910916) pages include examples captured from Polkadot.
The transfer examples cover a minimal request, account filtering, a fixed block range, and an invalid page size.
Responses are snapshots; balances, history, and available assets can change.

Choose a network that supports the endpoint and the example's address format and block range. Archived APIs serve
historical data. Balance history can require a date range on networks that do not support block-level history.
PubFi keys belong in the PubFi gateway flow above and cannot authenticate this direct request panel.

## Search documentation

Use **Search docs** to search endpoint descriptions, request and response fields, and the text of the guides.
The keyboard shortcut is **Ctrl/Cmd + Shift + K**. The sidebar's search remains available for names and paths.

## AI assistants

Subscan offers two different MCP uses: reading API documentation and calling the
chain-data APIs. Use the documentation MCP to learn how an API works; use the
network's data MCP to execute a query once that endpoint is enabled.

### Read API documentation

- Click **MCP** in the documentation to obtain the configuration for this public
  documentation site. Use the site's generated configuration rather than inventing
  a site ID. This documentation MCP supplies API definitions and examples; it does
  not execute chain-data queries on your behalf.
- Provide [llms.txt](https://support.subscan.io/llms.txt) so an assistant can discover
  published pages, including this Tutorial. It is a documentation index, not an MCP
  server URL or an API endpoint.
- Add `.md` to a documentation page URL to read its Markdown version, or use
  **Copy Page** to supply the current page as text.

The public documentation MCP does not require your Subscan API key. If your
assistant cannot fetch a page, paste its **Copy Page** Markdown instead.

### Query chain data with MCP — pending rollout

> **Pending rollout:** the data MCP backend and its paid-access gateway restriction
> must be deployed and verified before use. The connection values below describe
> the planned service, not a currently verified live endpoint. Until rollout is
> confirmed, use the existing HTTP APIs described above.

The data MCP adapter exposes the existing Swagger-documented APIs as tools. It
returns the original API data, without generating an AI analysis. Internal and
undocumented APIs are not exposed.

After the endpoint is enabled, add a remote MCP server in a client that supports
Streamable HTTP and custom request headers:

| Client setting | Value |
| --- | --- |
| Transport | Streamable HTTP |
| Server URL, using Polkadot as an example | `https://polkadot.api.subscan.io/mcp` |
| Authentication header | `X-API-Key: <your-paid-Subscan-API-key>` |
| Network selection | Use the correct network's API host from the [endpoint list](https://support.subscan.io/doc-361776#api-endpoints); keep the `/mcp` path. |

Configure the real key through your client's private header or secret settings,
not in an AI prompt, shared configuration, or repository. Use a direct Subscan
paid-plan key from the [API Service page](https://pro.subscan.io/api_service).
PubFi Bearer credentials and the documentation site's MCP configuration do not
provide access to this endpoint. There is no OAuth login flow or separate `/sse`
URL. Free-plan keys receive 403 for every data MCP operation, including tool
listing; missing, invalid, and expired keys are also rejected.

#### Discover and call tools

The client handles MCP initialization. It then uses `tools/list` to discover the
available tools and their input schemas, following `nextCursor` until it is empty.
Use those descriptions and schemas as the source for tool selection and arguments;
there is no separate hand-maintained list of AI interfaces.

For example, `POST /api/scan/block` becomes `post_api_scan_block`. Pass the HTTP
body fields directly as tool arguments, without an extra `params` wrapper:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "post_api_scan_block",
    "arguments": {"block_num": 123}
  }
}
```

A client may instead let you ask, "Get block 123 on Polkadot." The model chooses
and calls the tool; the MCP service itself does not interpret natural language.
The connection's API host selects the network. A listed tool can still be
unavailable on that network and return the original HTTP error.

#### Read results and respect limits

- Results contain the original HTTP response as JSON text in `result.content`.
  Inspect `result.isError` and the API's `code` and `message` before using `data`.
  Nonzero API codes and HTTP non-2xx responses are tool failures, even if the outer
  MCP request completes with HTTP 200. Gateway authentication or rate-limit
  failures can reject the HTTP request before it reaches MCP.
- Preserve large integer precision when reading balances and amounts. Follow the
  field's documented units and decimal scale rather than assuming a display value.
- Existing API pagination, timeouts, rate limits, and request quotas apply.
  Initialization and tool discovery also count toward request quotas. On 429,
  honor `Retry-After` when present instead of retrying immediately.
- MCP request bodies are limited to 1 MiB and buffered API responses to 16 MiB.
  Reduce the page size or narrow the query if the response is too large.

## Further reading

- [Subscan API Pricing](https://pro.subscan.io/pricing)
- [Subscan API Service](https://pro.subscan.io/api_service)
- [Subscan API PRO](https://support.subscan.io/doc-735188)
- [PubFi Quickstart](https://docs.pubfi.ai/getting-started/quickstart)
- [PubFi API Key and Runtime](https://docs.pubfi.ai/getting-started/api-key-runtime)
- [PubFi live Registry](https://api.pubfi.ai/v1/capabilities)
- [PubFi Runtime OpenAPI](https://api.pubfi.ai/openapi.json)
- [Subscan API on PubFi Discovery](https://pubfi.ai/discovery/api/subscan)
- [Subscan API Introduction](https://support.subscan.io/doc-361776)
