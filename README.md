# Model Provider Protocol (MPP)

**A working name — provisional.** Status: **Draft v0.1** — not yet adopted by any
standards body. Early and open for feedback.

A **provider-implements, consumer-consumes** protocol that lets an AI/LLM
provider self-describe its models, pricing, capabilities, endpoints,
authentication, and **live quota state** in a standard, machine-readable form —
so that gateways, agents, and tooling can discover and manage providers without
scraping web pages or maintaining curated registries.

> The full specification lives in [`spec.md`](./spec.md). This README is a
> summary; the spec is authoritative.

---

## The problem

There is no industry standard for a provider to expose its model catalog with
pricing, context, capabilities, rate-limit ceilings, deprecations, or live
quota state. In practice:

- The only semi-standard surface is OpenAI-compatible `GET /v1/models`, which
  returns **model IDs only** — no pricing, no capabilities, no rate limits.
- Every gateway (LiteLLM, Bifrost, OpenRouter) maintains its **own curated
  registry** of model metadata.
- Live quota state is conveyed via **non-standard response headers**
  (`x-ratelimit-*`, `anthropic-ratelimit-*`, `x-groq-*`) or provider-specific
  admin dashboards.
- Providers without a clean API (e.g. subscription-based) must be **scraped**.

MPP exists to replace that with one provider-side contract any consumer can
read.

## What it defines (four surfaces)

1. **Discovery** — `/.well-known/model-provider` (and a `Link` header on
   `/v1/models`) so a consumer finds MPP without guessing.
2. **Authentication declaration** — multi-method (`bearer` / `api_key` /
   `oauth2` / `mtls` / `signed`), with a management credential distinct from
   inference keys.
3. **Registration (static)** — a provider declares its models, pricing, context,
   capabilities, endpoints, rate-limit ceilings, deprecations, free tier,
   secrets (as references), and health.
4. **Live quota** — current usage, in two forms:
   - **Push:** standard response headers on every inference response, adopting
     the IETF [`draft-ietf-httpapi-ratelimit-headers`](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
     (`RateLimit-Policy` / `RateLimit`).
   - **Pull:** a `GET /mpp/balance` endpoint returning per-bucket
     `remaining` / `used` / `percent_used` / `reset_at` for pre-flight
     decisions (e.g. "back off at 85% of quota").

A shared **quota-bucket model** ties static ceilings and live state together:
named buckets, scope (`key`/`org`/`model`), unit (`requests`/`tokens`/`dollars`),
window, and the live fields. `percent_used` is the single field that makes
"back off at 85%" trivial for agents and gateways.

## Who it's for

- **Gateways** — auto-configure providers, route on capabilities/quota, stop
  scraping and stop maintaining curated registries.
- **Agents** — self-discover models/auth/quota and pick intelligently, instead
  of being hardcoded to one provider or going through a gateway.
- **Tooling** — cost calculators, model pickers, IDE plugins consume one
  standard metadata source.

## Relationship to existing standards

| Standard | Relationship |
|----------|--------------|
| OpenAI-compatible `/v1/chat/completions`, `/v1/models` | **Companion.** Inference stays OpenAI-compatible; MPP adds the metadata + quota that `/v1/models` lacks. |
| `draft-ietf-httpapi-ratelimit-headers` | **Adopted** for the push side. MPP mandates its use for LLM providers and maps it to the quota-bucket model. |
| MCP (Model Context Protocol) | **Complementary.** MCP = tools/context between agent and resources; MPP = provider self-description + quota between provider and gateway/agent. Orthogonal axes. |
| OpenAPI | MPP endpoints can be described in OpenAPI; a provider MAY publish an OpenAPI doc for its MPP surface. |

MPP does **not** redefine the inference request/response shape (that is
OpenAI-compatible's de-facto role) or tool/context integration (MCP's role).

## Adoption posture

MPP is **opt-in**. Consumers support non-conformant providers via a fallback
chain (MPP → `/v1/models` → aggregator → scraping → name inference), so it rolls
out incrementally — every provider that adopts it removes a scraping target, and
non-adopters keep working.

## Status & governance

Draft v0.1, 2026-06-28. **Not adopted by any standards body.** Open questions
(name, governance, partition-key mapping, streaming, `percent_used` in headers)
are listed in [Appendix B of the spec](./spec.md#appendix-b--open-questions).

Governance is undecided: standalone spec, a foundation (e.g. Linux Foundation
AI&Data), or an extension of the IETF httpapi work are all on the table. See
[CONTRIBUTING.md](./CONTRIBUTING.md) for how to comment or propose changes in the
meantime.

## License

MIT (see [LICENSE](./LICENSE)). The spec text is freely reproducible under those
terms. (An Apache 2.0 option with an explicit patent grant for implementers is
under consideration — feedback welcome.)
