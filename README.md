# Grill My App

A Claude Code skill that "grills" a finished application with a team of agents: security, database, code quality, product logic against your spec, UX/accessibility/performance. The agents only read code. Every finding must come with evidence (`file:line`). The output is a report, a list of decisions for the owner (with options and a recommendation) and a ready-to-paste prompt for the project's own chat that fixes the problems.

Status: early. The method was run by hand on one production web app (React, serverless API, Supabase) and then packaged as a skill. The skill itself has not been through many runs yet, so treat the first run as a trial and expect to tune it.

The skill instructions are written in Ukrainian (the author's working language). Claude follows them as is; translate `SKILL.md` and `references/` if you prefer another language.

## Why

A single review pass misses things. This skill uses the devil's-advocate approach: each agent asks itself sharp "what happens if..." questions and answers them from the code instead of asking you. Vague answers count as holes. The result is easier to act on than a list of lint warnings, because every item has a location, a minimal fix and an acceptance check.

The idea is inspired by devil's-advocate interview skills; the text and the workflow here are original.

## What it does

1. Intake: finds the stack, the production version of the code, the spec (CLAUDE.md, a brief, notes) and earlier reports from files, asking you only what it cannot read.
2. Plan: shows which lenses and agents will run, the criteria and the budget, and waits for your approval.
3. Snapshot: audits what runs in production (`git archive <ref>`), not a possibly stale working copy; removes `.env*`.
4. Agents: one Sonnet agent per lens, in parallel, read-only (Read/Grep/Glob, no Bash).
5. Verification: the orchestrator re-reads the code behind every critical/high finding and marks it verified; duplicates and already-known items are removed.
6. Second pass: whatever the agents could not read, and the hypotheses, go to new agents.
7. Decisions: numbered questions for the owner in plain language, with options and a recommendation.
8. Output: report, honest "not verified" list, a checklist for things only visible in cloud dashboards, and the final fix prompt.

Lenses: security and access, database and data, code quality and tests, product logic vs spec, UX/accessibility/performance. Extra lenses by stack: API/integrations, mobile app, bot, infrastructure/CI, data/compliance. The catalog with the questions is in `references/lenses.md`.

## Safety model

- Read-only. It does not change code, databases, git or cloud settings, does not push or deploy, does not create accounts, does not touch the live site unless you allow it.
- Does not read `.env*`, keys or tokens and does not print personal data.
- Findings without evidence are dropped; facts are kept apart from hypotheses.
- Product decisions are never made by agents; they become questions for you.

## Install

Clone and link it into your Claude Code skills folder:

```bash
git clone https://github.com/O1egKovtun/grill-my-app.git
ln -s "$PWD/grill-my-app" ~/.claude/skills/grill-my-app
```

Start a new Claude Code session, then run:

```
/grill-my-app [path-or-repo] [--ref <commit-or-branch-in-prod>] [--lenses security,db,quality,product,ux] [--second-pass]
```

Slash commands cannot contain spaces, so the command is `/grill-my-app`. It also triggers on phrases like "grill my app".

## Requirements and cost

- Claude Code with sub-agents. Recommended: an Opus orchestrator and Sonnet workers.
- Rough budget from the first run: about $5-6 for a first pass with five lenses and about $3-4 for a second pass on a mid-size app. Set the budget with headroom so the orchestrator can verify findings before it runs out.

## Files

- `SKILL.md`: the workflow and the rules.
- `references/lenses.md`: lenses and questions, what cannot be checked from code.
- `references/agent-prompt.md`: the worker agent prompt and the brief template.
- `references/prompt-template.md`: template for the final fix prompt and the owner-decisions block.
- `references/lessons.md`: what broke in the first run (denied Bash, blocked writes under `.claude/`, stale working copy, budget).

## Limitations

- It reads code; it cannot see cloud dashboard settings, real device behaviour or measured performance. Those go to a manual checklist.
- Agents can miss things or misjudge; the verification phase reduces this but does not remove it.
- It reports problems and prepares the fix prompt; it does not fix anything itself.

## License

MIT, see `LICENSE`.

---

## Коротко українською

`/grill-my-app` запускає команду агентів, які лише читають код застосунку й шукають недоробки (безпека, БД, якість, логіка проти ТЗ, UX і швидкість). Кожна знахідка з доказом `файл:рядок`. Результат: звіт, питання власнику з варіантами й рекомендацією та готовий промпт для чату проєкту, який виправить знайдене. Встановлення: клонувати репозиторій і зробити посилання в `~/.claude/skills/grill-my-app`; далі нова сесія Claude Code і `/grill-my-app`.
