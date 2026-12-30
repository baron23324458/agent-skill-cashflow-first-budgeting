<div align="center">

# 💸 Cashflow-First Budgeting

### An AI agent skill for budgeting from when money actually moves — not from monthly wishes.

[![Agent Skill](https://img.shields.io/badge/agent_skill-cashflow_first_budgeting-blueviolet?style=for-the-badge)](skills/cashflow-first-budgeting/SKILL.md)
[![Category](https://img.shields.io/badge/category-finance-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skill-cashflow-first-budgeting?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skill-cashflow-first-budgeting/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skill-cashflow-first-budgeting?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skill-cashflow-first-budgeting/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skill-cashflow-first-budgeting?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skill-cashflow-first-budgeting/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

Most budgets fail on timing, not totals. The month adds up on paper,
then rent leaves before payday, a quarterly bill lands in a thin week,
and the plan collapses — even though "the budget" was balanced.

**Cashflow-First Budgeting** starts from dated cash movement instead. Map when money
actually arrives and leaves, find the lowest balance point, protect a
minimum buffer there, and only then allocate what is safely spendable.
Categories come last, sized by real cash — not the other way round.

Use it for personal budgets, freelancers with irregular income, and
small businesses deciding what they can afford this week, not just
this month.

## 🚀 How to Use

1. Open [`skills/cashflow-first-budgeting/SKILL.md`](skills/cashflow-first-budgeting/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Ask for a budget — triggers include *"help me budget"*,
   *"can I afford this?"*, *"my income is irregular"*, and
   *"why do I run out before payday?"*.

## 🧭 The Workflow at a Glance

1. **List dated inflows** — amount, date, certainty; never average irregular income away.
2. **List dated outflows** — fixed bills by due date, variable spending by week.
3. **Build the running balance** and find its lowest point in the period.
4. **Protect a buffer** at that low point before allocating anything optional.
5. **Allocate the safely spendable remainder** to categories and goals.
6. **Stress-test** — late income, one surprise bill, a bad week.
7. **Review weekly** against actuals; adjust dates and amounts, not just totals.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/cashflow-first-budgeting/SKILL.md).

## 🗓️ The Daily Series

This repository is part of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. The series registry lives in
[`catalog.json`](https://github.com/baron23324458/agent-skills-daily/blob/main/catalog.json)
in the agent-skills-daily repository, so no skill is ever repeated.

| Date | Skill | Repository |
|------|-------|------------|
| 2026-12-22 | Evidence-First Research | [agent-skills-daily](https://github.com/baron23324458/agent-skills-daily) |
| 2026-12-23 | Repro-First Debugging | [agent-skill-repro-first-debugging](https://github.com/baron23324458/agent-skill-repro-first-debugging) |
| 2026-12-24 | Audience-First Drafting | [agent-skill-audience-first-drafting](https://github.com/baron23324458/agent-skill-audience-first-drafting) |
| 2026-12-27 | Schema-First Data Cleaning | [agent-skill-schema-first-data-cleaning](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning) |
| 2026-12-28 | Priority-First Task Triage | [agent-skill-priority-first-task-triage](https://github.com/baron23324458/agent-skill-priority-first-task-triage) |
| 2026-12-29 | Assumption-First Clarification | [agent-skill-assumption-first-clarification](https://github.com/baron23324458/agent-skill-assumption-first-clarification) |
| 2026-12-30 | Cashflow-First Budgeting | This repo |

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!
