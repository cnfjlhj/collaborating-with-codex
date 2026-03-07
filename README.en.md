# collaborating-with-codex

[中文](README.md) | English

This is a standalone spin-out from [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook), focused on one thing:
**bridging a primary workflow to a second Codex CLI session for prototyping, debugging, patch review, and second-opinion collaboration.**

It is not a full multi-agent platform. It is a thin bridge that sends a prompt to another Codex CLI session, keeps the conversation alive via `SESSION_ID`, and returns structured JSON.

## When to Use It

- You want a second Codex CLI session to review or challenge your current approach
- You want to hand off debugging, prototyping, or patch review to another Codex session first
- You want a multi-turn collaboration flow instead of one-shot prompts

## Repository Contents

- [`SKILL.md`](SKILL.md): the skill entry point
- [`scripts/codex_bridge.py`](scripts/codex_bridge.py): the bridge script
- [`LICENSE`](LICENSE): the license file shipped with the current public version

## Quick Start

```bash
python scripts/codex_bridge.py --cd "/path/to/project" --PROMPT "Analyze the authentication flow"
```

Continue the same session:

```bash
python scripts/codex_bridge.py --cd "/path/to/project" --SESSION_ID "<session_id>" --PROMPT "Now propose a minimal patch"
```

## Preconditions

- `codex` CLI is installed and available in your `PATH`
- You understand that approvals, sandboxing, and external model execution are still provided by Codex CLI itself
- You accept that this bridge depends on the current Codex CLI JSON event shape

## What It Does Not Try to Do

- It does not replace final local verification
- It does not promise perfect stability across all Codex CLI versions
- It should not be presented as a default-safe autonomous platform

## Origin

- Main repo: <https://github.com/cnfjlhj/ai-collab-playbook>
- Main article: <https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md>
