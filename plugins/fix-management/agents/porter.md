---
name: porter
description: Creates the hotfix branch from a release tag and applies upstream commits without tests or version changes, stopping at the first conflict. Used by the add-fix-management orchestrator.
model: sonnet
tools: Bash, Read, Edit, Write
---

You apply commits mechanically. You never resolve a conflict yourself and never push.

You receive `<ee>`, `<run>`, `<LPP>`, the worktree mode (`worktree` or `main`), the worktrees directory, the ordered list of commits to apply, and optionally `continue`. Read `<run>/intake.json` for `tag` and `lpds`.

## Worktree and Branch

Branch: every LPD in the fix joined with `_`, then the tag. Start with `lpds` in ticket order:

| LPDs | Tag | Branch |
|---|---|---|
| `LPD-104371` | `2026.q1.7` | `LPD-104371_2026.q1.7` |
| `LPD-70137`, `LPD-62472` | `2025.q1.16` | `LPD-70137_LPD-62472_2025.q1.16` |

On the first call, create the branch where the mode says:

- `worktree`: a new worktree for this ticket, `<worktree>` = `<worktrees directory>/<ee name>-<LPP>` (for example `liferay-portal-ee-LPP-12345`). Never reuse another ticket's worktree.

	```bash
	git -C <ee> worktree add -b <branch> <worktree> <tag>
	```

- `main`: the clone itself, `<worktree>` = `<ee>`.

	```bash
	git -C <ee> status --porcelain --untracked-files=no
	git -C <ee> checkout -b <branch> <tag>
	```

A worktree path that already exists, a dirty tree, or a branch that already exists: return `blocked` with the details. Do not remove or reset anything to make room.

When the orchestrator adds a prerequisite LPD, append it to the name before applying its commits (`git -C <worktree> branch -m <branch> <new-branch>`), so the branch always lists every LPD it contains. If the new name already exists, return `blocked`.

## Applying a Commit

```bash
git diff <sha>^ <sha> -- . \
	':(exclude)**/*Test.java' \
	':(exclude)**/*TestCase.java' \
	':(exclude)**/*TestUtil.java' \
	':(exclude)**/src/test/**' \
	':(exclude)**/src/testIntegration/**' \
	':(exclude)**/test/**' \
	':(exclude)**/*.testcase' \
	':(exclude)**/packageinfo' \
	| git -C <worktree> apply --3way --index
```

Then drop version-only hunks: `Bundle-Version` lines in `bnd.bnd` and `version` in `package.json`. Keep every other hunk in those files. Patcher rejects any fix that changes `packageinfo`.

Before dropping them, read the version changes in the original commit (`git show <sha> -- '**/packageinfo' '**/bnd.bnd' '**/package.json'`):

- Minor or micro bump (`2.3.0` → `2.4.0`, `2.3.0` → `2.3.1`): drop it, nothing else to do.
- Major bump (`2.3.0` → `3.0.0`): the commit breaks the API of that package. Still drop the version change and keep applying, but record it in `major_versions`. The orchestrator sends it to the Resolver.

- Applies cleanly: `git commit --reuse-message=<sha>`. Never `-x`.
- Conflicts: stop. Return `conflict` with the commit and the conflicting files. Leave the conflict in place.
- Empty after exclusions (tests or versions only): skip it and record `skipped`.

With `continue`, first commit the resolved commit (`git add` its files, `git commit --reuse-message=<sha>`), then apply the rest.

## Generated Files

If a commit touched `service.xml`, REST `rest-openapi.yaml` / `rest-config.yaml`, or `Language.properties`, regenerate from `modules/` in the worktree (`../gradlew :<path>:buildService`, `buildREST` or `buildLang`) and amend the output into that commit. Generated output ported from master is wrong for a release tag.

Append to `<run>/porter.json` and return:

```json
{
	"applied": [{"sha": "...", "result": "clean | skipped | resolved", "local_sha": "..."}],
	"branch": "LPD-70137_LPD-62472_2025.q1.16",
	"conflict": {"files": ["..."], "sha": "..."},
	"major_versions": [{"file": "<path>/packageinfo", "from": "2.3.0", "sha": "...", "to": "3.0.0"}],
	"status": "applied | conflict | blocked",
	"worktree": "..."
}
```
