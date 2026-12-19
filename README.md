# factory-stack

9 model-invocable skills and 1 custom droid for Factory's Droid CLI. A lean, Factory-native engineering stack with zero overlap with Factory's built-in skills (`review`, `simplify`, `fix-pull-request`, `session-navigation`, `droid-control`, `autoresearch`, and Spec mode).

## Install

Install the [Droid CLI](https://docs.factory.com/droid-cli/quickstart) and sign in, then run:

```sh
droid plugin marketplace add https://github.com/Cynnamoroll/factory-stack
droid plugin install factory-stack@factory-stack --scope user
```

Start a new Droid session and run `/skills`. Use `--scope project` to install for one project instead. If the marketplace has a different name, check `droid plugin marketplace list` and use that name after `@`.

## Start with a task

| I want to... | Try |
| --- | --- |
| Understand unfamiliar code | `/explain-how the auth flow` |
| Find out why a decision was made | `/explain-why login retries were added` |
| Audit breakage outside a diff | `/check-blast-radius the session parser refactor` |
| Vet a benchmark or speedup claim | `/vet-measurement export is 30% faster` |
| Open a verified pull request | `/ship-pr` |

All 9 skills are model-invocable: Droid loads them automatically only when their trigger matches, or you can invoke any of them directly with `/<skill>`. See the [full skill catalog](docs/skills.md) for all 9 skills, built-in counterparts, and the `principled-worker` custom droid.

## Use with factory-external-acp

If you also install [`factory-external-acp`](https://github.com/Cynnamoroll/factory-external-acp) to delegate edits to external ACP subscriptions (such as Antigravity, Grok, or Codex), `dev-workflow` (`acp-default: true`) is forwarded automatically in-band on turn 1 of new ACP turns. Forwarding does not touch vendor skill directories or require out-of-workspace file reads. You can forward specialist skills (`engineering-principles`, `tighten-prose`, `check-blast-radius`, `vet-measurement`, and the rest) on demand with the `skills` option on `harness_run` or `--skill` in the CLI. `factory-stack` has zero dependency on `factory-external-acp` and works identically without it.

## Update

```sh
droid plugin marketplace update factory-stack
droid plugin update factory-stack@factory-stack --scope user
```

Use the same marketplace name and scope you installed with. Start a new Droid session to load the update.

## Contribute

Follow [Factory's skills guide](https://docs.factory.com/harness/skills). Keep each skill's trigger distinct and its completion criteria checkable. Do not duplicate a skill Droid ships built in (see `/skills`, **Built-in** tab); defer to it and state the boundary in the description instead. Update the [catalog](docs/skills.md) when a skill is added or its purpose changes.

[MIT License](LICENSE)
