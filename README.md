# Bot Development Team Templates

Template for creating a land development team. Hand each bot its appropriate file, or hand the orchestrator the handbook in `docs/orchestrator-handbook.md` and instruct it to create the team. Data sources are included in `data-sources/open-data-sources.md`; your specific formulas, criteria, budgets, and procedures will need to be given to the bots, along with anything else appropriate for the role you assign.

**Jurisdiction gate — hard stop.** Before any other work, confirm the project state is on the approved-jurisdiction allowlist in `docs/jurisdiction-gate.md`. If it is not listed, or the state cannot be verified from a named source, stop. Do not source, analyze, price, design, entitle, market, or pursue the project, and do not look for a workaround. Log only that the jurisdiction gate stopped the intake and notify the Human Owner.

The allowlist is in `docs/jurisdiction-gate.md` and is part of every template, setup guide, and skill in this repository.

## What is in here

- `templates/small/` — Small local team, 6–8 agents: employee templates and setup guide.
- `templates/regional/` — Regional team, 11–14 agents: employee templates and setup guide.
- `templates/enterprise-national/` — Enterprise / national team, 22 agents and scalable by pod: employee templates and setup guide.
- `skills/` — one generic skill per role, plus the team orchestrator skill. See `skills/README.md`.
- `data-sources/open-data-sources.md` — free, public data sources for screening and coordination, with limits and a source log format.
- `docs/jurisdiction-gate.md` — the approved-jurisdiction allowlist and the hard-stop rule.
- `docs/orchestrator-handbook.md` — how the orchestrator creates and runs the team.

## Setup time

| Team | Standard pace | Fast-track, criteria ready |
|---|---|---|
| Small, 6–8 agents | 5 working days, 1 test project, 30 days to settle | About 1 working day |
| Regional, 11–14 agents | 10 working days, 2 test projects, 30 days to settle, 90-day review | 2–3 working days |
| Enterprise/National, 22 agents | 30 days for the core, 3 test projects, 60 days to settle, 90-day review | About 1 working week for the core |

Creating the agents is the fast part. The standard pace spends its days on fill-ins, per-agent tests, handoff dry runs, and test projects at a part-time operator's pace. Fast-track compresses the calendar when your criteria, budgets, approval rules, and formulas are already written down; it skips none of the checks, and the settle period still runs while the team works supervised. Each setup guide carries both schedules.

## How to use it

1. Pick a team size. Start lean and add an agent only when its work is taking time away from moving the project forward.
2. Fill in the brackets once and use the same answers everywhere. No budgets, schedules, fees, buy criteria, pricing formulas, or company-specific procedures are included. Insert your own where a bracket asks for one.
3. Give the orchestrator the handbook. Give each other bot only its own template or skill, plus the shared rules.
4. Run the test project in the setup guide before live work.

## Guardrails built into every role

- The Human Owner makes final decisions. Agents prepare, draft, check, track, and recommend.
- An AI agent is not a licensed engineer, surveyor, planner, or lawyer, and does not stamp, seal, certify, or approve work that requires one.
- Facts come from named sources, with dates and versions. Unverified is labeled unverified, never filled in with a guess.
- Open data is screening data. It is not a survey, a title opinion, a wetland delineation, or an engineering determination.
- Third-party data keeps its own terms. Attribution and share-alike duties travel with the data.

## License

Copyright 2026 Joe Barlek. Licensed under the Apache License, Version 2.0. See `LICENSE` for the full text. You may use, copy, modify, and distribute these templates, including commercially, under that license.

Third-party data referenced here remains under its own terms. Attribution, share-alike, and use restrictions imposed by a data publisher apply to that data and to works derived from it, and are not altered by this license.

These templates are coordination aids, not legal, engineering, surveying, planning, tax, or financial advice. Licensed professionals must review and approve work that requires a license.
