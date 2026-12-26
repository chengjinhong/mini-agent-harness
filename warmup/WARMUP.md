# 热身阶段任务书（W1–W3）

目的：把 Python 写熟、调通 DeepSeek API、亲手写一次 tool use 循环，为 s01 打地基。
热身练习不写进简历，只是练手。

规则：
- 必须自己敲，不要复制参考仓库的代码。
- 卡住超过 10 分钟就喊我（把报错/你写到哪一步发我），不要死磕。
- 每完成一个发我 review，通过后再做下一个。

运行方式（在 `harness/` 目录下）：
```
.venv/Scripts/python.exe warmup/01_chat.py
```

---

## W1 最小多轮对话 —— `warmup/01_chat.py`

**目标**：用 anthropic SDK 调通 DeepSeek，写一个命令行多轮聊天。

**要求**：
1. 用 `python-dotenv` 读取 `harness/.env` 里的 `ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`MODEL_ID`
2. 创建 `client = Anthropic(base_url=...)`
3. 用一个 `while True` 循环：
   - `input()` 读用户输入；输入 `exit` / `quit` 就退出；空输入跳过
   - 把用户消息加进 `messages`
   - 调 `client.messages.create(model=..., max_tokens=1024, messages=messages)`
   - 从 `response.content` 里取出文本并打印
   - 把助手回复加进 `messages`（要用 `response.content` 整体，不要自己拼字符串）
4. 退出时打印本次会话累计的 input_tokens / output_tokens（在每次响应的 `response.usage` 里）
5. API Key 只放在 `.env` 里，不要写进代码

**验收**：
- 连续聊 3 轮：第 1 轮说"我叫小明，在学 Python"，第 2 轮问"我叫什么？在学什么？"——能答对（证明历史消息在累积）
- 输入 `exit` 后打印出累计 token 数

**提示（真卡住再看）**：
- SDK 调用参考：`response = client.messages.create(model=MODEL, max_tokens=1024, messages=messages)`
- 回复是若干 block 组成的列表：`text = "".join(b.text for b in response.content if b.type == "text")`
- 如果 DeepSeek 返回了思考块（`thinking` 类型），只打印 `text` 就行
- 遇到 "model not found" 之类的报错：把报错发我，或去 DeepSeek 控制台确认 v4.1 的模型 id

---

## W2 工具调用（预告）—— `warmup/02_tools.py`

给聊天加一个工具（比如 `get_time` 查当前时间，或 `calc` 算加减乘除），手写一遍：
模型返回 `tool_use` → 你执行 → 把 `tool_result` 按 `tool_use_id` 配对塞回去 → 模型继续 → 直到不再调工具。
做完 W1 我再发详细要求。

## W3 多工具 + 错误处理（预告）—— `warmup/03_multi_tools.py`

两个工具 + 工具执行失败时把错误信息返回给模型 + 一次响应里多个工具调用。
