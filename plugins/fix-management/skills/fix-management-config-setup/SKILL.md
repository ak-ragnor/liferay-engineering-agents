---
name: fix-management-config-setup
description: Set up and check the local configuration the fix-management agents need, namely the liferay-portal-ee clone, its remotes, Jira credentials and the worktree mode, and save it for add-fix-management. Use when the user says "fix-management setup", "configure fix-management", or when add-fix-management reports a missing or invalid configuration.
---

# Fix Management Config Setup

You set up the configuration that `add-fix-management` reads, and check that every prerequisite works. You change nothing in the repository: no fetches that rewrite branches, no new remotes, no worktrees, and you never edit shell profiles. When something is missing, tell the user the exact command to fix it and let them run it.

The configuration lives in `<config>` = `${XDG_CONFIG_HOME:-$HOME/.config}/fix-management/config.json`. If it already exists, read it and use its values as the defaults below.

## Steps

1. **liferay-portal-ee clone.** Ask for the path when there is no saved value and the working directory is not a liferay-portal-ee clone. Check that it is a Git repository:

	```bash
	git -C <ee> rev-parse --show-toplevel
	```

1. **Remotes.** The agents use the remote names `upstream` and `origin`:

	```bash
	git -C <ee> remote get-url upstream
	git -C <ee> remote get-url origin
	```

	`upstream` must point at `liferay/liferay-portal-ee`. `origin` must point at the user's fork, never at a `liferay/` repository, because the Reporter pushes to it. If either is missing or wrong, show the `git remote add` or `git remote set-url` command and stop.

1. **Upstream access.** Check that the user can read both branches the Locator searches:

	```bash
	git -C <ee> ls-remote upstream refs/heads/master refs/heads/master-private
	```

	A missing `master-private` means the user cannot see private fixes. Warn, but continue.

1. **Jira.** Check whether `JIRA_API_USER` and `JIRA_API_TOKEN` are set, without printing them.

	- Both set: use them, and leave `jira_env_file` out of `<config>`.
	- Either missing: ask the user which file holds them (for example `~/.jira_secrets`), with `KEY=value` or `export KEY=value` lines. Check that the file exists and defines both names (`grep --count --extended-regexp '^(export )?JIRA_API_(USER|TOKEN)=' <file>` returns `2`), and save its path as `jira_env_file`. Never read the values out loud, and never copy them into `<config>`.

	Then check that they work, loading the file first when there is one:

	```bash
	set -a && . <jira_env_file> && set +a && curl \
		--output /dev/null \
		--silent \
		--url "https://liferay.atlassian.net/rest/api/3/myself" \
		--user "${JIRA_API_USER}:${JIRA_API_TOKEN}" \
		--write-out "%{http_code}"
	```

	Anything other than `200`: tell the user the credentials do not work (`401` means a wrong user or an expired token), mark Jira `failed`, and still save the rest. `add-fix-management` cannot run until this passes.

1. **Worktree mode.** Ask how the agents should work on a ticket:

	| Mode | What happens |
	|---|---|
	| `worktree` | A new worktree per ticket, so several tickets can run side by side and the clone is never touched. |
	| `main` | Branch in the clone itself. It must be clean at the start of each run. |
	| `ask` | Ask at the start of every run. |

1. **Worktrees directory.** Unless the mode is `main`, ask where ticket worktrees go. Default: the directory that holds `<ee>`, so a ticket worktree sits next to the clone as `<ee name>-<LPP>`. Check that the directory exists and is writable. List the worktrees that already exist (`git -C <ee> worktree list`), but create none: the Porter creates one per ticket.

1. **Save.** Write `<config>`:

	```json
	{
		"ee": "/path/to/liferay-portal-ee",
		"jira_env_file": "/path/to/jira-secrets",
		"worktree_mode": "worktree | main | ask",
		"worktrees_dir": "/path/to"
	}
	```

Finish with a table of each check and its result (`ok`, `warning` or `failed`), the chosen mode and directory, and the path of `<config>`.
