# Proposed structure for the team repo

Guiding rule: **do not reorganize a running trader mid-contest.** Alex's code is live-tested against the real hackathon account; moving his files or renaming his imports buys cleanliness and risks breakage during the judged week. The new repo = Alex's tree, untouched, plus our layers *around* it.

```
/
├── README.md                  # merged — draft in README_DRAFT.md
├── PLAN.md                    # team decision log (from massemolle repo, v3)
├── PREMORTEM.md               # failure checklist -> guards (from massemolle repo)
├── ONE_PAGER.md               # Alex's submission write-up (his repo, kept)
├── .env.example               # Alex's (already covers Alpaca/LLM/Supabase)
│
│  # ---- Alex's trading core: EXACTLY his current flat layout, unchanged ----
├── bot.py                     # main cycle
├── spread_builder.py / black_scholes.py / risk_gate.py / llm_reasoner.py
├── executor_mcp.py / mcp_client.py / alpaca_client.py / db.py / config.py
├── screening/  signals/       # vendored, unmodified
├── smoke_test.py / run_options_cron.sh / backtest_optimize.py / verify_backtest.py
├── spread_monitor.py / ablation_report.py
├── dashboard/                 # Alex's Next.js + Telegram Mini App, as-is
│
│  # ---- Guillaume's additions: NEW files alongside, no edits to the above
│  #      except one call-site each in bot.py ----
├── pretrade_gate.py           # NEW  re-fetch account/quotes AFTER LLM selection,
│                              #      re-check risk on current state, reject/resize (ADR: two gates)
├── attribution.py             # NEW  synthetic SPY shadow benchmark; daily P&L decomposition
├── ablation_pnl.py            # NEW  extends ablation_report: counterfactual P&L of shadow picks
│                              #      + random-eligible baseline (matched trade rate)
│
├── tests/
│   ├── unit/                  # risk_gate, pretrade_gate, spread math
│   └── chaos/                 # NEW  stale quote, MCP timeout, malformed result,
│                              #      error-shaped success, injection payload in signal text
│
└── docs/
    ├── science/               # pre-registered ablation rules, evaluation protocol
    └── team-merge/            # this folder (delete after migration)
```

Why each addition earns its place (evidence in PLAN.md):
- **pretrade_gate.py** — Alex's flow is gate → LLM → execute; minutes pass between gate and submit, and state can change (his own 2026-08-27 phantom-position incident is the adjacent failure class). One extra check, biggest robustness story in the demo.
- **ablation_pnl.py** — agreement counts ("LLM vs shadow picked differently 12 times") become dollar attribution ("LLM selection added/cost $X vs the mechanical rule") — the judging chart.
- **attribution.py** — answers "skill or rising market?" with a synthetic buy-SPY benchmark; no capital consumed.
- **tests/chaos/** — the failures Alex fixed reactively, hunted proactively; PREMORTEM.md items become executable checks.
