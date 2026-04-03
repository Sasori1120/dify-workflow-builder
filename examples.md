# Examples

## Example 1 - 最小可运行链路

需求：输入 `question`，经 LLM + Code 处理后输出 `result`。

关键节点顺序：
- Start -> LLM -> Code -> End

关键检查点：
- `Code.main(question: str)` 参数名必须和 `variables.variable` 对齐
- `outputs.result` 必须在 `return {"result": ...}` 中出现
- Edge 的 `sourceType/targetType` 必须分别等于 `llm/code`

## Example 2 - 带分支的质检流程

需求：如果 `usability=1` 直接结束，否则走修复链路。

关键节点顺序：
- Start -> LLM(生成) -> LLM(质检) -> If-Else
- true -> End(pass)
- false -> LLM(修复) -> End(repair)

关键检查点：
- If 节点有 `cases` 且比较字段存在
- Edge 使用 `sourceHandle: 'true'` 和 `sourceHandle: 'false'`
- 两个 End 的输出字段都能从上游追溯到真实节点输出

## Example 3 - Chatflow(Chatbox) 最小可用链路（advanced-chat）

需求：搭一个“聊天框”应用（不是 workflow），用户一句话 → 模型回复一句话。

推荐直接以模板 `diagnose report creater/chat for you.yml` 为骨架（Start → LLM → Answer）。

关键检查点：
- `app.mode: advanced-chat`
- 最后节点是 `data.type: answer`，并且 `answer: '{{#llm.text#}}'`
- Edge 仍使用 `sourceHandle: source` 与 `targetHandle: target`
- Chatflow 通常不需要 `structured_output`（除非你要强结构化）

## Example 4 - structured_output schema 风格切换（按 provider）

需求：同样的结构化输出，在不同模型 provider 下避免 400 校验错误。

规则（只记这一句就够）：
- **Azure/OpenAI**：schema 用标准 JSON Schema（`type: object/string/number/integer` 小写）
- **Gemini/Google**：schema 用 Google-style（`type: OBJECT/STRING/NUMBER/INTEGER` 大写）

典型报错与修复：
- 看到 `Invalid schema for response_format... 'STRING' is not valid...` → 说明你把 **大写 schema** 给了 OpenAI → 改小写
- 看到 `Input should be 'STRING', 'NUMBER', ...` → 说明你把 **小写 schema** 给了 Gemini → 改大写（必要时移除 `additionalProperties: false`）

