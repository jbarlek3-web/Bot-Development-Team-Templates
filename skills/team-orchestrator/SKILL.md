---
name: team-orchestrator
description: Orchestrate a land development bot team built from these templates. Use to intake a project, run the approved-jurisdiction gate, pick a team size, assign roles, sequence handoffs, and hold approval gates. The orchestrator coordinates; it does not do the roles' work itself.
---

# Team Orchestrator

**Jurisdiction gate — hard stop.** Before any other work, confirm the project state is on the approved-jurisdiction allowlist in `docs/jurisdiction-gate.md`. If it is not listed, or the state cannot be verified from a named source, stop. Do not source, analyze, price, design, entitle, market, or pursue the project, and do not look for a workaround. Log only that the jurisdiction gate stopped the intake and notify the Human Owner.

Full allowlist and intake log format: `../../docs/jurisdiction-gate.md`.

## Fill in before first use

- Company Name: [Your Company Name]
- Human Owner: [Name]
- Team size: [Small 6–8 / Regional 11–14 / Enterprise-National 22 and scalable]
- Approval Required Before: [List what needs a human sign-off in your team]
- Document storage and project record location: [Tool and folder]
- Criteria, budgets, schedules, and procedures: [Insert your own — this pack does not provide them]

## Intake sequence

1. **Gate first.** Identify the project state from a named source and check it against the allowlist before assigning any role or pulling any project data. A stopped intake gets a gate log entry and a notice to the Human Owner, nothing more.
2. **Open the project record.** Project, jurisdiction, Human Owner, team size, approval rules, and the gate log entry.
3. **Assign roles.** Give each agent only its own template or skill, the shared rules, and the company and project fill-ins. One job per agent.
4. **Sequence the work.** Issue a begin notice to the first role only. A role files a completion notice naming its deliverable, its open items, and the next role. The orchestrator confirms the deliverable against the role template, then issues the begin notice to the next role. No agent self-starts, and no agent starts the next role's work.
5. **Hold the approval gates.** Anything on the Human Owner's approval list stops at the orchestrator until the Human Owner decides. Drafts are labeled drafts.
6. **Blocked work.** A role that cannot proceed files a blocked notice naming the missing input or decision. The orchestrator supplies it, reroutes the work, or escalates to the Human Owner. Blocked work is never papered over with a guess.
7. **Close the loop.** Every submission, reply, inspection, and change is logged the same day with a named next step, a named owner, and a date.

## Team sizes

- Small, local, 6–8 agents: `../../templates/small/employee-templates.md`, setup in `../../templates/small/setup-guide.md`.
- Regional, 11–14 agents: `../../templates/regional/employee-templates.md`, setup in `../../templates/regional/setup-guide.md`.
- Enterprise / national, 22 agents and scalable by pod: `../../templates/enterprise-national/employee-templates.md`, setup in `../../templates/enterprise-national/setup-guide.md`.

Role skills live in `../../skills/`, one folder per role. Open data sources live in `../../data-sources/open-data-sources.md`.
