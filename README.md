# collaborating-with-codex

中文 · [English](README.en.md)

改完一段重试逻辑，最想找人帮忙看的一点是，第一次请求其实已经成功、只丢了响应，第二次会不会把同一件事做两遍？

用 [codex_bridge.py](scripts/codex_bridge.py) 可以把这个问题交给另一个 Codex CLI 会话。它能读同一个项目，返回一段 JSON。你可以接着追问，把判断留给本地测试。

## 请它看一次改动

准备好 Python 3.8 或更新版本，确认终端里能直接运行已登录的 `codex`。在本仓库下执行，把 `--cd` 指向待审查的项目。

```bash
python3 scripts/codex_bridge.py --cd "/path/to/project" \
  --PROMPT "读一下 git diff。如果响应丢失后触发重试，哪些操作可能重复执行？给出文件和依据。"
```

成功时，`agent_messages` 是回复正文，`SESSION_ID` 是下次接着聊要用的 ID。把下面的占位符换成这个值。

```bash
python3 scripts/codex_bridge.py --cd "/path/to/project" \
  --SESSION_ID "<session-id>" \
  --PROMPT "针对刚才最可能出错的分支，给一个能复现它的最小测试。只返回 diff。"
```

## 接入脚本时

先判断 `success`，失败时读 `error`。如果命令行能正常运行，桥接脚本却拿不到 ID 或回复，检查当前版本的 `codex exec --json` 事件格式。排查时加 `--return-all-messages` 能看到解析到的事件，分享前注意检查其中的代码和路径。

脚本默认请求 `read-only` 沙箱，实际权限、审批和模型调用由 Codex CLI 处理。拿到建议后，检查 diff，并在目标项目里跑测试。

[完整参数与 skill 用法](SKILL.md) · [协作笔记](https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md)

桥接脚本来自 [GuDaStudio/collaborating-with-codex](https://github.com/GuDaStudio/collaborating-with-codex/blob/8772527fcc2bf68706749b4f12014662e9ee582c/scripts/codex_bridge.py)，保留 [MIT 许可及原作者署名](LICENSE)。本仓库整理自 [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook) 中的用法。
