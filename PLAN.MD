# x402-js Deno Migration Plan

## Purpose
Design a neutral roadmap for evolving `x402-js` into a Deno-first toolkit that complements the broader x402 ecosystem, implements a facilitator service, and exposes tRPC and WebSocket interfaces for payment-aware applications.

## Context Snapshot
- The x402 protocol (see `x402/specs/x402-specification.md`) defines HTTP-native payment flows using the `402 Payment Required` status, facilitator verify/settle endpoints, and scheme-specific payloads.
- `x402-js` is currently a minimal Bun starter (`index.ts`) with no facilitation or transport layers; surrounding repos provide richer references in Rust (`x402-rs/src`) and TypeScript packages (`x402/typescript/packages/x402`).
- The whitepaper (`x402-js/x402-whitepaper.md`) and README emphasise agent-native pay-per-use flows, the `X-PAYMENT` / `X-PAYMENT-RESPONSE` handshake, and the facilitator’s stateless verification + settlement role backed by EIP-712 signed payloads.
- Deno 2+ offers native TypeScript, WebSocket, fetch, npm compatibility, and deploy targets that align with the protocol’s low-footprint, API-first goals.

## Target Capabilities
- Deno-based workspace and developer tooling (fmt, lint, tests, tasks) that replaces the Bun bootstrap while staying TypeScript-native.
- Facilitator HTTP service that mirrors the spec’s `/verify` and `/settle` semantics, with configurable network adapters (EVM, SVM) and adherence to protocol types plus the whitepaper’s canonical 402 exchange.
- tRPC router that provides typed client access to facilitator and paywall utilities (quoting, capability discovery, delegated payments) for browser, server, and agent clients operating with machine-first payment flows.
- WebSocket channel that streams payment lifecycle events (verification status, settlement receipts, timeout alerts) to interactive clients and agents.
- Observability, testing, and deployment story compatible with Deno Deploy or self-hosted environments, including compatibility validation against existing SDKs.

## Architecture & Design Notes
### Deno Workspace & Tooling
- Define `deno.jsonc` with unstable APIs as needed (WebSocket server, npm resolution) and task aliases (`deno task dev`, `deno task test`).
- Adopt standard library modules (`std/log`, `std/http`, `std/collections`) for portability; avoid Node-specific globals so the project stays runtime-neutral.
- Use import maps to reference shared protocol modules (e.g. mirror structures from `x402/typescript/packages/x402/src`).
- Provide ESLint-equivalent checks via `deno lint` and formatting via `deno fmt` to maintain consistency with other x402 repos.

### Facilitator Service
- Implement REST handlers (`/verify`, `/settle`, `/supported`) aligning with `x402/specs/x402-specification.md` response contracts and the whitepaper’s `X-PAYMENT` / `X-PAYMENT-SIGNATURE` guidance.
- Create a modular settlement pipeline: input validation → scheme-specific verifier (exact-evm, exact-svm) → network client → settlement result aggregator.
- Validate canonical fields (`paymentId`, `nonce`, `expiresAt`, `maxAmountRequired`) and enforce EIP-712 signature requirements surfaced in the whitepaper.
- Abstract chain clients via interfaces so additional schemes/networks (usage-based, future tokens) can plug in without refactoring the transport layer.
- Ensure idempotency and replay protection consistent with the spec, logging every request with correlation IDs for auditability.

### tRPC Gateway
- Host `@trpc/server@next` via npm compatibility; expose routers for payment requirements discovery, facilitator management, health, and quoting utilities.
- Generate type-safe clients for browsers (ESM) and server agents (Node, Deno) while keeping domain types centralised in shared modules.
- Bridge tRPC procedures to facilitator logic, enforcing auth scopes (admin vs public) and rate limiting via Deno middleware patterns.
- Document integration recipes for consuming projects (align with `x402/examples/typescript/fullstack/browser-wallet-example`).

### WebSocket Event Stream
- Back events with a lightweight pub/sub (in-memory broker initially; design extension point for Redis or Durable Objects).
- Emit structured payloads (`paymentId`, `stage`, `timestamp`, `payload`) that clients can reconcile with HTTP responses and tRPC queries.
- Provide lifecycle hooks so facilitator actions (verify success/failure, settlement submitted/confirmed) automatically publish updates.
- Support reconnect and replay semantics (e.g. last-seen cursor) to keep AI agents and dashboards in sync.

### Data & Configuration Management
- Centralise configuration via environment bindings exposed through `Deno.env`, with schema validation (e.g. `valibot` or `zod`) to mirror facilitator env expectations in `x402-rs`.
- Securely manage secrets (signer keys, RPC URLs) and support swapping to managed secrets stores in deployment environments.
- Persist optional state (payment logs, cached proofs) via pluggable storage adapters; offer memory default with hooks for Postgres/Durable KV.

## Workstreams & Milestones
1. **Foundation & Tooling**
   - Establish `deno.jsonc`, import maps, and task scripts; remove Bun-specific scaffolding after parity checks.
   - Configure linting, formatting, VS Code settings, and CI scripts aligned with Deno tooling.
   - Draft contributor guide covering prerequisites and dev flows (install Deno, run dev server, test suites).
2. **Protocol Types & Shared Modules**
   - Port or re-export core types from `x402/typescript/packages/x402/src/types` into runtime-agnostic modules consumable by Deno and npm clients.
   - Implement schema validators that stay in sync with spec updates; add snapshot tests tied to the canonical JSON examples in `specs/`.
   - Provide serialization helpers for `X-PAYMENT` and `X-PAYMENT-RESPONSE` headers used across transports.
3. **Facilitator HTTP API**
   - Scaffold Deno HTTP server (native `Deno.serve()` or `std/http`) with route modules and middleware (logging, timing, error mapping).
   - Implement `/verify` and `/settle` handlers with end-to-end unit tests comparing outputs to the Rust facilitator for identical payloads, ensuring the canonical `X-PAYMENT` handshake is preserved.
   - Ensure responses attach `X-PAYMENT-RESPONSE` metadata and map facilitator errors to machine-consumable codes aligned with the whitepaper.
   - Expose readiness/health endpoints, include OpenAPI or JSON schema docs for operations teams.
4. **Blockchain Connectors**
   - Implement EVM connector using `viem` via npm compatibility (signing, RPC calls) and provide Solana support using Deno-compatible SDKs (e.g. `@solana/web3.js` via npm or native bindings).
   - Create mock adapters for offline testing and CI to avoid live RPC dependencies.
   - Document how to extend connectors for upcoming roadmap items (usage-based schemes, additional tokens).
5. **tRPC Layer**
   - Model routers for facilitator admin (supported networks, signer status) and public access (quote, status lookup, paywall metadata).
   - Generate client packages (Deno module and npm bundler) and publish via workspace exports.
   - Integrate authentication (API keys, signed tokens) aligned with facilitator deployment requirements.
6. **WebSocket & Eventing**
   - Implement WebSocket server wiring into facilitator lifecycle; design event payload contracts and versioning.
   - Provide client helpers (subscribe, ack, resume) and example dashboards demonstrating live settlement tracking.
   - Evaluate scaling paths (sharded hubs, distributed pub/sub) for later milestones.
7. **Quality, Observability & Ops**
   - Add tracing/logging (`std/log`, OpenTelemetry exporters) and metrics endpoints for Prometheus.
   - Write integration tests that simulate full client→facilitator→chain flow using fixtures from `x402/e2e`.
   - Prepare deployment manifests for Deno Deploy, container-based hosting, and CI pipelines (lint, test, fmt, type-check).

## Testing Strategy
- Unit tests for schema validation, signature verification, and adapter boundaries using Deno’s built-in `testing` module.
- Integration suites that replay canonical flows from `x402/e2e/src/discovery.ts` and `x402/examples/typescript` with mocked RPC responses.
- Compatibility tests against `x402-rs` facilitator endpoints to ensure cross-language parity (responses, error codes, timing expectations).
- Load and soak tests (e.g. k6 via `deno run --allow-net npm:k6`) to validate WebSocket throughput and facilitator concurrency.

## Integration Points
- Reference protocol truth in `x402/specs/x402-specification.md` and update plan alongside spec changes.
- Align chain logic with Rust implementation cues in `x402-rs/src/facilitator.rs` and accompanying docs.
- Cross-check facilitator and client flows against `x402-js/x402-whitepaper.md` to keep handshake semantics and business narratives aligned.
- Mirror TypeScript client ergonomics from `x402/typescript/packages/x402` and the browser wallet example at `x402/examples/typescript/fullstack/browser-wallet-example`.
- Capture learnings from existing facilitators (`x402-rs`, `x402-rs-c`, `x402-rs-g`) to inform performance and security baselines.

## Open Questions & Risks
- Assess availability and performance of Deno-compatible crypto/RPC libraries for Solana and future chains (may require FFI or self-hosted WASM builds).
- Determine how to share protocol type definitions between Deno and npm packages without duplicating code or breaking consumers.
- Evaluate deployment platform constraints (Deno Deploy limits, cold starts) versus long-running settlement workflows.
- Plan for roadmap features (usage-based schemes, facilitator router) so the architecture can extend without major rewrites.

## Near-Term Actions
1. Prototype `deno.jsonc` + basic HTTP server that serves a stub `/verify` to validate tooling assumptions.
2. Draft ADR covering facilitator responsibilities, module boundaries, and how tRPC/WebSocket layers attach to the core service.
3. Schedule alignment review with maintainers of `x402/typescript` and `x402-rs` to confirm shared type strategy and settlement parity expectations.
