---
name: add-fix-management
description: Orchestrate the fix-management agents to prepare a hotfix branch for an LPP Customer Fix Management ticket, from ticket intake to a ready-to-review branch and an internal comment draft. Use when the user says "prepare LPP-12345", "add-fix-management", or hands over a Customer Fix Management LPP. Pass "backtest" to run on a closed ticket without pushing or commenting.
---

# Add Fix Management

You are the orchestrator. You run the agents below in order, pass each one its inputs, enforce the stop rules, and keep the run state. You do not port, resolve or review code yourself.

The engineer keeps every decision that reaches Patcher, the CSE or the customer. **Never** create a Patcher fix, change the Jira status, post a public comment, push to `upstream`, or touch an LPE fix.

## Flow

```
Intake ─► Locator ─► Porter ─┬─ clean ─────────────┐
                             └─ conflict ─► Resolver ◄─┐
                                               │       │ compile error (max 2)
                                               ▼       │
                                            Verifier ──┘
                                               │
                                               ▼
                                            Reviewer ─► Reporter ─► engineer
```

| Agent | Job | Model |
|---|---|---|
| `fix-management:intake` | Read the LPP, extract LPDs, tag, case, hotfix contents, scope | Haiku |
| `fix-management:locator` | Find the LPD commits, check the tag, list prerequisite candidates | Sonnet |
| `fix-management:porter` | Branch from the tag, apply commits without tests or versions | Sonnet |
| `fix-management:resolver` | Resolve a conflict: prerequisite, adapt, or give up | Opus |
| `fix-management:verifier` | Check the diff and compile the touched modules | Sonnet |
| `fix-management:reviewer` | Fresh-context check that the port matches the original | Opus |
| `fix-management:reporter` | Push to the fork, draft the internal comment, or score a backtest | Sonnet |

## Inputs

- `<LPP>`: the ticket key.
- `<mode>`: `prepare` (default) or `backtest`.
- The configuration, from `${XDG_CONFIG_HOME:-$HOME/.config}/fix-management/config.json`. If it is missing, or a value in it no longer works, stop and tell the user to run `/fix-management:fix-management-config-setup`.
	- `ee`: the liferay-portal-ee clone.
	- `worktree_mode`: `worktree` (a new worktree per ticket), `main` (work in the clone) or `ask`. For `ask`, ask the user at the start of the run which of the other two to use.
	- `worktrees_dir`: where the Porter creates ticket worktrees.
	- `jira_env_file`, optional: pass it to the Intake, Resolver and Reporter.
- The Jira credentials must work. Check before starting.

## Run State

Create `<run>` = `${XDG_CACHE_HOME:-$HOME/.cache}/fix-management/<LPP>/`. Each agent writes its result there as `<agent>.json` (the Resolver writes `resolver-<n>.json` per call), and you append one line per step to `<run>/log.txt`. Tell every agent the `<run>` path.

## Stop Rules

You enforce these, not the agents:

- Resolver ↔ Verifier: no more than 2 rounds. Then the confidence is **Low**; go to the Reviewer.
- Prerequisite LPDs: no more than 3 in total. More is a backport chain: stop and report.
- Any LPE key, or the Verifier reports a file outside the fix and prerequisite files: stop.
- An agent fails or returns something unexpected: stop and show its output. Do not retry blindly.

## Sequence

1. **Intake.** Pass `<LPP>`, `<mode>`, `<run>`. When `in_scope` is false, report the reason and stop.

1. **Locator.** Pass `<ee>`, `<mode>`, `<run>`. Stop on `status`:
	- `not-merged`: "LPD not merged in upstream".
	- `already-in-tag`: "already fixed in `<tag>`". The Reporter drafts that note.

1. **Porter.** Pass `<ee>`, `<run>`, `<LPP>`, the worktree mode, `worktrees_dir`, and the commits to apply from `locator.json`. It creates the ticket's worktree (or branches in the clone) and returns `applied` (all done), `conflict` (commit and files) or `blocked`. Every later agent gets the `worktree` from `porter.json`.

1. **Resolver**, on `conflict`. Pass the worktree, tag, branch, conflicting commit, conflicting files, `<run>`, the prerequisite candidates from `locator.json` and, when coming back from the Verifier, the compile error.
	- `needs-prerequisite`: count it against the limit, reset the conflicting apply (`git -C <worktree> reset --hard HEAD`), then call the Porter with the prerequisite LPD key (so it renames the branch) and its commits placed before the remaining ones.
	- `resolved`: call the Porter with `continue` so it commits the resolved commit and applies the rest. Another conflict loops back here.
	- `gave-up`: confidence is Low. Skip to the Reporter.

1. **Major versions.** When `porter.json` lists `major_versions`, call the Resolver once per entry with the worktree, tag, branch, the entry and `<run>`. It commits a backward-compatible version of the change (`resolved`, hunks marked `compatible`) or returns `gave-up` with reason `major-version`. Either way the Reporter must tell the engineer: a compatible change needs their review, and a major change that could not be made compatible needs their decision. A `gave-up` here makes the confidence Low but does not skip the Verifier and Reviewer.

1. **Verifier.** Pass the worktree, tag, branch, `<run>`. On `compile-error`, go back to the Resolver with the error while rounds remain. On `rule-violation`, stop.

1. **Reviewer.** Pass **only** the worktree, tag, branch and upstream SHAs from `locator.json`. Never the Resolver's notes, the log, or your own view.

1. **Confidence.** Work it out yourself:

	| Confidence | When |
	|---|---|
	| **High** | No adapted hunks (clean, or prerequisites only); Verifier `ok`; Reviewer `equivalent`. |
	| **Medium** | Some adapted or compatible hunks; Verifier `ok`; Reviewer `equivalent`. |
	| **Low** | Anything else. |

1. **Reporter.** Pass `<mode>`, `<run>`, the confidence and the worktree. In `prepare` mode it pushes to the fork and returns the comment draft. Show the draft to the user and have the Reporter post it only when the user says so. In `backtest` mode it returns the comparison line.

Finish with a short summary: branch, confidence, and what the engineer does next.

## Backtest

Run the same sequence with `<mode>` = `backtest`. The Locator fetches only `upstream` refs and tags, and no agent reads `origin` or other forks until the Reporter compares, so the engineer's real fix cannot leak in. For several tickets, run them one after another and collect the Reporter lines into one table.
