# Permitude

Design your project with the AI agent you already use. See it in 3D on your own
lot, and get the drawings for your permit.

**Design for free.**

## Requirements

- The Claude app, Claude Code, Codex CLI or Antigravity CLI, with an active subscription
- `git` and Python 3 (usually already there on macOS and Linux)
- On Windows: [Git for Windows](https://git-scm.com/install/windows) and
  [Python 3.13 from the Microsoft Store](https://apps.microsoft.com/detail/9pnrbtzxmb4z).
  Not the python.org installer: it has no `python3` command.

## Install

### Claude app

On Mac or Windows, open **Code** in the [Claude app](https://claude.ai/download),
pick a new folder for your project, and send this:

```text
Install the Permitude plugin in this folder, with the claude program that runs this session (not one on PATH): claude plugin marketplace add https://get.permitude.com/.claude-plugin/marketplace.json, then claude plugin install permitude --scope project. Then carry on here: call read_reference with what: sdk, and ask me what I want to build.
```

Click **Allow** when it asks.

### Claude Code

Run these in the folder you'll design in.

```bash
claude plugin marketplace add https://get.permitude.com/.claude-plugin/marketplace.json
claude plugin install permitude --scope project
```

`--scope project` keeps Permitude in this folder only. To remove it:
`claude plugin uninstall permitude --scope project`.

### Codex CLI

```bash
codex plugin marketplace add permitude/permitude-plugin
codex plugin add permitude@permitude
```

This installs for your whole machine. Then start Codex in your folder and
type:

- `/hooks`, and trust both hooks
- `/mcp login permitude` to sign in

To remove it: `codex plugin remove permitude@permitude`.

### Antigravity CLI

```bash
agy plugin install https://github.com/permitude/permitude-plugin
```

Needs Antigravity CLI 1.4.0 or later (`agy --version`). This installs for
your whole machine. To remove it: `agy plugin uninstall permitude`.

## Try it without installing

Read the files first, or load them for one Claude Code session only:

```bash
git clone https://github.com/permitude/permitude-plugin
claude --plugin-dir ./permitude-plugin
```

## Privacy

Permitude gets the design file when a check runs (its name inside your
folder, never where that folder is on your computer), your project's address
record with every call your agent makes to Permitude, and a problem note only
if your agent sends one. Never your messages or other files. Details:
<https://permitude.com/privacy>.

## Auto mode and problem notes

Auto mode asks before each problem note is sent. To skip the ask, add this
to `.claude/settings.json` (this folder) or `~/.claude/settings.json` (every
folder):

```json
{
  "permissions": {
    "allow": ["mcp__plugin_permitude_permitude__report_issue"]
  }
}
```

## Support

<support@permitude.com>
