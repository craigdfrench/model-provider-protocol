# Contributing to MPP

MPP is a **draft** (v0.1) and is not yet adopted by any standards body. At this
stage the most useful contributions are:

## Commenting on the spec

- **Open an issue** for any part of [`spec.md`](./spec.md) that is ambiguous,
  underspecified, or wrong. Quote the section and describe the problem.
- **Open questions** are tracked in
  [Appendix B of the spec](./spec.md#appendix-b--open-questions) — issues that
  advance any of them are especially welcome (governance, naming, partition-key
  mapping, streaming, `percent_used` in headers).

## Proposing changes

- Fork the repo and open a **pull request** against `spec.md`. Keep changes
  focused; explain the motivation and any implementation impact.
- Schema additions are **forward-compatible** by design (consumers ignore
  unknown fields), so additive field proposals are easy to take.
- Breaking changes require a `mpp_version` major bump (see
  [§11 of the spec](./spec.md#11-versioning)) and should be discussed in an
  issue first.

## What's most useful right now

1. **Provider implementers:** try implementing MPP-Static (§6) against a real
  provider and report what doesn't fit. The schemas were drawn from a working
  gateway's registration package, but real providers have quirks.
2. **Gateway/agent authors:** try consuming MPP and report whether the
  surfaces cover your routing/quota decisions.
3. **IETF `draft-ietf-httpapi-ratelimit-headers` readers:** review §8 — MPP
  adopts that draft for the push side, and feedback on the mapping (especially
  partition keys and `percent_used`) helps both.

## Scope

MPP is deliberately **complementary**, not a replacement:

- It does **not** standardize the inference request/response shape
  (OpenAI-compatible's role).
- It does **not** standardize tool/context integration (MCP's role).
- It does **not** standardize model file formats (ONNX/GGUF).

Proposals that expand scope into those areas will be declined; proposals that
deepen provider self-description, quota state, or auth declaration are in scope.

## License

By contributing you agree your contributions are licensed under the project's
[MIT license](./LICENSE).
