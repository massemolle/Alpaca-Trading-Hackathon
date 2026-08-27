# Alpaca AI Trading Agents Hackathon — Plan & Decision Log (v2)

Source of truth for architecture and scientific approach. v2 incorporates an external evidence review (2026-08-27) that corrected several overclaims and added engineering constraints. Update when a decision changes; note why.

## Hackathon facts

- Aug 28 → Sep 4 2026, deadline Sep 4 15:00 UTC (11:00 ET, mid-session). [Page](https://lablab.ai/ai-hackathons/alpaca-ai-trading-agents-hackathon)
- Rules as understood: Alpaca Trading API + MCP server or CLI required; **options trading mandatory**; final run on a **fresh dedicated paper account**; paper trading only. ⚠ Not every rule independently verified on the public page — keep an exact link or Discord quotation for each rule before relying on it.
- Judging: P&L, technology implementation, creativity/originality, presentation.
- Trading days: Fri 28, Mon 31 → Thu 3, Fri 4 morning. Sat–Sun closed (build/test window).
- Alpaca: stocks/ETFs/options (multi-leg, Level 3 spreads; options enabled by default on paper accounts — **verify actual account fields, don't assume**) + crypto spot 24/7 (no crypto options).

## Core hypothesis (falsifiable)

> Given an identical, risk-filtered candidate menu, can timestamped unstructured context improve option selection over a structured-only selector, without increasing predefined risk?

We do NOT claim "LLM agents produce trading alpha" — the literature does not support that (see D3a). The safety architecture is evidence-backed; the profitability thesis is the experiment. With ~10–15 decision cycles this is an **exploratory case study**, not proof.

## D0 — Feasibility spike (BLOCKING, before full build)

`scripts/spike_feasibility.py` must pass before scaffolded modules get implementations:

1. Read paper account; record actual options approval fields.
2. Fetch an option chain with quote timestamps, IV, Greeks; record feed type + quote age.
3. Submit and cancel one two-leg paper order (REST path). Separately, on the first market session, test multi-leg through the actual MCP client (known open issue: multi-leg array transmission failing in at least one Claude MCP client, Jul 2026).
4. Reconcile broker positions, orders, activities/fills.
5. Record every raw response as a committed test fixture (`fixtures/broker_responses/`).

Status: **blocked on credentials** (local env vars only; `.env.example` provided; never pasted into chat).

## D1 — Design B: "code generates, LLM selects" — with TWO gates (DECIDED, revised)

```
generate candidates (code) → eligibility gate (code) → LLM selects/abstains
  → re-fetch broker state + quotes (code) → pre-trade gate (code)
      → valid: submit idempotently → reconcile
      → invalid: abstain + log
```

1. **Perception (code)** — account state, prices, chains, IV, Greeks, news, calendar → typed market packet. Every fact carries provenance (D10).
2. **Candidate generation (code)** — deterministic modules per structure (credit spread, debit spread, collar, straddle), pre-priced: max loss/gain, break-evens, DTE, scenario grid (D9).
3. **Eligibility gate (code)** — hard limits filter the menu before the LLM sees it.
4. **Judgment (LLM)** — selector picks by candidate ID from the menu, sizes within bounds, or abstains. Schema-validated JSON; rationale must cite packet fact IDs.
5. **Pre-trade gate (code)** — AFTER selection: re-fetch account/orders/positions/quotes, recalculate risk on current state, reject or resize if anything changed. The LLM never argues with either gate.
6. **Execution (code)** — idempotent submit (client order ID), full order state machine (D8), reconcile broker response.

## D2 — Roster (REVISED: minimal LLM surface)

**Deterministic modules (no LLM, no personality):** candidate generators per option structure; both risk gates; scheduler; monitor; reconciler; attribution.

**LLM roles (3 only):**
- **Analyst/selector** — packet + retrieved memories → regime + vol view → menu selection or abstention.
- **Independent critic** — sees packet + chosen candidate **without the selector's rationale** (reduces anchoring); outputs strongest objections; disposition logged. Run critic-on/off as an ablation — its value is unproven.
- **Evening reflector** — learns from **process errors only** (execution failures, stale data, invalid assumptions), never infers new strategy from a few trades.

**Capital allocation:** **fixed risk budgets per sleeve, set before the run.** No performance-based reallocation on 5-day returns (that's noise — our own principle). Contest mechanism, if kept, is shadow-only or tiny capped changes; we do not claim short-term P&L reveals sleeve superiority.

Explicitly NOT building: fine-tuned models, full backtesting engine, >3 sleeves, LLM strategist "agents".

## D3a — What the literature supports (corrected verdicts, v2)

Survey context: agentic-trading research is immature — of 19 primary empirical studies, 2 had extractable time-consistent splits, 1 an explicit transaction-cost model, 17 not peer-reviewed. **No dependable consensus that LLM agents produce alpha.**

| Claim | Verdict | Our use |
|---|---|---|
| Bull/bear debate beats single opinion (TradingAgents) | Overstated — no equivalent single-agent ablation | Keep critic, but treat as ablation, blind to rationale |
| Layered memory beneficial (FinMem) | Plausible, narrow (mostly TSLA ablation) | Light memory; no "small+memory beats large" claim |
| Capital flows to winning sleeves (ContestTrade) | Unsupported at 5-day horizon (6-mo A-share backtest) | Fixed budgets; contest shadow-only |
| Dual-level risk control (FinCon) | Inspiration, not replication (CVaR alerts + training-time prompt optimization) | Code gates + process-only reflector |
| Pre-digested facts > raw series (Agent Trading Arena) | Shows charts > plain-text series; doesn't test fact packets | Keep as engineering choice, cite precisely |
| Constrained action space (constrained-agent paper) | Supports auditability, not proven performance | Keep menu/DSL for auditability |
| Explicit abstention (AgentAbstain) | Necessary, NOT solved by prompting — best agent 59.5% correct on act/abstain | **Code enforces** abstention on stale data, tool failure, inconsistent state |
| Broker as sole state truth (TradeTrap) | Strongly supported (phantom portfolios) | Re-fetch every cycle; LLM memory ≠ fact |
| Attribution + leakage control (KTD-Fin, Profit Mirage) | Strongly supported | Shadow benchmarks, ablation, leakage-aware replay |
| Critic prevents rubber-stamping (MAST) | Sensible, unvalidated as trading intervention | Blind critic + on/off ablation |

## D3 — Failure modes → mitigations

| Failure | Mitigation |
|---|---|
| State hallucination / phantom positions | Broker API sole source of truth; re-fetch each cycle |
| Hallucinated numbers propagate | All numbers from tools; rationale must cite fact IDs; no un-sourced numbers |
| Temporal errors | DTE, expiries, market hours, event-before-expiry computed in code |
| Overconfidence / action bias | Abstention enforced in code, not just prompted; "no trade" logged as first-class |
| Rubber-stamp validation | Blind critic; every agent justified; MAST-informed |
| Returns noise vs systematic failure | Risk-first: chaos tests, pre-mortem, guards over returns-chasing |
| Training-data leakage | Live week is clean; replays = plumbing tests on recent obscure windows only |
| Prompt injection via news | News is untrusted input (D10): structural separation, claim extraction, injection chaos tests, news tools never get execution permissions or risk-config influence |

## D4 — Cadence & tokens

- Every few min, zero LLM: code monitor — stops, fills, bound breaches, **assignment/exercise polling** (don't rely on websockets alone).
- Every 30–60 min: one cheap small-model "material change? yes/no" call; yes → escalate.
- 2–3×/day full pipeline: open, midday, ~1h before close.
- Budget: measure per-cycle cost after spike, then set tiers.

## D5 — Build & test around the closed market

- Injectable clock from line 1; replay harness on recorded/historical data (shadow mode); dry-run flag (log orders, don't place).
- Replay = plumbing/behavior test only, never performance estimate (leakage).
- Crypto weekend sleeve: **optional** — tests generic order plumbing only, NOT the critical multi-leg options path.
- Chaos tests: stale quote, timeout, malformed chain, unexpected position, prompt-injection payloads → degrade safely (abstain + alert).
- Accounts: dev account for testing; official fresh account started by Mon 31.

## D6 — Team & system shape

- Solo (Guillaume). Cut criteria (D11) binding.
- `backend/` Python modular monolith (domain / application / ports / adapters — see repo tree); `frontend/` read-only dashboard.
- **Admin controls** (authenticated endpoint or local CLI, NOT public dashboard): pause decisions, cancel open orders, flatten positions, disable sleeve, switch to dry-run, **global kill switch** on stale/corrupted state. Kill switch = operational maturity, not weakened autonomy.
- Universe: start SPY/QQQ; single names only if event sleeve justifies.

## D7 — Alpaca engineering facts (from review; verify in spike)

- **Free options feed is indicative**: delayed trades, modified quotes; OPRA needs paid plan. Every candidate carries feed type + quote age; stale/indicative affects eligibility.
- **No historical IV/Greeks endpoints** — snapshots only. "IV rank" requires storing our own snapshots over time, another source, or computing historical IV ourselves. Until then: don't cite IV rank as a fact.
- **MCP multi-leg open issue** (Jul 2026): array transmission failing in ≥1 Claude MCP client though REST worked. Test our exact client on day 1.
- **No equity legs in MLeg orders** → collar is non-atomic (stock + option legs separately): handle leg imbalance.
- **Paper trading omits** market impact, queue position, latency slippage, price improvement, fees → contest outcome, not scientific evidence.
- **Forced liquidation deadline** before Sep 4 15:00 UTC; avoid same-day-expiry / pin / assignment exposure near the end.

## D8 — Order state machine & idempotency

States: proposed → risk-approved → submitted → acknowledged → partially-filled → filled | cancel-pending → cancelled | rejected | replaced | **reconciliation-required**.
Every submission has a client order ID. On timeout: **never blindly retry — query Alpaca first** to learn whether the original order exists. Options lifecycle handled explicitly: expiration/pin risk, early assignment, exercise, ex-dividend for short calls, delayed paper activity reporting, multi-leg close semantics, partial fills / temporary leg imbalance, no stop orders on some multi-leg structures, deadline mid-session.

## D9 — Pre-trade gate contents & scenario risk

Final gate recalculates: buying power; current positions + open orders; quote freshness; candidate price + max loss; portfolio Greeks; concentration; duplicate exposure; data-feed quality; time remaining before deadline/expiry.
Greeks are local approximations — also evaluate a **scenario grid** per candidate: underlying −5/−3/−1/+1/+3/+5%; IV −10/−5/0/+5/+10 vol points; time now/+1d/near-expiry; correlated SPY/QQQ moves. Record **worst scenario loss** alongside theoretical max loss.

## D10 — Data provenance & security

Every packet fact: `{fact_id, value, as_of, source, feed, quality, derivation}`. LLM rationales cite fact IDs, never repeat unsupported numbers.
News/webpages/MCP responses are untrusted: structural separation of instructions from content; extract claims/timestamps/entities/URLs before the LLM sees them; never concatenate raw pages into prompts; injection examples in chaos tests; news tools can never acquire execution permissions or alter risk config.

## D11 — Cut criteria (solo survival)

- Multi-leg execution not reliable after first market session → simplify structures.
- Event data not reliable by Mon 31 → cut the event sleeve.
- Dashboard not reading real persisted decisions by Tue 1 → cut visual embellishments.
- No new agents after Wed 2.
- Thu 3 = stabilization + presentation only.

## Science / evaluation

- **Verifiable decision record** (not "reasoning chain" claims): packet + menu hashes; fact IDs + provenance; model/prompt/schema versions; chosen + rejected candidates; critic objections + disposition; gate inputs/results; broker request/response/fills/reconciliation; subsequent outcome. Append-only.
- **Shadow ablation on every frozen menu** (pre-registered rules, horizon, pricing assumptions, risk budget):

| Policy | Purpose |
|---|---|
| Deterministic structured-only rule | Main no-LLM baseline |
| LLM without news/text context | Value of structured LLM reasoning |
| LLM with unstructured context | Core hypothesis |
| LLM + critic | Tests the critic |
| Random eligible candidate, matched trade rate | Sanity baseline |

- Metrics: risk-normalized P&L, drawdown, turnover, abstention rate, execution quality. Framing: exploratory case study.
- **SPY = synthetic shadow benchmark** (not capital-consuming). Options attribution additionally reports delta exposure, theta/vega changes, slippage where possible.
- `PREMORTEM.md`: each imagined failure → a guard or a test.

## Open questions

- [ ] Submission format — Guillaume asking lablab Discord / community@lablab.ai; capture exact quotes for each rule
- [ ] Spike results (D0) — blocked on local credentials
- [ ] MCP multi-leg path works in our client? (day-1 test)
- [ ] IV history source decision (own snapshots vs skip IV-rank facts)
- [ ] Earnings calendar Aug 28–Sep 4 → event sleeve go/no-go
- [ ] LLM tiers + daily token budget (after spike cost measurement)

## Key references

[Agentic Trading survey](https://arxiv.org/html/2605.19337v1) · [TradingAgents](https://arxiv.org/abs/2412.20138) · [FinMem](https://suchow.io/assets/docs/yu2024finmem.pdf) · [ContestTrade](https://arxiv.org/pdf/2508.00554) · [FinCon] · [KTD-Fin](https://arxiv.org/abs/2605.28359) · [TradeTrap](https://arxiv.org/html/2512.02261v1) · [Standard Benchmarks Fail](https://arxiv.org/abs/2502.15865) · [MAST](https://arxiv.org/pdf/2503.13657) · [Profit Mirage](https://arxiv.org/pdf/2510.07920) · [Constrained LLM agents](https://arxiv.org/html/2604.26747v1) · [Agent Trading Arena](https://arxiv.org/pdf/2502.17967) · [AgentAbstain] · [Alpaca MCP server](https://github.com/alpacahq/alpaca-mcp-server) · [Alpaca options docs](https://docs.alpaca.markets/docs/options-trading) · [Alpaca data plans](https://alpaca.markets/data)
