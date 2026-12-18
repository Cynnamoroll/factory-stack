# Skill catalog

[Back to install and quick start](../README.md)

`dev-workflow` applies automatically during coding sessions. **Slash only** means the skill runs only when explicitly invoked with `/skill-name`.

## Understand and change code

| Skill | Use it to… |
| --- | --- |
| [`explain-how`](../plugins/factory-stack/skills/explain-how/SKILL.md) · Slash only | Trace how code works today. |
| [`explain-why`](../plugins/factory-stack/skills/explain-why/SKILL.md) · Slash only | Find cited rationale, regression history, or postmortem evidence. |
| [`build-feature`](../plugins/factory-stack/skills/build-feature/SKILL.md) · Slash only | Plan, build, and verify a feature, prototype, or visual-parity change. |
| [`fix-bug`](../plugins/factory-stack/skills/fix-bug/SKILL.md) · Slash only | Reproduce a defect and verify the fix against the same repro. |
| [`test-first`](../plugins/factory-stack/skills/test-first/SKILL.md) · Slash only | Pin behavior with a failing test before fixing or refactoring. |

## Verify and review

| Skill | Use it to… |
| --- | --- |
| [`prove-it-works`](../plugins/factory-stack/skills/prove-it-works/SKILL.md) · Slash only | Verify a change with real execution before declaring it done. |
| [`check-blast-radius`](../plugins/factory-stack/skills/check-blast-radius/SKILL.md) · Slash only | Reproduce fallout outside the changed code. |
| [`add-guardrail`](../plugins/factory-stack/skills/add-guardrail/SKILL.md) · Slash only | Turn a recurring mistake into an enforced check or rule. |

Use Droid's `/review` for a routine diff review and `simplify` for code quality and reuse.

## Measure performance

| Skill | Use it to… |
| --- | --- |
| [`tune-perf`](../plugins/factory-stack/skills/tune-perf/SKILL.md) · Slash only | Measure and fix a performance regression or meet a target. |
| [`vet-measurement`](../plugins/factory-stack/skills/vet-measurement/SKILL.md) · Slash only | Check whether a measurement supports a decision. |

## Run and ship work

| Skill | Use it to… |
| --- | --- |
| [`dev-workflow`](../plugins/factory-stack/skills/dev-workflow/SKILL.md) | Set autonomy, communication, and engineering discipline for a coding session. |
| [`engineering-principles`](../plugins/factory-stack/skills/engineering-principles/SKILL.md) · Slash only | Apply a design and code-review checklist covering scope, root causes, and verification. |
| [`ship-pr`](../plugins/factory-stack/skills/ship-pr/SKILL.md) · Slash only | Verify PR branches in the checkout, simplify diffs, check maintainer burden, and open PRs. |
| [`watch-pr`](../plugins/factory-stack/skills/watch-pr/SKILL.md) · Slash only | Watch an open PR or stack until it is merge-ready, waking on CI and review changes. |
| [`session-recap`](../plugins/factory-stack/skills/session-recap/SKILL.md) · Slash only | Recap prior work, current status, and decisions waiting on the user. Use `session-navigation` to find or resume sessions. |

`ship-pr` and `watch-pr` need an authenticated `gh` CLI. Skills that spawn `droid exec` may need `FACTORY_API_KEY` in the shell if the run cannot authenticate.

## Write and refine prompts

| Skill | Use it to… |
| --- | --- |
| [`tighten-prose`](../plugins/factory-stack/skills/tighten-prose/SKILL.md) · Slash only | Cut filler from docs, PRs, commits, or comments. |
| [`sharpen-prompt`](../plugins/factory-stack/skills/sharpen-prompt/SKILL.md) · Slash only | Clarify a vague task without expanding its scope. |

## Custom droid

[`principled-worker`](../plugins/factory-stack/droids/principled-worker.md) implements and verifies scoped edits under factory-stack's engineering and comment rules. Use the built-in `explorer` for read-only lookups and `worker` for mechanical steps. The custom droid does not pin a model; it inherits the session's model. See [Factory's subagents guide](https://docs.factory.com/harness/subagents).
