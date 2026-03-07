# collaborating-with-codex

[中文] | [English](README.en.md)

这是一个从 [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook) 里拆出来的独立桥接仓，聚焦一件事：
**把当前工作流里的主执行者，接到第二个 Codex CLI 会话上，让它做原型、调试、review 或第二意见。**

它不是“多 agent 平台”，而是一层很薄、但很实用的桥：负责把 prompt 发给另一个 Codex CLI，会话间用 `SESSION_ID` 继续，输出保持结构化 JSON。

## 适用场景

- 想让第二个 Codex CLI 会话给第二意见
- 想把 patch review、debug、原型尝试交给另一个 Codex 先看一遍
- 想保留多轮 session，而不是每次都从零开始

## 仓库内容

- [`SKILL.md`](SKILL.md)：skill 入口说明
- [`scripts/codex_bridge.py`](scripts/codex_bridge.py)：实际桥接脚本
- [`LICENSE`](LICENSE)：当前公开版本随附的许可证文件

## 快速开始

```bash
python scripts/codex_bridge.py --cd "/path/to/project" --PROMPT "Analyze the authentication flow"
```

多轮继续：

```bash
python scripts/codex_bridge.py --cd "/path/to/project" --SESSION_ID "<session_id>" --PROMPT "Now propose a minimal patch"
```

## 使用前提

- 你本机已经安装并可调用 `codex` CLI
- 你理解审批、沙箱与外部模型调用仍由 Codex CLI 本身负责
- 你接受这个桥接层依赖 Codex CLI 当前的 JSON 事件格式

## 这不是它要做的事

- 不替你做最终验证
- 不保证跨所有 Codex CLI 版本都完全稳定
- 不应该被包装成“默认绝对安全”的自动化平台

## 关联主仓

- 主仓首页：<https://github.com/cnfjlhj/ai-collab-playbook>
- 主文章：<https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md>
