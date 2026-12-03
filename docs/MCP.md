# MCP access to existing HTTP APIs

> **Pending rollout:** deploy and verify both the gateway restriction and backend
> before treating the endpoint as available. The public-facing setup guide is
> maintained in `Tutorial.md` under **AI assistants**; this file is the detailed
> repository reference and is not a separate published Apidog page.

Subscan exposes `/mcp` on the same backend as its HTTP APIs. This is a protocol
adapter: it invokes the existing HTTP router in-process and returns the original
API response. It does not use an LLM, agent, RAG, a separate service, or new data
queries.

## Transport and authentication

- Use Streamable HTTP at `https://<network>.api.subscan.io/mcp` once the backend
  and gateway configuration have been deployed. This URL is not a claim that
  the feature is already live.
- The endpoint is stateless and returns JSON. There are no persistent sessions,
  SSE subscriptions, or separate `/sse` endpoint. GET and DELETE return 405.
- The pinned MCP Go SDK handles initialization, protocol negotiation, discovery,
  and calls. SDK v1.9.0 supports protocol versions 2024-11-05, 2025-03-26,
  2025-06-18, 2025-11-25, and 2026-07-28. The integration suite exercises the
  SDK client's negotiated version and explicit 2025-06-18 requests.
- Configure the client's MCP URL and `X-API-Key` header using your existing
  paid-plan Subscan API key. The client must support custom HTTP headers; this
  adapter does not add an OAuth login flow.
- Select the network through its existing API host. Tool arguments cannot select
  an arbitrary host or URL.
- Cross-origin browser requests are rejected; this endpoint does not add CORS.

The endpoint is restricted to **paid API keys** by the companion Open Platform
[WAF change](https://github.com/subscan-explorer/open-platform/pull/267).
Free-plan keys (`IsFree`) and missing/invalid keys cannot access any
MCP operation, including initialization and tool discovery. Existing API-key
expiry, rate limits, and daily/monthly quotas still apply. Initialization and
`tools/list` requests count toward the existing request quota too.

Deploy the gateway restriction before exposing the backend endpoint. API-key
verification and WAF failures reject MCP traffic instead of allowing it through.
The gateway does not need to parse MCP bodies or maintain a tool-to-API mapping:
free users cannot enter `/mcp`, while paid users retain access to the existing
Swagger APIs. The backend preserves gateway-injected page/history limits through
the original HTTP middleware. Internal APIs remain unchanged.

## Tool discovery and mapping

The compiled public Swagger (`docs/api/docs.go`, generated alongside
`docs/api/swagger.json`) is the sole operation catalog. All 275 currently
published operations are mapped automatically; undocumented routes and
`/internal/*` or `/api/internal/*` endpoints are not exposed. EVM `internalTx`
means an on-chain internal transaction and remains a normal documented tool.

Call `tools/list` and follow `nextCursor` until it is empty. Each tool has the
HTTP method and path in its description. Names are the lowercase method followed
by the path with `/` replaced by `_`, without its leading slash:

| HTTP operation | MCP tool |
| --- | --- |
| `POST /api/scan/block` | `post_api_scan_block` |
| `GET /api/now` | `get_api_now` |
| `GET /api/scan/dap/events` | `get_api_scan_dap_events` |

For a Swagger body parameter, `arguments` is the body object itself, without a
`params` wrapper. For documented query parameters, argument values are encoded
into the URL query. A documented GET with a body retains its JSON body.
Schemas include reachable definitions without copying unrelated response models.
The existing HTTP handlers remain responsible for business validation.

Coverage follows Swagger, including its limitations: undocumented parameters are
not added to tool schemas. Operations unavailable on the current network still
return the existing HTTP error (for example, 404); discovery does not imply that
every network supports every operation.

## Example

After the client's standard MCP initialization, a tool call uses:

```http
POST /mcp
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2025-06-18
X-API-Key: <your-api-key>

{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"post_api_scan_block","arguments":{"block_num":123}}}
```

The JSON-RPC response has a `result.content` text item containing the unchanged
HTTP response body, including Subscan's `code`, `message`, `generated_at`, and
`data` fields where present. JSON numbers are not decoded into floating point and
re-encoded. There is no extra generated analysis or summary.

## Errors and limits

- Malformed protocol requests and unknown tools use SDK JSON-RPC errors.
- Invalid argument objects, invalid query values, HTTP non-2xx responses, and
  nonzero Subscan response `code` values produce `result.isError: true`.
- Existing API errors retain their original response body. Transport HTTP status
  is not copied to the outer successful JSON-RPC envelope; inspect `isError`.
- Existing API pagination and configured request timeouts remain effective.
  Cancellation/deadlines propagate to the dispatched request.
- MCP request bodies are limited to 1 MiB. Buffered API responses are limited to
  16 MiB; larger responses return an explicit tool error, not truncated data.
- There are no automatic retries, extra RPC calls, or database queries in the
  adapter. One tool invocation dispatches one existing HTTP request.

## Validation

From the repository root:

```sh
source ~/.gvm/scripts/gvm
gvm use go1.26.10
export GOTOOLCHAIN=local
go test -mod=mod -v ./internal/server/mcp ./internal/server/http
go build ./...
make lint
```

When changing existing Swagger-documented APIs, run the normal `make doc`
workflow so both generated Swagger representations remain current. The MCP
endpoint itself is documented here and is not added to public Swagger.
