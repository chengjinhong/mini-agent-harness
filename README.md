# mini-agent-harness

> 从零实现的轻量 Coding Agent Harness —— 一个能自己动手干活的本地 AI Agent（类 Claude Code）。
> 参考开源课程 [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) 的机制拆解，独立实现。

🚧 开发中（WIP）—— 按路线图逐步推进，每完成一个机制勾掉一项。

## 这是什么

给 LLM 一个「运行环境」：工具、权限、上下文、记忆、任务调度。模型负责思考，harness 负责把思考变成行动。

## 功能进度

- [ ] 热身 W1–W3：API 调用、多轮对话、手写 tool use 循环
- [ ] s01 Agent Loop：`while True` + bash 工具
- [ ] s02 Tool Use：工具分发与并发
- [ ] s03 Permission：权限审批管线
- [ ] s04 Hooks：工具前后扩展点
- [ ] s05 TodoWrite：先计划后执行
- [ ] s06 Subagent：上下文隔离的子代理
- [ ] s08 Context Compact：四级上下文压缩
- [ ] s14 MCP Plugin：接入 MCP 外部工具
- [ ] mini RAG：从零实现的检索增强，封装为 MCP 工具
- [ ] 评测：自建评测集 + 消融实验（成功率 / token / 耗时）

## 技术栈

- Python 3.12
- anthropic SDK（Anthropic 兼容协议）
- DeepSeek API

## 快速开始

```bash
python -m venv .venv
.venv/Scripts/python.exe -m pip install anthropic python-dotenv pyyaml
cp .env.example .env   # 填入自己的 API Key 和模型名
.venv/Scripts/python.exe warmup/01_chat.py
```

## Acknowledgements

- [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)（MIT）—— 机制拆解与课程结构参考
- [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) —— 极简实现参考

本项目为独立实现，用于学习与作品展示。
