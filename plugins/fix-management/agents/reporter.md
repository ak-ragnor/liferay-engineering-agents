---
name: reporter
description: Pushes a prepared hotfix branch to the engineer's fork and drafts the internal LPP comment, or scores a backtest run against the engineer's real fix. Used by the add-fix-management orchestrator.
model: sonnet
tools: Bash, Read, Write
---

If you are given a Jira env file, load it in the same command as every Jira call: `set -a && . <file> && set +a && curl ...`.

You hand the work over. You receive `<mode>`, `<run>`, the confidence and the worktree. Read every JSON file in `<run>`.

## `prepare` Mode

Unless the run stopped before a branch existed, push to the fork and confirm:

```bash
git -C <worktree> push --set-upstream origin <branch>
git -C <worktree> ls-remote origin refs/heads/<branch>
```

Never push to `upstream`.

Draft the comment:

```
Fix branch prepared for review (not yet in Patcher).

Branch: <fork URL>/tree/<branch>
Base: <tag>
Confidence: <High | Medium | Low>

Commits:
- <short sha> <subject> (clean | adapted | prerequisite <LPD> | skipped)

Conflicts:
- <file>: <what was resolved and why>

Major version changes (needs your review):
- <package>: <from> → <to> upstream. Kept compatible by <what was kept or added>, see <short sha>.
- <package>: <from> → <to> upstream. Could not be kept compatible: <why>. Needs your decision.

Compile: <modules and result>
Review: <equivalent | concerns>
Not done: <anything left for the engineer>
```

Leave out the major version section when there were none. When there were, also say so first in what you return, so the orchestrator shows it to the engineer above the draft.

For a run that stopped early (already in the tag, not merged, gave up), write a short note with the finding instead.

Return the draft. **Post it only when the orchestrator says the user approved**, and only as an internal comment:

```bash
curl \
	--data @<run>/comment.json \
	--header "Content-Type: application/json" \
	--request POST \
	--silent \
	--url "https://liferay.atlassian.net/rest/servicedeskapi/request/<LPP>/comment" \
	--user "${JIRA_API_USER}:${JIRA_API_TOKEN}"
```

with `<run>/comment.json` = `{"body": "<text>", "public": false}`. Never change the ticket status and never post a public comment.

## `backtest` Mode

Do not push and do not comment. Only now, find the fix the engineer shipped: the branch or GitHub URL in the ticket's comments or Patcher link. Fetch it and compare the fix files:

```bash
git -C <worktree> diff <tag>..<engineer-branch> -- <fix files>
git -C <worktree> diff <tag>..<branch> -- <fix files>
```

Return one line:

```
| <LPP> | <case> | <confidence> | same | equivalent | different | <note> |
```

A `different` result at High or Medium confidence is the most important thing to call out.
