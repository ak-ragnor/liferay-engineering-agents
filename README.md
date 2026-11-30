<div align="center">

# Liferay Engineering Agents

**AI agents that help Liferay engineers work smarter, solve problems faster, and spend less time on repetitive work.**

[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_marketplace-D97757)](https://code.claude.com)
[![Plugins](https://img.shields.io/badge/plugins-1-0B5FFF)](#plugins)

[Installation](#installation) · [Plugins](#plugins) · [fix-management](#fix-management)

</div>

---

## Plugins

This repository is a [Claude Code](https://code.claude.com) plugin marketplace. Each plugin packages the skills and agents for one engineering workflow.

| Plugin | What it does | Version |
|---|---|---|
| 🩹 [`fix-management`](#fix-management) | Prepares a ready-to-review hotfix branch for an LPP Customer Fix Management ticket. | `0.1.1` |

## Installation

Add the marketplace once, then install the plugins you need:

```
/plugin marketplace add liferay-stability-team/liferay-engineering-agents
/plugin install fix-management@liferay-engineering-agents
```

---

## 🩹 `fix-management`

Takes an LPP Customer Fix Management ticket and ports its LPD fix onto the customer's release tag in liferay-portal-ee, leaving out tests and version changes. It resolves conflicts, compiles the touched modules, has the result reviewed independently, and drafts an internal comment.

> ⚠️ **Important:** The agents prepare the branch; the engineer stays in charge. You review the branch, create the Patcher fix and move the ticket.

### Quick Start

| Step | Command |
|:---:|---|
| **1** | `/fix-management-config-setup` |
| **2** | `/add-fix-management LPP-12345` |
| **3** | Review the branch and the draft comment, then approve the comment. |

If another plugin uses the same name, add the plugin prefix: `/fix-management:add-fix-management`.

### Setup

Run the setup once before the first ticket. It checks your liferay-portal-ee clone, its remotes, your access to `master-private` and your Jira credentials, and asks how you want to work:

| Worktree mode | Behavior |
|---|---|
| `worktree` | A new worktree for each ticket, next to the clone by default. Several tickets can run side by side. |
| `main` | A new branch in the clone itself, which must be clean. |
| `ask` | Asks at the start of every run. |

The settings are saved to `~/.config/fix-management/config.json`.

> ℹ️ **Note:** Jira credentials are never stored in the configuration. If they are not in your environment, the setup records only the path of the file that holds them.

### Usage

```
/add-fix-management LPP-12345
```

When the run finishes, you get the branch on your fork, a confidence level and a draft internal comment. The comment is posted to the ticket only after you approve it.

> 💡 **Tip:** To measure the agents on a ticket that is already closed, add `backtest`. Nothing is pushed or posted, and the result is compared with the fix that was actually shipped:
>
> ```
> /add-fix-management LPP-12345 backtest
> ```

### How It Works

An orchestrator skill runs seven agents in sequence:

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

| Agent | Responsibility | Model |
|---|---|---|
| 📥 Intake | Reads the ticket: LPDs, release tag, case, hotfix contents and scope. | Haiku |
| 🔎 Locator | Finds the LPD commits upstream, checks the tag, lists prerequisite candidates. | Sonnet |
| 🚚 Porter | Creates the branch from the tag and applies the commits without tests or versions. | Sonnet |
| 🧩 Resolver | Resolves conflicts by pulling in a prerequisite or adapting the change, or gives up. Keeps major API changes backward compatible. | Opus |
| ✅ Verifier | Checks the diff rules and compiles the touched modules. | Sonnet |
| 👀 Reviewer | Confirms, in a fresh context, that the port matches the original fix. | Opus |
| 📝 Reporter | Pushes to your fork and drafts the internal comment, or scores a backtest. | Sonnet |

The branch is named after every LPD it contains, followed by the tag, for example `LPD-70137_LPD-62472_2025.q1.16`.

### Confidence

| Level | Meaning |
|---|---|
| 🟢 **High** | Applied cleanly or with prerequisites only, compiles, and the review found it equivalent. |
| 🟡 **Medium** | Some changes were adapted to the release, but it compiles and the review found it equivalent. |
| 🔴 **Low** | Anything else. Review it closely. |

Anything the Resolver adapted, and any major version change it made backward compatible, is listed in the comment for your review.

### Safeguards

> 🛑 **The agents never:**
>
> - Create a Patcher fix or change a ticket's status.
> - Post a public comment, or an internal one without your approval.
> - Push to `upstream`.
> - Handle LPE fixes.
> - Change `packageinfo` files, which Patcher rejects.

### Requirements

- A liferay-portal-ee clone with `upstream` pointing at `liferay/liferay-portal-ee` and `origin` at your fork.
- A Jira API token for `liferay.atlassian.net`.
