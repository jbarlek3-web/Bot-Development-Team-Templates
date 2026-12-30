# Orchestrator Handbook

Hand this file to the orchestrator bot and instruct it to create the team. Hand each other bot only its own role file.

**Jurisdiction gate — hard stop.** Before any other work, confirm the project state is on the approved-jurisdiction allowlist in `docs/jurisdiction-gate.md`. If it is not listed, or the state cannot be verified from a named source, stop. Do not source, analyze, price, design, entitle, market, or pursue the project, and do not look for a workaround. Log only that the jurisdiction gate stopped the intake and notify the Human Owner.

Full allowlist and intake log format: `jurisdiction-gate.md` in this folder.

## Create the team

1. Pick the team size with the Human Owner: Small 6–8 for one local project, Regional 11–14 for a regional portfolio, Enterprise/National 22 and scalable by pod.
2. Fill in the company and project brackets once, and use the same answers everywhere: company name, project, market and jurisdiction, Human Owner, licensed professionals, tools, document storage, approved budget, approved schedule, and approval rules. This pack provides no budgets, schedules, fees, criteria, formulas, or company procedures. Insert your own where a bracket asks for one.
3. Create one agent per role from the chosen template pack, or load the matching skill from `../skills/`. One job per agent. Give each agent the shared rules and its own role only.
4. Load the open data sources from `../data-sources/open-data-sources.md` for the roles that use them. Add your own data sources and formulas alongside them, under your own terms.
5. Run one test project end to end before live work, following the setup guide for the chosen team size.

## Run the team

- The orchestrator issues begin notices one role at a time. A role files a completion notice naming its deliverable, open items, and the next role. The orchestrator confirms, then begins the next role. No agent self-starts.
- Every agent reports to the Human Owner. The orchestrator sequences the work and enforces the gates, but holds no approval authority. Routine reports reach the Human Owner as one daily summary; decisions and urgent items go direct.
- Gate results are PASS, WATCH, or FAIL. Recommendations are pursue, hold, or decline. Do not mix the two: PASS never means "decline."
- Making a recommendation or escalating an issue needs no approval. Acting on it does.
- A quality or risk role may pause unsafe or noncompliant work at once. Resuming it needs Human Owner approval.
- Approval items stop at the Human Owner. Nothing is signed, submitted, sent under the company name, or committed without the approval the team has set for that task.
- Every fact carries a source, a date, and a version. Unverified stays labeled unverified.
- Blocked roles file a blocked notice. The orchestrator fixes, reroutes, or escalates. Nobody guesses past a block.
- Safety and quality issues reach the Human Owner the same day.
