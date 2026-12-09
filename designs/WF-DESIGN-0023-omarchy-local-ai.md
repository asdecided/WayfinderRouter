---
schema_version: 1
id: WF-DESIGN-0023
type: design
---

# Omarchy Local AI endpoint contract

| Caller | Endpoint owner | Availability |
| --- | --- | --- |
| Wayfinder Router on the model host | Omarchy Local AI serves one authenticated OpenAI-compatible base URL per running text recipe. | Usable with an explicit Router destination today. |
| An Omarchy machine pairing with Wayfinder | Wayfinder publishes a key-scoped catalogue and a chat endpoint for each advertised recipe. | Proposed managed data-plane interface. Pairing requires these routes to be implemented. |

## Route to a model on the same Omarchy machine

Run `omarchy models status --json` and select an entry from the recipe-keyed `models` object with `kind: "text"` and `unit: "active"`. Copy its `endpoint` (already ending in `/v1`) and its `recipe` ID. The engine assigns ports per recipe, starting at 11435. Wayfinder's fixed-port `local discover` does not enumerate them. Omarchy owns model installation, activation and key generation.

For example, if the selected row reports `http://127.0.0.1:11435/v1` and `inkling-2-mini-llamacpp`, add this destination to the Router policy. `omarchy-text` is the name clients pin at Wayfinder. `model` is the exact ID sent to Omarchy.

```toml
[gateway.models.omarchy-text]
provider = "openai-compatible"
base_url = "http://127.0.0.1:11435/v1"
model = "inkling-2-mini-llamacpp"
api_key_env = "WAYFINDER_OMARCHY_LOCAL_KEY"
api_key_cmd = 'cat "$HOME/.config/omarchy/agent-local/key"'
```

The native Linux Router can read the same user's mode-0600 engine key with this fixed credential command at startup. An already-set `WAYFINDER_OMARCHY_LOCAL_KEY` takes precedence. The runtime checks the bearer on `GET /v1/models` and `POST /v1/chat/completions`. Clients calling a keyed Wayfinder instance use a separate Wayfinder virtual key. Adding the destination leaves selection by `auto` under the operator's existing routing policy.

After activating the reviewed policy, use the Router's loopback address for the proof. For a keyless loopback Router, disable the response cache so the probe exercises upstream delivery. Router 1.1.0 provides this bounded probe.

```sh
wayfinder-router local probe --endpoint http://127.0.0.1:8088 --model omarchy-text --json
```

For a single-machine recipe, expect `status: "passed"`, `served_by: "omarchy-text"` and `execution_boundary: "on-device"`. The probe requires a nonempty answer and a matching terminal receipt. On a key-protected Router the built-in probe cannot present a key. Send an authenticated pinned chat request and match `x-wayfinder-router-request-id` to its receipt on the authorised operator surface. A loopback URL can front a tunnel or a multi-machine recipe. Confirm the recipe runs entirely on this host before promising on-device execution. A stopped model, refused key or failed proof leaves the destination unverified.

## Pair an Omarchy client with Wayfinder

The following wire contract targets the authenticated [managed data plane](../docs/managed-gateway-deployment.md). The operator supplies a TLS DNS origin, for example `https://wayfinder.example.org`. Omarchy pairs by origin on the default HTTPS port and uses the first DNS label as the host name. Supply the DNS name alone. Omarchy rejects explicit ports, IP addresses, embedded credentials and non-root URL paths.

| Request | Contract |
| --- | --- |
| `GET /local-ai/models.json` | Authenticate the Wayfinder virtual key, apply its effective key/workspace model allowlist, and return HTTP 200 with a schema-1 JSON object. A valid key with no advertised models receives `{"schema":1,"models":[]}`. |
| `POST /local-ai/{recipe}/v1/chat/completions` | Authenticate the same way and recheck access at request time. The path and JSON `model` must identify the same advertised recipe. Pin that destination through the existing Chat Completions handler. Preserve its request limits, streaming, cancellation, errors and receipt headers. |

Example catalogue for a key allowed to use one model. The token limits illustrate values a deployment might know for this recipe. The [catalogue schema](omarchy-local-ai-models.schema.json) describes the JSON Wayfinder would publish.

```json
{
  "schema": 1,
  "models": [
    {
      "recipe": "omarchy-text",
      "name": "Inkling 2 Mini",
      "kind": "text",
      "unit": "active",
      "input": ["text"],
      "ctx": 8192,
      "max_tokens": 1024
    }
  ]
}
```

Publish distinct, stable public recipe IDs matching `^[a-z0-9]+([.-][a-z0-9]+)*$`. Omarchy reads up to 1 MiB and processes the first 64 rows. Filter by authorisation before applying either bound and use a stable order. Publish only eligible text destinations explicitly offered by the operator. Routing directives such as `auto` are not recipe IDs to advertise. Report `active` for a destination known to serve requests and `activating` only for a known start in progress. Omit unknown optional limits and capabilities. When a chat template restricts reasoning effort, publish only its supported `reasoning_efforts` so Pi can select a valid level. Catalogue refresh is a metadata read and must never start a model or run inference. Keep provider URLs, credentials and prompt content out of the catalogue.

For the example catalogue, the client posts the following body to `/local-ai/omarchy-text/v1/chat/completions` with `Content-Type: application/json` and `Authorization: Bearer <Wayfinder virtual key>`.

```json
{"model":"omarchy-text","messages":[{"role":"user","content":"Reply with OK."}],"max_tokens":8,"stream":false}
```

Buffered success returns OpenAI-shaped `choices[0].message.content`. With `stream: true`, return the existing Chat Completions SSE stream, including its terminal event. A recipe offered as local must enforce its declared execution boundary on every delivery, regardless of client defaults. Refuse an unavailable pin without falling back to a hosted model. Existing rate and budget limits still apply.

### Pairing acceptance

| Case | Expected observation |
| --- | --- |
| Fresh pairing | `omarchy models pair https://wayfinder.example.org` prompts for the virtual key. `omarchy models network` shows the offered `wayfinder/omarchy-text` recipe. |
| Client launch | `omarchy agent --local-model wayfinder/omarchy-text` can send a streaming request. The gateway records delivery to the pinned route. |
| Missing, invalid or revoked key | Catalogue and inference return HTTP 401. A refused key cannot complete a new pairing. |
| Unknown or unauthorised recipe | Hide it from the catalogue and return the same HTTP 404 for either case on inference. No upstream call. |
| Body names a different recipe or a routing directive | Return HTTP 400 before delivery. The URL pin is authoritative. |
| Stopped or failed destination | Exclude it from subsequent offers. A stale client gets an explicit failure with no call to a different destination. |

Use a Wayfinder-issued bearer for the HTTPS origin. A keyless pairing supported by other Omarchy gateways cannot authenticate to Wayfinder's managed listener. Serve both paths directly over HTTPS. The client strips authorisation on redirects. Keep the loopback operator surface private. Pairing can be verified against a live release when the managed routes are available.

[Upstream engine contract](https://github.com/omacom/omarchy-local-ai/blob/7026cdfbdb21651044eb190c37d44890becc5cbe/docs/engine.md#tailnet-sharing) · [Omarchy gateway pairing](https://github.com/omacom/omarchy-local-ai/pull/129) · [Wayfinder local runtime proof](../decisions/WF-ADR-0086-local-runtime-ownership-and-proof.md)
