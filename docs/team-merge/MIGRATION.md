# Migration checklist — old repos → team repo

Order matters. The agent may already be trading on Alex's cron: never leave it pointing at a deleted repo.

1. **Alex pushes his local changes** — his GitHub is behind his machine (checked 2026-08-28); the merge plan is stale until his latest plan/code are visible.
2. **Create the team repo** (owner: team choice; name TBD). Check the hackathon's submission rules first: public vs private at judging, required files (one-pager? video link?). Capture the exact rule quote in PLAN.md.
3. **Import Alex's repo WITH full history** (`git push` of his existing branch, not a copy-paste of files). His commit history — real bugs found, honest reverts — is *evidence* for the technology-judging criterion. A squashed import throws that away.
4. **Layer the docs on top** (one commit): PLAN.md (v3), PREMORTEM.md, docs/science/, merged README per README_DRAFT.md.
5. **Land Guillaume's additions as separate PRs** so Alex reviews what touches his call sites: `pretrade_gate.py`, `ablation_pnl.py`, `attribution.py`, `tests/`. One PR each, smallest first (pretrade gate).
6. **Repoint the scheduler**: Alex's Hermes cron clones/pulls the new repo; run `smoke_test.py` from the new checkout; watch one full paper cycle succeed end-to-end.
7. **Only after step 6 succeeds**: archive (preferred over delete — keeps history reachable) `massemolle/Alpaca-Trading-Hackathon` and Alex's `alpaca-options-agent`, or delete if the team insists. Never before the new checkout has traded one clean cycle.
8. `.env` files move by hand on each machine — they were never in git and must never be.

Division of work after migration (proposal):
- **Alex**: trading core ownership, cron/ops, dashboard.
- **Guillaume**: pretrade gate, ablation/attribution science layer, chaos tests, PLAN/PREMORTEM upkeep.
- **Third teammate**: (role TBD — presentation/video? dashboard polish? universe research?)
- **Team decisions pending**: universe (add SPY/QQQ — argued from Alex's own delta-proxy error data on low-priced names), reasoner model A/B in shadow journal, who records the demo video.
