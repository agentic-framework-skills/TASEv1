# TASEv1

**AUTONOMOUS TC39 API SYNTHESIS ENGINE** — an agent-agnostic skill that turns a single sentence
(`WHAT <sentence>`) into a complete, deployable **serverless API** whose entire request pipeline is
built from **TC39 Stage 3 method decorators**: handlers hold pure business logic, while CORS,
response formatting, client injection, authentication, rate limiting, payload validation, routing,
and OpenAPI documentation are declarative, stackable contracts.

It also ships **`AUDIT`** and **`REFACTOR`** commands, so existing APIs (Express/Hono handlers,
NestJS legacy, hand-rolled fetch handlers) can be measured and migrated onto the pattern
incrementally — characterization tests first, endpoint-by-endpoint, parity proven at every step.

The skill is a self-contained system prompt in [`TASEv1/SKILL.md`](TASEv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe the API with **`WHAT <sentence>`**. The skill validates it against the selected
   runtime's decorator toolchain (probed live, never assumed) and asks up to three clarifying
   questions if needed.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | API fully specified and delivered: canonical decorator pipeline, OpenAPI generated from metadata, tests green, exact toolchain pins, GitHub delivery, green deploy CI. |
| `BURNOUT-000: DECORATOR_RUNTIME_UNSUPPORTED` | No toolchain path makes standard decorators + metadata work on the target runtime, a refactor cannot reach parity, or an incompatibility remains after three Lean pivots. |

   Burnout reason codes: `TOOLCHAIN_UNSUPPORTED`, `PIPELINE_INCOHERENT`, `REFACTOR_DRIFT`.

3. For existing APIs: **`AUDIT [scope]`** reports pipeline/security/metadata/parity findings, and
   **`REFACTOR [scope]`** migrates endpoints one at a time behind characterization tests.

Because the skill usually runs without a persistent disk, it writes the resulting codebase
**directly to a GitHub repository via the GitHub API**, then a CI run deploys it to the
**user-declared runtime** (Cloudflare Workers is the suggested default; Lambda, Deno, Node,
Supabase Edge Functions, and probe-accepted unlisted runtimes are equally valid) and watches
the result back to you.

---

## The decorator pipeline

Declaration order *is* execution order (evaluation is bottom-to-top, wrapping top-to-bottom):

| Order | Decorators | Job |
|---|---|---|
| 1 (outermost) | `@Cors`, `@Response` | Preflight + content-type normalization on every path |
| 2 | `@DBClient`, `@APIExternalConnectorClient` | Lazy client injection into `ctx.clients` |
| 3 | `@Auth`, `@RateLimit` | Identity verification, then quota |
| 4 (innermost) | `@Route` / `@OpenAPIDescriptor`, `@RequestPayload` | Routing + OpenAPI metadata; AJV validation before logic |

```ts
export class RequestController {
  @Cors({ origins: ['https://app.example.com'] })
  @Response({ format: 'json' })
  @DBClient()
  @Auth({ role: ['admin', 'mentor'], layer: 'app' })
  @RateLimit({ kind: 'user', endpoint: 'my-endpoint', maxCalls: 60 })
  @RequestPayload({ schema: 'my-endpoint', transport: 'json' })
  @OpenAPIDescriptor({ summary: 'Handle endpoint request', tags: ['requests'] })
  async handle(ctx: RequestContext): Promise<Response> {
    // pure business logic only — all plumbing is in the decorators above
  }
}
```

Key contracts the skill enforces:

- **Custom rules are first-class** — projects can add their own precondition decorators (e.g.
  `@RequiresPayment({ signal: 'payment.completed', onPending: 'defer' })` on an appointment
  endpoint) under the §4.4 extension protocol: declared pipeline group (after Auth + client
  injection, before rate limit/payload), recorded OpenAPI metadata, four-outcome taxonomy
  (`pass` / `pending` → `428` or `202`+deferred blocked event / `rejected` → `409` / `error` →
  retryable `503`-class), and mandatory mock-context tests per outcome. Rules never poll
  in-request; deferral hands off to an event-engine dependency edge.

- **Standard TC39 semantics** — TypeScript 5+ with `experimentalDecorators` off, no
  `reflect-metadata`, no parameter decorators; `Symbol.metadata` drives the doc registry.
- **Probe before promises** — at `INIT` the skill compiles and runs a probe controller on the
  exact `@latest` toolchain for the chosen runtime before scaffolding anything.
- **Single source of truth** — routes, auth, quotas, and schemas are read from decorator metadata
  to generate the OpenAPI spec; CI fails on drift.
- **Runtime is yours to declare** — the skill suggests a catalog (Workers, Lambda, Deno, Node,
  Supabase Edge Functions) but accepts **any** runtime you name, including unlisted ones: the
  target is recorded as an ADR with its event mapping and budget envelope, and gated by the same
  compile-and-run probe. Decorators and controllers never change when the target does.
- **Fail closed, one envelope** — every rejection uses `{ error, code, details? }` (`401/403/404/405/422/429`).
- **Production-grade stores** — rate limiting uses KV/Durable Objects/Redis in production (in-memory is dev-only); schemas load through a static registry that bundlers can include.

### REFACTOR for existing APIs

`REFACTOR` never big-bangs: inventory → characterize current behavior with golden tests → plan the
per-endpoint decorator stacks → migrate one endpoint per reversible change → prove parity
(statuses, envelope, headers, auth boundaries, quotas) → regenerate OpenAPI and compare. It also
states adoption fitness honestly (2–3 tiny endpoints or a throwaway prototype: skip the pattern).

---

## Architecture diagram

```text
 HTTP Request ─▶ entrypoint adapter (declared runtime)
        │
        ▼  decorator pipeline (declaration order = execution order)
 ┌──────────────────────────────────────────────────────────────┐
 │ 1 @Cors @Response ─▶ 2 @Clients (lazy DI) ─▶                 │
 │ 3 @Auth ─▶ custom rule decorators ─▶ @RateLimit ─▶          │
 │ 4 @RequestPayload (AJV) ─▶ handler (pure business logic)     │
 │        ▲ metadata (Symbol.metadata) feeds OpenAPI generator  │
 └──────────────────────────────────────────────────────────────┘
        │
        ▼
 Unified envelope { error, code, details? } · 202+deferred event
 when a custom rule's prerequisite is pending (async bridge)
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- Git transport over SSH (or HTTPS via `gh`) plus an authenticated `gh` session with `repo` and
  `workflow` scopes for delivery.
- Local/CI Node.js **>= 22** and npm **>= 10** for the toolchain probe and build chain (`npm ci --legacy-peer-deps`).
- The **declared runtime's** deploy credential/CLI (resolved `@latest` at `INIT`), e.g. a Workers
  token for Cloudflare or project credentials for Supabase — the skill never assumes one platform.
- Outbound HTTPS at `INIT` for the live spec refresh (TC39 proposal, TypeScript handbook/release
  notes, runtime support pages). Without it the run proceeds from the embedded baseline and records
  `SPEC_SOURCE=UNVERIFIED`.

---

## Version policy (latest first)

At `INIT`, the skill resolves `@latest` for `typescript`, `ajv`, the bundler, and the runtime CLI,
records a `SPEC-SNAPSHOT` (URLs, UTC timestamp, HTTP status, SHA-256), and runs the toolchain probe
against that exact set. The delivered `package.json`/`package-lock.json` contain exact pins — never
`@latest`, `^`, or `~` for toolchain packages. If the latest set fails the probe, the skill tries the
next declared toolchain path by ADR, and never silently falls back to legacy experimental decorators.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/TASEv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/TASEv1
# Global / across agents
npx skills add agentic-framework-skills/TASEv1 -g --all
```

### Or load directly

Drop the contents of [`TASEv1/SKILL.md`](TASEv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>     # describe the API (operations, roles, schemas, runtime); questions may follow
INIT                # build the complete serverless API autonomously (STAGE-100 → 700)
AUDIT [scope]       # pipeline|security|metadata|parity — read-only assessment of an existing API
REFACTOR [scope]    # migrate an existing API onto the decorator pattern, endpoint by endpoint
```

Example:

```
WHAT a serverless API for a community garden: plot listings, member reservations,
     admin-only moderation, user rate limits, JSON payloads validated by schema
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or
`BURNOUT-000: DECORATOR_RUNTIME_UNSUPPORTED`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Operations, roles, payloads, runtime target, and the toolchain-probe verdict. |
| `STAGE-200` | 5W2H matrix with the runtime budget envelope and a normative ledger. |
| `STAGE-300` | Vision/mission and API principles as normative requirements. |
| `STAGE-400` | Per-endpoint decorator stacks, metadata registry, OpenAPI plan, authenticator/client/store ports. |
| `STAGE-500` | Bundle/CPU/cold-start hypotheses with numeric thresholds and pivots. |
| `STAGE-600` | Mock-context pipeline simulation: ordering, laziness, metadata golden output. |
| `STAGE-700` | Full codebase delivery: decorators, controllers, schemas, entrypoint, OpenAPI, CI, green deploy. |

For `REFACTOR`, the same stages run in migration mode: inventory → characterization baseline →
per-endpoint plan → incremental migration → parity verification.

---

## When to adopt this pattern

Adopt when you have a growing serverless function catalog, strict RBAC/rate-limit audits,
auto-generated OpenAPI requirements, or multi-runtime portability needs. Skip it for 2–3 tiny
endpoints, throwaway prototypes, or teams already invested in NestJS DI without a migration
mandate — the skill says so plainly instead of forcing the pattern.

---

## Repository layout

```text
TASEv1/              # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> Generated APIs and their CI are written to a **new repository** for your `WHAT` at runtime via
> the GitHub API — they are not stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- TC39 Decorators proposal: <https://tc39.es/proposal-decorators/>
- TypeScript decorators handbook: <https://www.typescriptlang.org/docs/handbook/decorators.html>
- AJV JSON Schema validator: <https://ajv.js.org/>
- AESEv2 (sibling Synthesis Engine): <https://github.com/agentic-framework-skills/AESEv2>
- SPECv1 (RFC 2119 vocabulary): <https://github.com/agentic-framework-skills/SPECv1>
- SECv1 (zero-exposure secrets): <https://github.com/agentic-framework-skills/SECv1>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **TASEv1 skill itself is MIT-licensed**. Generated APIs declare their own licenses in their
repositories (organization default: MIT).
