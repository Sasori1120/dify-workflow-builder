# dify-workflow-builder

A [Claude Code](https://claude.com/claude-code) skill for building production-ready [Dify](https://dify.ai) workflow YAML files.

## What it does

This skill helps you create, debug, and optimize Dify workflow/chatflow YAML files directly from natural language requirements. It handles:

- **Workflow** apps (`app.mode: workflow`) and **Chatflow** apps (`app.mode: advanced-chat`)
- Correct YAML structure, indentation, and node/edge wiring
- Code node syntax validation (Python `main()` contract)
- Structured output schema compatibility (OpenAI/Azure vs Gemini/Google)
- Image-generation workflow patterns (URL extraction, file passing, QA loops)
- Pre-delivery validation checklist

## Install

```bash
claude skill add --from https://github.com/YOUR_USERNAME/dify-workflow-builder
```

After installing, just ask Claude Code to build a Dify workflow and the skill will activate automatically.

## Manual Install

Copy the skill files to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/dify-workflow-builder
cp SKILL.md examples.md ~/.claude/skills/dify-workflow-builder/
```

## Usage Examples

Once installed, you can ask Claude Code things like:

- "帮我搭一个 Dify workflow，输入问题，经过 LLM 和代码节点处理后输出结果"
- "Build a Dify chatflow with Start -> LLM -> Answer"
- "Create a Dify workflow with if-else branching for QA review"
- "Fix my Dify YAML import error"
- "Add structured output to my Dify LLM node (Azure OpenAI)"

## Skill Contents

- `SKILL.md` — Core skill definition with all rules, templates, and validation checklists
- `examples.md` — Example workflow patterns (minimal chain, branching QA, chatflow, structured output)

## Key Features

### Automatic Schema Style Detection
Prevents common 400 errors by using the correct schema style:
- **Azure/OpenAI**: lowercase JSON Schema types (`object`, `string`, `number`)
- **Gemini/Google**: uppercase enum types (`OBJECT`, `STRING`, `NUMBER`)

### Image Workflow Support
Built-in rules for image generation workflows including:
- URL extraction from model output
- HTTP request nodes for file passing
- Bounded QA + redraw loops
- Uniform end-node outputs across branches

### Pre-Delivery Validation
Every generated YAML is checked for:
1. YAML parse validity
2. Graph integrity (no broken links)
3. Code node contract consistency
4. Selector validity
5. Structured output alignment

## License

MIT
