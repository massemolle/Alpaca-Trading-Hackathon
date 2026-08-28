# [TEAM NAME] — Alpaca Options Credit-Spread Agent
<!-- Draft README for the team repo. [PLACEHOLDERS] to fill at migration. -->

Submission for lablab.ai's **Alpaca AI Trading Agents Hackathon** (28 Aug – 4 Sep 2026).
Team: Alex ([@Alejdro83]), Guillaume ([@massemolle]), [THIRD TEAMMATE].

An autonomous agent trading **defined-risk credit vertical spreads** on US equities — bull put spreads on bullish setups, bear call spreads on bearish ones — where deterministic code generates and risk-filters every candidate, and the LLM's only authority is to select among survivors, size within budget, or abstain.

**Live dashboard**: [URL] (also a Telegram Mini App).

## Design in one diagram

```mermaid
flowchart TD
    A[Screen & signal<br/><i>vendored from a system with 400+ live paper cycles</i>] --> B[Build spread candidates via Alpaca MCP<br/><i>self-computed BS delta — free feed has no Greeks</i>]
    B --> C[Risk gate #1 — code<br/><i>daily-loss breaker · concurrent cap · max-loss % · DTE · concentration</i>]
    C --> D[LLM selects / abstains<br/><i>shadow mechanical selector logged in parallel</i>]
    D --> E[Pre-trade gate #2 — code<br/><i>re-fetch account & quotes, re-check on current state</i>]
    E -->|valid| F[Atomic multi-leg order via MCP<br/><i>client order IDs, fail-loud error handling</i>]
    E -->|invalid| G[Abstain + journal]
    F --> H[Journal, Supabase, dashboard<br/><i>+ force-close before expiry & contest end</i>]
```

## What makes it more than a bot

- **Verified against reality, not docs** — every MCP field shape, the missing-Greeks limitation, and a real phantom-position incident were found and fixed against the live hackathon account; the git history is the evidence trail.
- **Two code gates bracket the LLM** — it never sees a candidate that failed risk checks, and its selection is re-validated against *current* broker state before any order.
- **The LLM's value is measured, not assumed** — every cycle logs the LLM's picks *and* a mechanical shadow selector *and* a random-eligible baseline on the same candidates; the dashboard shows the counterfactual P&L of each policy. If the LLM adds nothing, our own dashboard says so.
- **Attribution** — daily P&L decomposed against a synthetic buy-SPY benchmark: skill vs market.
- **Failure-mode-driven** — [PREMORTEM.md](PREMORTEM.md) maps imagined failures to guards and chaos tests; [PLAN.md](PLAN.md) logs every decision with its evidence, including the directions we rejected (arbitrage, illiquid options, general agent frameworks) and why.

## Honest scope notes
<!-- Keep Alex's full "Honest scope notes" + "Parameter optimization pass" sections verbatim here — they are the credibility core. -->
[PORT FROM ALEX'S README]

## Running it
[PORT FROM ALEX'S README — venv, .env, smoke_test.py, bot.py, cron]

## Results
[FILLED AT SUBMISSION: equity curve, ablation table, attribution chart, video link]
