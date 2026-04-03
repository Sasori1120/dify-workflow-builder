---
name: dify-workflow-builder
description: Create and debug Dify workflow YAML files from user requirements with strict syntax correctness. Use when users ask to build, modify, fix, or optimize Dify workflows, especially for code node syntax, YAML indentation, node/edge linking, structured output, and import errors.
---

# Dify Workflow Builder

## Purpose

Build production-ready Dify YAML from user requirements, including BOTH:
- **Workflow** apps (`app.mode: workflow`)
- **Chatflow / Chatbox** apps (`app.mode: advanced-chat`)

Priority is always:
- valid YAML structure and indentation
- valid graph node/edge wiring
- executable code node syntax
- consistent variable selectors and output schemas
- iterative improvement from feedback and debug evidence

## Default Output Contract

When generating YAML, always provide:
1. One complete `.yml` file (**workflow OR chatflow**, matching the user's target).
2. A short "validation report" covering:
   - YAML parse status
   - node/edge integrity status
   - code node contract status (inputs/outputs/main return keys)
3. A "known risks" list if any assumptions were made.

## Workflow Generation Process

### Step 1 - Requirement normalization

Convert user intent into this minimal spec before writing YAML:
- app goal
- input variables (name/type/required/max_length)
- node plan (start/llm/code/tool/if-else/end)
- branching rules (if any)
- final outputs
- model/tool constraints

If requirements are incomplete, use conservative defaults and note assumptions.

### Step 2 - Graph plan first, YAML second

Design node map first:
- Define all nodes with unique string IDs.
- Define each node `data.type` first (`start`, `llm`, `code`, `tool`, `if-else`, `end`).
- For **chatflow**, the final node is typically `data.type: answer` (not `end`).
- Define branch handles explicitly:
  - normal flow: `sourceHandle: source`
  - if node true branch: `sourceHandle: 'true'`
  - if node false branch: `sourceHandle: 'false'`
  - classifier/custom branches: use exact handle name configured in source node

Then write YAML.

### Step 3 - YAML structure rules (hard rules)

Always preserve the **top-level skeleton style that matches an existing successful template** in the repo/user-provided file.

Common skeleton (workflow or chatflow):

```yaml
app:
  ...
dependencies:
  ...
kind: app
version: 0.3.0|0.4.0 (preserve the template’s value)
workflow:
  conversation_variables: []
  environment_variables: []
  features:
    ...
  graph:
    nodes:
      ...
    edges:
      ...
```

Hard formatting rules:
- 2-space indentation only; no tabs.
- List items aligned directly under parent list key.
- Keep node IDs quoted as strings (`'1766987923237'` style).
- Keep edge fields complete: `id/source/sourceHandle/target/targetHandle/type`.
- Use stable key ordering inside node and edge objects to reduce merge/debug noise.

### Step 3.1 - Choose the right template first (prevent “empty nodes”)

Before generating a NEW YAML:
- Search the repo for one or more **importable, successful** YAML templates matching the target app mode.
- Copy the same field shape (top-level keys, node wrappers, `type: custom`, `data.type`, UI fields like `position/width/height`, etc.).

For **chatflow/chatbox**, use the template:
- `diagnose report creater/chat for you.yml`
It is a minimal `advanced-chat` skeleton: Start → LLM → Answer.

### Step 4 - Node authoring rules

#### 4.1 Start node
- `data.type: start`
- all input variables declared under `data.variables`
- each variable has `label`, `type`, `variable`, `required`, and size limits

#### 4.2 LLM node
- Prefer structured output for machine-readable downstream nodes.
- Keep `prompt_template` with explicit `system` and `user`.
- If structured output is enabled, required keys must match downstream selectors.

#### 4.2.1 Structured output schema compatibility (CRITICAL)

Dify “structured output” ultimately maps to the underlying model provider’s schema validation.
There are **two incompatible schema styles** you must choose between:

| Model provider in YAML (`data.model.provider`) | Typical error signature | Schema style to use | `type` examples |
|---|---|---|---|
| `langgenius/azure_openai/azure_openai` (OpenAI/Azure) | `Invalid schema for response_format... 'STRING' is not valid...` | **Standard JSON Schema** | `object`, `string`, `number`, `integer` |
| `langgenius/gemini/google` (Gemini/Google) | `Input should be 'STRING', 'NUMBER', ...` | **Google-style enum types** | `OBJECT`, `STRING`, `NUMBER`, `INTEGER` |

Hard compatibility rules:
- Do NOT mix the two styles in one workflow.
- Avoid union types like `['null','number']` (common source of validation failures). Use safe defaults instead:
  - e.g., `avg_time_sec` is always an integer; if missing, set `0`.
- If the user requests “no boolean”: avoid `boolean` outputs; use `string` like `"true"/"false"` if absolutely needed.

Quick fix playbook:
- If you see OpenAI/Azure 400 error mentioning `response_format` and `'STRING' is not valid`:
  - Convert schema `type: STRING/OBJECT/...` → `string/object/...` (lowercase)
  - Keep enums the same
  - Optionally add `additionalProperties: false` for stability
- If you see Gemini/Google validation requiring `STRING/NUMBER/...`:
  - Convert schema `type: string/object/...` → `STRING/OBJECT/...` (uppercase)
  - Remove JSON-Schema-only flags if they break validation (start by removing `additionalProperties: false`)

#### 4.3 Code node (critical)
- Must include:
  - `code_language: python3`
  - `code` containing `def main(...):`
  - deterministic dict return
  - `outputs` schema aligned with return dict keys
  - `variables` mapping upstream selectors to function args

Python code hard rules:
- No syntax errors.
- Import only required modules.
- Handle `None` and malformed JSON defensively.
- Never return keys not declared in `outputs`.
- Never omit keys declared in `outputs` (use safe defaults).

Recommended function contract:

```python
import json
from typing import Any, Dict

def main(payload: Any = None) -> dict:
    data: Dict[str, Any] = {}
    if isinstance(payload, dict):
        data = payload
    elif isinstance(payload, str):
        try:
            parsed = json.loads(payload)
            if isinstance(parsed, dict):
                data = parsed
        except json.JSONDecodeError:
            data = {}

    result = str(data.get(\"result\", \"\") or \"\")
    return {\"result\": result}
```

#### 4.4 If-else node
- `data.type: if-else`
- each case has stable `case_id`
- comparisons and `variable_selector` target existing outputs
- outgoing edges must cover both `'true'` and `'false'` when both paths are required

#### 4.5 End node
- `data.type: end`
- `data.outputs` maps final deliverables from upstream selectors
- `value_type` matches actual source data type

#### 4.6 Answer node (chatflow/chatbox)

For `app.mode: advanced-chat`, the final node is typically:
- `data.type: answer`
- It contains an `answer` template like: `{{#llm.text#}}`

Minimal chatflow chain (recommended):
- Start → LLM → Answer

Use `diagnose report creater/chat for you.yml` as the canonical template for:
- node field shapes
- edge field shapes
- IDs and handle names (`sourceHandle: source`, `targetHandle: target`)

### Step 5 - Edge integrity rules (hard rules)

For every edge:
- `source` node must exist
- `target` node must exist
- `sourceHandle` must be valid for source node type
- `targetHandle` should be `target` unless platform explicitly requires otherwise
- `data.sourceType` equals source node `data.type`
- `data.targetType` equals target node `data.type`

Minimal edge template:

```yaml
- data:
    isInIteration: false
    isInLoop: false
    sourceType: llm
    targetType: code
  id: 1737000000003-source-1737000000004-target
  source: '1737000000003'
  sourceHandle: source
  target: '1737000000004'
  targetHandle: target
  type: custom
  zIndex: 0
```

## Pre-Delivery Validation Checklist

Before returning YAML, run this checklist:

1. YAML validity
- No tab indentation
- No mixed indent width
- No broken quotes
- No accidental multiline escape corruption

2. Graph integrity
- all node IDs unique
- all edge IDs unique
- all edge endpoints exist
- no dangling branch handle
- start can reach at least one end (or one answer node for chatflow)

3. Code-node contract
- `main()` exists
- inputs in `variables` match function args
- outputs keys match returned dict keys
- return data types match declared output types

4. Selector validity
- every `value_selector` references existing `node_id` + output key

5. Structured output alignment
- downstream selectors use keys declared in structured output schema

## Common Failure Patterns To Prevent

- Wrong indentation level under `graph.nodes` or `graph.edges`
- Edge references node ID that does not exist
- If-else node has false branch edge but no matching case logic
- Code node output key mismatch (`outputs.foo` but return `bar`)
- `value_selector` points to `text` while upstream only has `structured_output`
- Mixed structured-output schema styles in one workflow without compatibility checks
- accidental `\n` string escaping corruption in large inline prompts
- Chatflow uses `answer` node, but YAML was generated with `end` node (imports but cannot reply correctly)
- Using Gemini-style schema (`STRING/OBJECT`) with Azure/OpenAI provider (causes 400 `response_format` schema error), or vice versa

## Image-Generation Workflow Special Rules (CRITICAL)

Use these rules whenever the workflow includes **image generation, image QA, redraw, or reference-image passing**.

### A. Keep end-node outputs uniform across branches

If the workflow can end from multiple branches (e.g.:
- keep original
- first-pass QA success
- redraw after QA failure
- redraw still fails QA

), then **every end node must expose the exact same output field names** in the same order.

Recommended pattern:
- always output `url`
- always output `result`

Where:
- `url` = final image URL string
- `result` = plain-text summary string

Do this even when QA fails. Never make one branch output `image_url`, another output `final_url`, and another output `review_result`.

### B. For image-model outputs, extract URL before downstream use

Gemini / image-preview style model nodes often return markdown-like text such as:
- `![](https://...)`
- or plain `https://...`

Do **not** connect this raw `text` directly into downstream QA or end-node outputs if the downstream expects a clean URL.

Instead insert a **code node** immediately after the image model to normalize the output and extract a single clean URL string.

Recommended output key:
- `url`

Typical regex handling should support BOTH:
- markdown image syntax
- plain URL fallback

### C. If a downstream node needs actual image files, add an HTTP request node

If a downstream node needs the image as a **file/blob input** rather than a URL string — especially for:
- visual QA
- second-round redraw
- reference-image passing
- fixed CDN/OSS style references (e.g. IP character image)

— then you should add:
1. image model / code node outputs clean `url`
2. `http-request` node performs `GET {{#upstream.url#}}`
3. downstream LLM consumes `{{#http_node.files#}}`

This is the preferred pattern for passing generated or remote reference images through Dify.

### C.1 Fixed local images cannot be packaged directly inside importable YAML

Do **not** assume a local workspace file such as:
- `IP人物/男生.jpg`
- `IP人物/女生.jpg`

can be embedded directly into a Dify-importable `.yml` as a reusable binary asset.

In normal Dify workflows, fixed reference images should come from one of these sources:
1. a public/stable direct URL (preferred)
2. a workflow input file variable supplied at runtime

If the user says they only have local JPG/PNG files and **no storage URL yet**, be explicit:
- the workflow structure can be prepared now
- but truly fixed reusable reference-image nodes still need accessible URLs later

Do not pretend the YAML alone can carry those binary files.

### D. Distinguish URL passing vs file passing

Use this rule strictly:
- if downstream only needs a link to return or log → pass `url`
- if downstream needs to *see* or *use* the image content → pass `files` from an `http-request` node

Do not assume a model can reliably inspect a remote URL string without first converting it into files when the template/workflow pattern expects files.

### E. Image-QA workflows should be practical, not perfectionist

For workflows that do:
- generate image
- QA image
- optionally redraw once

Prefer this bounded loop:
1. first generation
2. first QA
3. if fail: generate concise fix instruction
4. one targeted redraw
5. final QA
6. output unified `url` + `result` regardless of final pass/fail

Avoid unbounded automatic multi-round redraw loops unless the user explicitly requests them.

### F. Screenshot / keep-original branches need a URL strategy

If one branch keeps the original image unchanged, but the workflow contract still requires a final `url`, then you must define a clear source for that URL.

Recommended options:
- require an `original_image_url` input variable
- or document that `url` may be empty when the source was uploaded locally and no reusable URL exists

Do not leave this undefined.

### G. Model selection guidance for mixed text + image workflows

When the user specifies a split such as:
- text parsing / routing / QA with Azure/OpenAI
- image generation with Gemini

Then keep the responsibilities separated:
- routing / parsing / QA / fix-instruction nodes → Azure/OpenAI text model
- image generation / redraw nodes → Gemini image-capable model

If structured output is used on Azure/OpenAI nodes, use lowercase JSON Schema types.
For Gemini image-generation nodes, usually prefer plain text output plus URL extraction instead of forcing structured output.

## Done Criteria

A YAML delivery is \"done\" only if:
- YAML can be parsed
- graph has no broken links
- code node contracts are internally consistent (if any)
- end/answer outputs are traceable to upstream nodes
- assumptions and residual risks are explicitly listed

