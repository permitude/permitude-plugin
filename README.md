# Permitude

Design your project with the AI agent you already use. See it in 3D on your own
lot, and get the drawings for your permit.

**Design for free.**

## Try asking

- "Design a 12 by 16 ft deck on the back of my house, with stairs down to the
  yard. My address is …"
- "Design a 12 ft square deck. I don't have an address yet."
- "I left notes in the studio. Change the design to match."

## Requirements

- The Claude app, Claude Code, Codex CLI or Antigravity CLI, with an active subscription
- `git` and `curl`. `curl` comes with macOS, Linux and Windows 10 or later,
  and `git` is usually already there on macOS and Linux. On Windows, get
  [Git for Windows](https://git-scm.com/install/windows).

In the Claude app, use **Code**. Permitude isn't made for regular chat.

## Install

### Claude app

On Mac or Windows, open **Code** in the [Claude app](https://claude.ai/download),
pick a new folder for your project, and send this:

```text
Install the Permitude plugin in this folder, with the claude program that runs this session (not one on PATH): claude plugin marketplace add https://get.permitude.com/.claude-plugin/marketplace.json, then claude plugin install permitude --scope project. Then carry on here: call read_reference with what: manual, and ask me what I want to build.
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

Run these in the folder you'll design in.

```bash
codex mcp add permitude --url https://mcp.permitude.com/v1/mcp
codex -c sandbox_workspace_write.network_access=true
```

The first line adds Permitude and opens your browser to sign in. If you sign
in later, run `codex mcp login permitude`.

The second starts Codex. Your agent gets files with `curl` and sends your
design with `git`, so Codex must let it reach the internet. To skip `-c …`
next time, add this to `~/.codex/config.toml`:

```toml
[sandbox_workspace_write]
network_access = true
```

This adds Permitude for your whole computer. To remove it:
`codex mcp remove permitude`.

### Antigravity CLI

```bash
agy mcp add permitude https://mcp.permitude.com/v1/mcp
```

This adds Permitude for your whole computer. To remove it:
`agy mcp remove permitude`.

## What your agent runs

The plugin adds Permitude's tools to your agent. It runs nothing on your
computer. Your agent does the work there, with:

- **A CAD tool**, to draw your design. In Claude, that's 3D Builds, made by
  Anthropic. It needs Node 22 or later, and your agent asks before getting it.
  Other agents use the CAD tool they have, or tell you before installing one.
- **`git`**, to copy your design into your folder and send each new version to
  `mcp.permitude.com`.
- **`curl`**, to save files like your permit packet from `mcp.permitude.com`.
  It can also wait there in the background for your next note.

## Privacy

Your agent names your project in each call it makes about it. It sends your
design's files with `git`, under the name you use on Permitude, and never
where that folder is on your computer. It sends a problem note only if it
writes one.
Permitude's tools never ask for your messages or your other files.

Details: <https://permitude.com/privacy>.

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

Found a security problem? Write to the same address, with "Security" in the
subject.
