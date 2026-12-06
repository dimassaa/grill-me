# grill-me

A coding-agent skill that interviews you about a project, feature, or plan until every decision that changes the result is settled. It asks in rounds, gives a recommended answer for each question, looks up facts itself, and treats decisions as yours.

Adapted from Matt Pocock's [grilling](https://github.com/mattpocock/skills) skill (MIT). The coding-specific scope, iteration, and persistence rules are adapted for this setup.

## When it runs

- A new non-trivial project, feature, architecture choice, migration, or public API.
- The user says "grill me" or asks to be questioned.
- A request is vague and guessing would be costly.

It does not run for typos, renames, formatting, or a task already specified precisely.

## What it does

- Maps the work as a design tree and asks only the current frontier.
- Gives a recommended answer with a one-line reason for every question.
- Looks up facts in the code, docs, config, history, or commands instead of asking.
- Covers goal, users, non-goals, quality bar, stack, data, failure modes, operations, accessibility, performance, time, money, reversibility, and acceptance.
- Caps at three rounds by default; extends to five for a complex project, then consolidates remaining defaults.
- Persists durable decisions in the project `AGENTS.md`, spec, or ADR.

## Install

Copy `SKILL.md` to your harness's skills directory. For OpenCode:

```bash
mkdir -p ~/.config/opencode/skills/grill-me
cp SKILL.md ~/.config/opencode/skills/grill-me/SKILL.md
```

## License

MIT. Copyright (c) 2026 dimassaa. Upstream grilling by Matt Pocock (Copyright (c) 2026), MIT. See `NOTICE` for the full upstream license.
