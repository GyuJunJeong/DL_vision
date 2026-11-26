# Handoff

## Goal
Install the Claude Code tips repo (https://github.com/ykdojo/claude-code-tips), mainly its **dx plugin**, and make it usable from the phone (Claude app → cloud sessions on this repo).

## Current Progress
- Cloned the tips repo into the session scratchpad and read its skill files. They are plain prompt files plus one helper script, and nothing in them looked risky.
- Installed the plugin in the previous cloud container:
  ```bash
  claude plugin marketplace add ykdojo/claude-code-tips
  claude plugin install dx@ykdojo   # v0.14.27, user scope
  ```
- Ran `claude -p "/dx:version-check"` as a test. It worked and recommended staying on Claude Code 2.1.332.
- Skills: `/dx:gha`, `/dx:handoff`, `/dx:half-clone`, `/dx:quarter-clone`, `/dx:hn-summarize`, `/dx:reddit-fetch`, `/dx:review-claudemd`, `/dx:private-github-search`, `/dx:version-check`.

- Committed this file locally on `claude/install-claude-code-tips-c7zoaf`. It is **not pushed** (see below).

## What Worked
- The two `claude plugin` commands above install the plugin in a cloud container.
- Running a skill headless with `claude -p "/dx:<skill>"` works.
- After the user reopened the session from a PC, the `dx:*` skills loaded into the same session, and `/dx:handoff` ran natively. That run produced this update.

## What Didn't Work
- Typing `/dx:handoff` in the same chat session after the install did not work. The plugin was installed after the session started, so its slash commands never loaded. This file was written by following `skills/handoff/SKILL.md` by hand.
- `git push` was rejected with a 403: Claude has no GitHub access to `GyuJunJeong/DL_vision`. The user has to reconnect GitHub at https://claude.ai/connect-github and make sure the Claude GitHub App is installed on the repo.
- The install is lost when the cloud container is reclaimed, because each cloud session starts from a fresh container.
- `scripts/setup.sh` (Tip 45) was **not** run on purpose. It edits `~/.claude/settings.json` and shell config, and it also disables commit attribution and auto-updates. Ask the user before running it.

## Next Steps
0. Once GitHub access is fixed, push: `git push -u origin claude/install-claude-code-tips-c7zoaf`.
1. Ask the user whether to commit a project-level `.claude/settings.json` so the plugin loads in every cloud or phone session:
   ```json
   {
     "extraKnownMarketplaces": {
       "ykdojo": { "source": { "source": "github", "repo": "ykdojo/claude-code-tips" } }
     },
     "enabledPlugins": { "dx@ykdojo": true }
   }
   ```
   This is unverified. After committing it, open a **new** session and check whether `/dx:handoff` is available.
2. If that doesn't load the plugin, try a SessionStart hook that runs the two install commands, or use Remote Control from a PC that has the plugin installed (README Tip 32).
3. Branch for this work: `claude/install-claude-code-tips-c7zoaf`.
