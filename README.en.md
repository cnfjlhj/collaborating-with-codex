# collaborating-with-codex

[中文](README.md) · English

The first request succeeded, but the response got lost. Will your new retry logic run the same operation twice?

Send that question to a second Codex CLI session with [codex_bridge.py](scripts/codex_bridge.py). It can read the project, return a JSON response and take a follow-up question. You can then check its diagnosis with a local test.

## Get a second review

Use Python 3.8 or later and make sure you can run an authenticated `codex` from your terminal. Run the bridge from this checkout and point `--cd` at the project under review.

```bash
python3 scripts/codex_bridge.py --cd "/path/to/project" \
  --PROMPT "Read git diff. If a lost response triggers a retry, which operations could run twice? Cite the files and explain."
```

On success, read the reply in `agent_messages`. Copy the returned `SESSION_ID` into the next call to keep the same context.

```bash
python3 scripts/codex_bridge.py --cd "/path/to/project" \
  --SESSION_ID "<session-id>" \
  --PROMPT "Suggest a minimal regression test for the most likely failure you found. Return a diff only."
```

## Calling the bridge from a script

Check `success` first and read `error` on failure. If the CLI runs but the bridge can't extract the session ID or reply, check the event format emitted by your version of `codex exec --json`. Add `--return-all-messages` to inspect the parsed events. Review them for private code and paths before sharing.

The bridge requests the `read-only` sandbox by default. Codex CLI handles permissions, approvals and model calls. Review the proposed diff and run tests in the target project.

[Options and skill instructions](SKILL.md) · [Collaboration notes](https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md)

The bridge script comes from [GuDaStudio/collaborating-with-codex](https://github.com/GuDaStudio/collaborating-with-codex/blob/8772527fcc2bf68706749b4f12014662e9ee582c/scripts/codex_bridge.py) under the [MIT license](LICENSE). This repository collects the workflow used in [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook).
