# Alpaca AI Trading Agents Hackathon — Options Trader Agent

Autonomous options-trading agent for the [Alpaca AI Trading Agents Hackathon](https://lablab.ai/ai-hackathons/alpaca-ai-trading-agents-hackathon) (Aug 28 – Sep 4 2026, paper trading only).

**Core design — "code generates, LLM selects":** deterministic code scans option chains, builds pre-priced candidate structures, and risk-filters them; the LLM's only job is to pick from that menu (or abstain) given market context. Two code-level risk gates bracket the LLM — it never argues with either.

**Core hypothesis (falsifiable):** given an identical, risk-filtered menu, can timestamped unstructured context improve option selection over a structured-only selector, without increasing predefined risk?

All decisions and their evidence base live in [PLAN.md](PLAN.md). Imagined failures and their guards live in [PREMORTEM.md](PREMORTEM.md).

## Decision pipeline

```mermaid
flowchart TD
    A[Generate candidates<br/><i>deterministic, pre-priced</i>] --> B[Eligibility gate<br/><i>code: hard limits</i>]
    B --> C[LLM selects by candidate ID<br/><i>or abstains — schema-validated</i>]
    C --> D[Re-fetch broker state + quotes<br/><i>broker = sole source of truth</i>]
    D --> E[Pre-trade gate<br/><i>code: recalc risk on current state</i>]
    E -->|valid| F[Submit idempotently<br/><i>client order ID</i>]
    E -->|invalid| G[Abstain + log]
    F --> H[Reconcile fills / positions]
```

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> RiskApproved: pre-trade gate passes
    Proposed --> Abstained: gate rejects
    RiskApproved --> Submitted: client order ID
    Submitted --> Acknowledged
    Submitted --> ReconciliationRequired: timeout — query broker,<br/>never blind-retry
    Acknowledged --> PartiallyFilled
    Acknowledged --> Filled
    Acknowledged --> CancelPending: cancel requested
    Acknowledged --> Rejected
    Acknowledged --> Replaced
    PartiallyFilled --> Filled
    PartiallyFilled --> CancelPending
    CancelPending --> Cancelled
    CancelPending --> Filled: raced a fill
    ReconciliationRequired --> Acknowledged: order existed
    ReconciliationRequired --> Proposed: order never landed
    Filled --> [*]
    Cancelled --> [*]
    Rejected --> [*]
    Abstained --> [*]
```

## System architecture

```mermaid
flowchart LR
    subgraph external [External]
        ALP[Alpaca paper API<br/>trading + market data]
        NEWS[News sources<br/><i>untrusted input</i>]
        LLMAPI[LLM API]
    end
    subgraph backend [backend/ — modular monolith]
        subgraph adapters [adapters]
            AA[alpaca] ; AN[news] ; AL[llm] ; AP[persistence]
        end
        subgraph app [application]
            P[perception] --> CG[candidate_generation] --> R[risk gates] --> J[judgment] --> X[execution] --> ATT[attribution]
            O[orchestration / workers:<br/>scheduler · monitor · reconciler]
        end
        DOM[domain models<br/>candidates · decisions · orders · portfolio · risk]
        API1[api/public<br/><i>read-only</i>] ; API2[api/admin<br/><i>pause · flatten · kill switch</i>]
    end
    FE[frontend/ dashboard<br/><i>read-only</i>]
    ALP <--> AA ; NEWS --> AN ; LLMAPI <--> AL
    app --> DOM ; API1 --> AP ; FE --> API1
```

Adapters implement `ports/` interfaces (broker, market_data, news, llm, clock, repository); the injectable clock is what makes weekend replay and the regression suite possible.

## Status

Pre-hackathon: **structure and strategy only — no code yet.** Day-1 gate (PLAN.md D0) is a feasibility spike before any feature work: verify the paper account's options level, fetch a chain with IV/Greeks and quote timestamps, submit and cancel one two-leg order, reconcile broker state, and record every raw response as fixtures. Credentials via local env vars only (`cp .env.example .env`, never committed).

## Repository layout

```
docs/            adr/ (decision records) · science/ (hypotheses, evaluation protocol) · runbooks/
backend/src/trading_agent/
  domain/        typed models: candidates, decisions, orders (state machine), portfolio, risk
  application/   pipeline steps: perception → candidate_generation → risk → judgment → execution → attribution
  ports/         interfaces: broker, market_data, news, llm, clock, repository
  adapters/      alpaca, llm, news, persistence implementations
  prompts/       versioned prompts per LLM role (analyst, selector, critic, reflector)
  api/           public/ (judge-facing, read-only) · admin/ (authenticated pause/flatten/kill-switch)
  workers/       scheduler, monitor, reconciler
backend/tests/   unit · contract · integration · replay · chaos
frontend/        read-only dashboard
scripts/         feasibility spike · preflight · replay · emergency-flatten
fixtures/        committed deterministic test inputs (packets, chains, broker responses)
var/             gitignored runtime state (DB, logs, artifacts)
```
