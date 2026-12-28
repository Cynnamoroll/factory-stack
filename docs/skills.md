# Skill catalog

[Back to install and quick start](../README.md)

All 9 skills are model-invocable. Droid loads a skill automatically only when its trigger applies, and you can also invoke any skill directly with `/<skill-name>`.

If you use [`factory-external-acp`](https://github.com/Cynnamoroll/factory-external-acp), `dev-workflow` declares `acp-default: true` so it is forwarded automatically on turn 1 of external ACP turns, and any other skill in this catalog can be forwarded on demand via `skills`.

Factory's built-in skills cover adjacent workflows with zero overlap: use `/review` for diff review, `simplify` for code cleanup, `fix-pull-request` for fetching CI/PR status, reading/replying to review threads, and resolving comments on open PRs, `session-navigation` for past sessions, `droid-control` (plus `agent-browser` and `tuistory`) for interactive UI or terminal verification, `autoresearch` for hill-climbing a metric, and Spec mode for upfront task specification.

## Core discipline and design

| Skill | Use it to... |
| --- | --- |
| [`dev-workflow`](../plugins/factory-stack/skills/dev-workflow/SKILL.md) | Apply core coding discipline, helper reuse, minimal root-cause fixes, batched reads, direct repo checks, merge/test integrity, and a pre-push/delegated-edit adversarial review gate (built-in `/review` or hostile diff audit plus `simplify`) on code changes. |
| [`engineering-principles`](../plugins/factory-stack/skills/engineering-principles/SKILL.md) | Apply engineering design principles to non-trivial architecture, data-modeling, API-boundary, concurrency, or migration decisions. |

## Investigate and audit

| Skill | Use it to... |
| --- | --- |
| [`explain-how`](../plugins/factory-stack/skills/explain-how/SKILL.md) | Trace and explain how existing code or a subsystem works today with `file:line` citations. |
| [`explain-why`](../plugins/factory-stack/skills/explain-why/SKILL.md) | Investigate why code was built a certain way using git history, PRs, issues, and confidence tiers. |
| [`check-blast-radius`](../plugins/factory-stack/skills/check-blast-radius/SKILL.md) | Audit and prove what a change could break outside the edited files. Use built-in `/review` for bugs inside the diff. |
| [`vet-measurement`](../plugins/factory-stack/skills/vet-measurement/SKILL.md) | Audit whether a benchmark, speedup, or latency claim supports a decision using the 7-question checklist. Use built-in `autoresearch` to hill-climb a metric. |

## Ship and enforce

| Skill | Use it to... |
| --- | --- |
| [`ship-pr`](../plugins/factory-stack/skills/ship-pr/SKILL.md) | Gate both new PRs/stacks and PR upkeep pushes (review fixes, CI fixes, merges, rebases): shape commits, preserve merge/test integrity, run all local repo checks, built-in `/review` (or hostile diff audit) including on delegated edits, `simplify`, and maintainer-burden checks, and write concise PR bodies. Defer CI/PR thread triage, replies, and comment resolution to built-in `fix-pull-request`. |
| [`add-guardrail`](../plugins/factory-stack/skills/add-guardrail/SKILL.md) | Convert a recurring mistake class into an enforced check (types, lint, CI, hook, permission rule, or `AGENTS.md` last). |
| [`tighten-prose`](../plugins/factory-stack/skills/tighten-prose/SKILL.md) | Cut AI filler, em dashes, and stock phrasing from human-facing docs, READMEs, RFCs, PR descriptions, or commit messages. Use built-in `simplify` for code. |

`ship-pr` requires an authenticated `gh` CLI.

## Custom droid

[`principled-worker`](../plugins/factory-stack/droids/principled-worker.md) implements and verifies scoped feature edits and PR upkeep fixes under factory-stack's engineering, helper-reuse, and comment rules, auditing its diff against base and running all applicable local repo checks before reporting done (flagging any unverified checks for parent review). Use the built-in `explorer` for read-only lookups and `worker` for mechanical steps. The custom droid does not pin a model; it inherits the session's model. See [Factory's subagents guide](https://docs.factory.com/harness/subagents).
