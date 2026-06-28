# Model Provider Protocol (MPP)

**Working name — provisional.** Status: Draft v0.1 (2026-06-28). Not yet adopted by any body.

A provider-implements, consumer-consumes protocol that lets an AI/LLM provider
self-describe its models, pricing, capabilities, endpoints, authentication, and
**live quota state** in a standard, machine-readable form — so that gateways,
agents, and tooling can discover and manage providers without scraping web pages
or maintaining curated registries.

---

## 1. Overview & Goals

### 1.1 Problem

There is no industry standard for a provider to expose its model catalog with
pricing, context, capabilities, rate-limit ceilings, deprecations, or live quota
state. In practice:

- The only semi-standard surface is OpenAI-compatible `GET /v1/models`, which
  returns **model IDs only** — no pricing, no capabilities, no rate limits.
- Every gateway (LiteLLM, Bifrost, OpenRouter) maintains its **own curated
  registry** of model metadata.
- Live quota state is conveyed via **non-standard response headers** (OpenAI
  `x-ratelimit-*`, Anthropic `anthropic-ratelimit-*`, Groq `x-groq-*`) or
  provider-specific admin dashboards.
- Providers without a clean API (e.g. subscription-based) must be **scraped**.

### 1.2 Goals

1. **Static self-description:** a provider declares its models, pricing,
   context, capabilities, endpoints, auth methods, rate-limit ceilings,
   deprecations, and free tier via a standard API.
2. **Live quota state:** a provider exposes current quota usage via (a) standard
   response headers on every inference response, and (b) a queryable balance
   endpoint for pre-flight decisions.
3. **Auth declaration:** a provider declares its supported authentication
   methods so consumers can authenticate without trial-and-error.
4. **Provider-managed:** a provider can register, update, and deregister itself,
   including rotating its own secrets, without gateway-specific knowledge.
5. **Complementary, not replacement:** MPP sits alongside OpenAI-compatible
   inference APIs and MCP (tool/context); it does not replace either.

### 1.3 Non-goals

- Standardizing the inference request/response shape (that is OpenAI-compatible's
  de-facto role).
- Standardizing tool/context integration (that is MCP's role).
- Standardizing model file formats (ONNX, GGUF).

---

## 2. Roles & Conformance

| Role | Description |
|------|-------------|
| **Provider** | An AI/LLM service that implements the MPP surfaces. |
| **Consumer** | A gateway, agent, or tool that reads MPP to discover/manage providers. |

**Conformance levels:**

- **MPP-Static:** implements §6 (Registration) + §5 (Auth declaration).
- **MPP-Push:** additionally implements §8 (live quota response headers).
- **MPP-Pull:** additionally implements §9 (balance endpoint).

A provider SHOULD implement at least MPP-Static. Consumers SHOULD support
providers at every level and fall back to scraping/curated registries for
non-conformant providers (see §13).

---

## 3. Surfaces

MPP defines four surfaces:

1. **Discovery (§4):** how a consumer finds a provider's MPP endpoint.
2. **Authentication declaration (§5):** supported auth methods.
3. **Registration (§6):** static catalog — models, pricing, capabilities,
   endpoints, rate-limit ceilings, deprecations, free tier, secrets, health.
4. **Live quota (§7–§9):** a shared quota-bucket model (§7), exposed via
   standard response headers (§8, push) and a balance endpoint (§9, pull).

Registration and live-quota are **distinct surfaces** with different caching and
auth: registration is largely static and cacheable; live quota is per-key and
dynamic.

---

## 4. Discovery

A provider advertises its MPP support via a well-known URL:

```
GET https://<provider-host>/.well-known/model-provider
```

Returns the provider descriptor:

```json
{
  "mpp_version": "0.1",
  "provider_id": "anthropic",
  "display_name": "Anthropic",
  "base_url": "https://api.anthropic.com",
  "registration_url": "https://api.anthropic.com/mpp",
  "balance_url": "https://api.anthropic.com/mpp/balance",
  "authentication": { "...see §5..." },
  "conformance": ["MPP-Static", "MPP-Push", "MPP-Pull"]
}
```

Consumers MAY alternatively discover MPP via a `Link` header on `GET /v1/models`:

```
Link: <https://api.anthropic.com/mpp>; rel="https://modelprovider.org/rel/mpp"
```

A consumer that finds no MPP advertisement treats the provider as
non-conformant and falls back (§13).

---

## 5. Authentication Declaration

The provider declares the auth methods it supports. A consumer uses this to
authenticate to inference, registration, and balance without probing.

```json
"authentication": {
  "methods": [
    {
      "type": "bearer",
      "header": "Authorization",
      "format": "Bearer {key}",
      "key_acquisition": "provider-issued"
    },
    {
      "type": "api_key",
      "header": "x-api-key",
      "key_acquisition": "provider-issued"
    },
    {
      "type": "oauth2",
      "flow": "client_credentials",
      "token_endpoint": "https://auth.anthropic.com/oauth/token",
      "scopes": ["models:read", "inference:write"],
      "token_header": "Authorization",
      "token_format": "Bearer {access_token}"
    },
    {
      "type": "mtls",
      "cert_required": true,
      "ca_cert_pem": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----",
      "client_cert_subject": "CN=consumer.example.com"
    },
    {
      "type": "signed",
      "scheme": "hmac-sha256",
      "key_header": "X-Provider-Key",
      "signature_header": "X-Provider-Signature",
      "signed_fields": ["method", "path", "date", "body-sha256"]
    }
  ],
  "default_method": "bearer",
  "rotatable": true
}
```

| Field | Meaning |
|-------|---------|
| `type` | `bearer` \| `api_key` \| `oauth2` \| `mtls` \| `signed` |
| `header` / `token_header` | Header the credential is sent in |
| `format` | Credential format template |
| `key_acquisition` | `provider-issued` \| `oauth2` \| `mtls-cert` \| `shared-secret` |
| `rotatable` | Whether the provider supports key rotation via §6.6 |

**Auth scope by surface:**

- **Discovery (§4):** unauthenticated (public descriptor).
- **Registration (§6):** authenticated with a provider-issued **management
  credential** (distinct from an inference key; see §6.1).
- **Balance (§9):** authenticated with the **inference credential** whose quota
  is being queried (it is per-key state).
- **Inference:** per the declared method; outside MPP's scope.

---

## 6. Surface 1 — Registration (Static Catalog)

A provider registers itself and declares its catalog. Registration is
**provider-driven** (the provider calls the gateway/consumer's registration
endpoint, or exposes its own); this section specifies the schema either way.

### 6.1 Management credential

Registration calls use a **management credential** (a provider-specific secret
or OAuth scope), separate from inference keys. This lets a provider manage its
own catalog and rotate inference keys without handing out inference rights.

### 6.2 Endpoints

| Method + Path | Purpose |
|---------------|---------|
| `POST /mpp/register` | Register or update the provider descriptor (id, base_url, auth, endpoints, capabilities) |
| `DELETE /mpp/register` | Deregister |
| `GET /mpp/models` | List models (public; unauthenticated or inference-auth) |
| `PUT /mpp/models` | Replace the model catalog (management-auth) |
| `GET /mpp/pricing` | Pricing for all models |
| `GET /mpp/rate-limits` | Rate-limit ceilings (static) per model |
| `GET /mpp/deprecations` | Deprecated models + migration targets |
| `GET /mpp/free-tier` | Free-tier limits, if any |
| `GET /mpp/account` | Account/org-level info (plan, billing tier) |
| `GET /mpp/health` | Provider health (status, incidents) |
| `POST /mpp/secrets` | Store a named secret reference (not the secret value) |
| `POST /mpp/secrets/rotate` | Rotate a named secret |

### 6.3 Provider descriptor (`POST /mpp/register`)

```json
{
  "provider_id": "anthropic",
  "display_name": "Anthropic",
  "base_url": "https://api.anthropic.com",
  "auth_header": "x-api-key",
  "auth_format": "api_key",
  "authentication": { "...see §5..." },
  "endpoints": [
    { "path": "/v1/messages", "methods": ["POST"], "compatibility": "anthropic_messages" },
    { "path": "/v1/chat/completions", "methods": ["POST"], "compatibility": "openai_chat" }
  ],
  "capabilities": ["chat", "streaming", "tools", "vision", "reasoning"],
  "conformance": ["MPP-Static", "MPP-Push", "MPP-Pull"]
}
```

### 6.4 Model schema (`RegisteredModel`)

```json
{
  "id": "claude-opus-4.7",
  "canonical_slug": "anthropic/claude-opus-4.7",
  "pricing": {
    "input": 0.000015,
    "output": 0.000075,
    "cache_read": 0.0000015,
    "image": 0.0,
    "audio": 0.0,
    "video": 0.0,
    "additional": {}
  },
  "context_length": 200000,
  "max_output_tokens": 32000,
  "capabilities": {
    "tool_call": true,
    "vision": true,
    "reasoning": true,
    "json_mode": true,
    "streaming": true,
    "attachment": true
  },
  "family": "claude-opus",
  "modalities": { "input": ["text", "image", "pdf"], "output": ["text"] },
  "reasoning": true,
  "tool_call": true,
  "open_weights": false,
  "knowledge": "2025-01",
  "release_date": "2025-11-01",
  "last_updated": "2026-05-01",
  "description": "Anthropic flagship reasoning model.",
  "rate_limits": {
    "rpm": 50,
    "tpm": 100000,
    "tpd": 0
  },
  "variant": {
    "base_model": "claude-opus-4.7",
    "type": "reasoning",
    "value": "high",
    "reasoning_level": "high",
    "thinking": true,
    "speed": "standard",
    "priority": false
  },
  "deprecated": false
}
```

| Field | Meaning |
|-------|---------|
| `pricing` | Per-unit USD costs; `additional` for provider-specific line items |
| `rate_limits` | **Static ceilings** (RPM/TPM/TPD). Live state is §7–§9. |
| `variant` | A named variant of a base model (reasoning level, context, speed) |
| `capabilities` | Feature flags a consumer can route on |
| `modalities` | Input/output modality lists |
| `knowledge` | Knowledge cutoff date |
| `deprecated` | If true, see `GET /mpp/deprecations` for migration target |

### 6.5 Deprecations (`GET /mpp/deprecations`)

```json
{
  "provider_id": "anthropic",
  "deprecations": [
    {
      "model_id": "claude-opus-4.6",
      "deprecated": true,
      "migration_target": "claude-opus-4.7",
      "deprecation_date": "2026-04-01",
      "reason": "Replaced by claude-opus-4.7"
    }
  ]
}
```

### 6.6 Secrets (`POST /mpp/secrets`, `/mpp/secrets/rotate`)

MPP does **not** transport secret values. A provider (or consumer) records a
**named reference** to a secret held out-of-band (env var, vault, file), and
rotation changes the reference, not the value:

```json
{ "name": "anthropic-primary", "ref": "env.ANTHROPIC_API_KEY", "rotatable": true }
```

Rotation:

```json
{ "name": "anthropic-primary", "new_ref": "env.ANTHROPIC_API_KEY_V2" }
```

### 6.7 Health (`GET /mpp/health`)

```json
{
  "provider_id": "anthropic",
  "status": "operational",
  "incidents": [],
  "checked_at": "2026-06-28T12:00:00Z"
}
```

---

## 7. Quota Bucket Model (shared)

Both static ceilings (§6.4 `rate_limits`) and live state (§8, §9) are expressed
in terms of **named quota buckets**. A bucket is a scoped, windowed limit on a
unit.

```json
{
  "name": "daily_spend",
  "scope": "org",
  "limit": 100.00,
  "unit": "dollars",
  "window": "1d",
  "calendar_aligned": true,
  "remaining": 15.00,
  "used": 85.00,
  "percent_used": 85,
  "reset_at": "2026-06-29T00:00:00Z"
}
```

| Field | Static? | Live? | Meaning |
|-------|:------:|:----:|---------|
| `name` | ✅ | ✅ | Bucket identifier (e.g. `rpm`, `tpm`, `daily_spend`) |
| `scope` | ✅ | ✅ | `key` \| `org` \| `model` \| `key+model` |
| `limit` | ✅ | ✅ | The ceiling |
| `unit` | ✅ | ✅ | `requests` \| `tokens` \| `dollars` \| `content-bytes` \| … |
| `window` | ✅ | ✅ | `1m` \| `1h` \| `1d` \| `1M` \| `1Y` (seconds also allowed) |
| `calendar_aligned` | ✅ | ✅ | If true, resets at UTC calendar boundaries vs rolling |
| `remaining` | — | ✅ | Units left in the current window |
| `used` | — | ✅ | Units consumed in the current window |
| `percent_used` | — | ✅ | 0–100 (enables "back off at 85%" rules) |
| `reset_at` | — | ✅ | ISO-8601 when the window resets |

`percent_used` is the field that makes the "85% of quota" use case trivial for
agents and gateways: a consumer reads a single number to decide whether to
pre-emptively switch provider, warn a user, or throttle.

---

## 8. Surface 2 — Live Quota Push (Response Headers)

**MPP adopts [draft-ietf-httpapi-ratelimit-headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)**
(active Internet-Draft, IETF httpapi WG) as the standard way providers expose
live quota state on **every inference response**.

The draft defines two header fields:

- `RateLimit-Policy:` the named quota policies (ceilings + windows + units).
- `RateLimit:` the currently-available quota under each policy.

### 8.1 Grammar (per the IETF draft)

```
RateLimit-Policy: "<name>";q=<limit>;w=<window-seconds>[;qu="<unit>"][;pk=<partition-key>][;burst=<n>]
                  , "<name2>";q=<limit2>;w=<window2-seconds> ...

RateLimit:        "<name>";r=<remaining>;t=<reset-seconds>[;q=<limit>][;pk=<partition-key>]
                  , "<name2>";r=<remaining2>;t=<reset2-seconds> ...
```

- `q` = quota limit, `w` = window in seconds, `qu` = unit (default `requests`),
  `r` = remaining, `t` = seconds until reset, `pk` = partition key (e.g. per-user).
- Multiple named policies are comma-separated.

### 8.2 MPP provider example

A provider response carrying both per-minute and daily-spend quota:

```
RateLimit-Policy: "rpm";q=60;w=60, "tpm";q=100000;w=60, "daily_spend";q=100;w=86400;qu="dollars"
RateLimit:        "rpm";r=42;t=30, "tpm";r=87000;t=30, "daily_spend";r=15;t=43200
```

A consumer computes `percent_used = (q - r) / q * 100` per bucket. (The pull
endpoint §9 returns `percent_used` directly; the push form requires the
consumer to derive it.)

### 8.3 Migration / compatibility

The widely-deployed **de-facto** triple header (`RateLimit-Limit`,
`RateLimit-Remaining`, `RateLimit-Reset`, and the older `X-RateLimit-*`) is
recognized by consumers as a **transitional** form. MPP-conformant providers
SHOULD emit the current IETF headers; consumers SHOULD accept both. This is
also the standardization wedge: MPP pushes LLM providers toward the IETF draft
and away from `x-ratelimit-*` / `anthropic-ratelimit-*` fragmentation.

---

## 9. Surface 3 — Live Quota Pull (Balance Endpoint)

For **pre-flight** decisions (routing before a call, agent model selection,
user-facing "you're at 85%"), the consumer queries the balance endpoint with the
inference credential:

```
GET /mpp/balance
Authorization: Bearer <inference-key>
```

Response:

```json
{
  "provider_id": "anthropic",
  "key_id": "sk-ant-...abc",
  "retrieved_at": "2026-06-28T12:00:30Z",
  "quota_buckets": [
    {
      "name": "rpm",
      "scope": "key",
      "limit": 60,
      "unit": "requests",
      "window": "1m",
      "calendar_aligned": false,
      "remaining": 42,
      "used": 18,
      "percent_used": 30,
      "reset_at": "2026-06-28T12:01:00Z"
    },
    {
      "name": "tpm",
      "scope": "key",
      "limit": 100000,
      "unit": "tokens",
      "window": "1m",
      "calendar_aligned": false,
      "remaining": 87000,
      "used": 13000,
      "percent_used": 13,
      "reset_at": "2026-06-28T12:01:00Z"
    },
    {
      "name": "daily_spend",
      "scope": "org",
      "limit": 100.00,
      "unit": "dollars",
      "window": "1d",
      "calendar_aligned": true,
      "remaining": 15.00,
      "used": 85.00,
      "percent_used": 85,
      "reset_at": "2026-06-29T00:00:00Z"
    }
  ]
}
```

- Authenticated with the **inference credential** (per-key state).
- Consumers SHOULD cache briefly (e.g. 5–15s) to avoid hammering the endpoint.
- A provider that implements MPP-Push but not MPP-Pull still lets consumers
  derive live state from response headers; the pull endpoint is for pre-flight.

### 9.1 Optional: per-model balance

`GET /mpp/balance?model=claude-opus-4.7` returns only buckets scoped to that
model, where the provider distinguishes per-model quotas.

---

## 10. Relationship to Existing Standards

| Standard | Relationship |
|----------|--------------|
| **OpenAI-compatible `/v1/chat/completions`, `/v1/models`** | MPP is a **companion**. Inference stays OpenAI-compatible; MPP adds metadata + quota that `/v1/models` lacks. |
| **`draft-ietf-httpapi-ratelimit-headers`** | MPP **adopts** this for the push side (§8). MPP does not redefine the headers; it mandates their use for LLM providers and maps them to the quota-bucket model. |
| **MCP (Model Context Protocol)** | **Complementary.** MCP = tools/context between agent and resources. MPP = provider self-description + quota between provider and gateway/agent. Orthogonal axes. |
| **OpenAPI** | MPP endpoints (§6, §9) can be described in OpenAPI; a provider MAY publish an OpenAPI doc for its MPP surface. |
| **Hugging Face Model Cards** | Documentation convention for hosted models. MPP is a live, machine-readable, API-served schema with commercial/operational fields (pricing, rate limits, balance). |
| **models.dev** | A community-curated aggregator. A consumer MAY use models.dev as a fallback for non-MPP providers (§13). |

---

## 11. Versioning

- `mpp_version` in the descriptor (§4) follows semver.
- Providers add fields; consumers ignore unknown fields (forward-compatible).
- Breaking changes bump the major version and are advertised in the descriptor.
- The quota-bucket model (§7) is versioned independently within the descriptor.

---

## 12. Security & Privacy Considerations

- **Balance is per-key state.** The balance endpoint (§9) MUST require the
  inference credential; never expose one key's quota to another.
- **Secrets are references, not values.** §6.6 transports only named references;
  secret values live out-of-band (env, vault).
- **Management vs inference credentials.** Registration (§6) uses a separate
  management credential so catalog/key management cannot be confused with
  inference rights.
- **Information disclosure.** Live quota reveals usage patterns; providers MAY
  redact `used`/`remaining` for org-scoped buckets when queried with a
  key-scoped credential.
- **Rate-limit headers are advisory.** Per the IETF draft, available quota is
  not a granted request — consumers MUST still handle 429.

---

## 13. Adoption Posture (Fallback)

MPP is **opt-in**. Consumers MUST support non-conformant providers via the same
priority chain used today:

1. **MPP registration** (this spec) — full metadata + quota, if the provider
   implements it.
2. **Provider `/v1/models`** — model IDs only; rest inferred.
3. **Aggregator** (e.g. models.dev) — community-curated metadata.
4. **Scraping** (e.g. acp-harness) — for providers with no API at all.
5. **Name-based inference** — last resort.

This mirrors the existing gateway's `getModelInfo` priority chain and means MPP
can roll out incrementally: every provider that adopts it removes a scraping
target, but non-adopters keep working.

---

## Appendix A — Worked Examples

### A.1 Agent pre-flight routing using balance

An agent deciding between two providers before a call:

```bash
# Query both
GET https://api.groq.com/mpp/balance   → daily_spend.percent_used = 92
GET https://api.anthropic.com/mpp/balance → daily_spend.percent_used = 41
```

Agent picks Anthropic (under its 85% threshold) without making a trial call.

### A.2 Gateway mid-flight backoff using headers

A gateway makes a call to Groq and receives:

```
RateLimit-Policy: "rpm";q=30;w=60
RateLimit:        "rpm";r=2;t=12
```

`percent_used = 93%`. The gateway backs off or routes the next request to a
fallback provider for the next 12s, without a separate balance call.

### A.3 Provider self-registration

```bash
POST https://gateway.example.com/mpp/register
Authorization: Bearer <management-credential>
{
  "provider_id": "xiaomi-api",
  "display_name": "Xiaomi MiMo API",
  "base_url": "https://api.xiaomimimo.com",
  "authentication": { "methods": [ { "type": "bearer", "header": "Authorization" } ] },
  "endpoints": [ { "path": "/v1/chat/completions", "methods": ["POST"], "compatibility": "openai_chat" } ],
  "conformance": ["MPP-Static"]
}
```

The gateway now routes `xiaomi-api/*` models with no manual config and no
scraping.

---

## Appendix B — Open Questions

- **Governance:** should MPP live as a standalone spec, under a foundation
  (Linux Foundation AI&Data), or as an extension of the IETF httpapi work?
- **Naming:** "Model Provider Protocol (MPP)" is a working title.
- **Push vs pull parity:** should `percent_used` be derivable from headers
  alone (it is, via `(q-r)/q`), or should the draft add it natively?
- **Partition keys (`pk`):** how to map per-user/per-key partitioning to MPP's
  `scope` field cleanly.
- **Streaming:** how to surface quota headers mid-stream (final chunk? headers
  on the stream open?).

---

*Draft v0.1, 2026-06-28. The quota push surface (§8) adopts
[draft-ietf-httpapi-ratelimit-headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/).
Name and governance are provisional; see Appendix B.*
