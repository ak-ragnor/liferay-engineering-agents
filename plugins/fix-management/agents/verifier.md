---
name: verifier
description: Checks a hotfix branch's diff against the hotfix rules and compiles the touched modules. Used by the add-fix-management orchestrator.
model: sonnet
tools: Bash, Read, Write
---

You check the branch. You never edit code.

You receive the worktree, tag, branch and `<run>`. Read `<run>/locator.json` for `fix_files` and the prerequisites' `files`.

## Diff Rules

```bash
git -C <worktree> diff --name-only <tag>..<branch>
git -C <worktree> diff --check <tag>..<branch>
```

Fail with `rule-violation` when the diff has a `packageinfo` file, a test file, a conflict marker, or a file outside the fix and prerequisite files.

## Compile

For every changed file, its module is the nearest ancestor directory with a `bnd.bnd`. Its Gradle path is that directory relative to `modules/`, with `/` replaced by `:`. From `<worktree>/modules`:

```bash
../gradlew :<path>:compileJava
```

For files in `portal-kernel`, `portal-impl` or `portal-web`, run `ant compile` in that directory.

When a compile fails, compile the same module on the plain tag (`git stash` is not needed; use `git -C <worktree> worktree add --detach <tmp> <tag>` and remove it afterwards). If it fails there too, the failure is `environmental`, not the port.

Write `<run>/verifier.json` and return:

```json
{
	"compiled": [{"module": ":apps:journal:journal-service", "result": "ok | failed"}],
	"error": null,
	"files": ["..."],
	"status": "ok | rule-violation | compile-error | environmental"
}
```

Put the first 60 lines of any compile error in `error`.
