# Perfect Feishu Doc

`perfect-feishu-doc` is a Codex skill for creating polished, editable Feishu/Lark document diagrams. It is designed as the default entry point when a user asks an agent to draw architecture diagrams, flowcharts, sequence diagrams, topology maps, timelines, mind maps, process maps, infographics, or visual explainers inside a Feishu/Lark document.

The skill focuses on end-to-end delivery:

- choose the right diagram grammar for the content
- generate Feishu-safe editable SVG
- preserve Chinese/CJK labels on Windows
- write the diagram into a Feishu/Lark document or whiteboard with `lark-cli`
- export and inspect a preview before claiming completion
- apply polished whiteboard styling when the user asks for a beautiful or branded result

## When Agents Should Use This Skill

Use this skill when the task mentions any of the following:

- Feishu docs, Lark docs, Feishu document, Lark document
- Feishu whiteboard, Lark whiteboard, editable board
- drawing a diagram in Feishu
- architecture diagram, flowchart, sequence diagram, topology map
- timeline, roadmap, mind map, concept map, process map
- infographic, poster, visual explainer
- Chinese-language requests such as drawing or updating diagrams in a Feishu document

If another diagram skill produces structure first, this skill should still be used for the final Feishu/Lark editable-board delivery step.

## What Makes It Useful

Feishu/Lark whiteboards accept SVG, but not every SVG imports as a clean editable board. This skill keeps the agent on the safe path:

- text remains real `<text>` / `<tspan>`
- arrows use native connector markers instead of hand-drawn arrowheads
- unsupported visual effects are avoided
- CJK text is passed through UTF-8 files instead of PowerShell pipes
- preview export is required before the task is considered done

It also includes a compact style reference adapted from `beautiful-feishu-whiteboard`, covering polished palettes and Feishu whiteboard medium rules.

## Installation

Copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\perfect-feishu-doc "$env:USERPROFILE\.codex\skills\perfect-feishu-doc"
```

Or clone directly:

```powershell
git clone https://github.com/<your-user>/perfect-feishu-doc "$env:USERPROFILE\.codex\skills\perfect-feishu-doc"
```

Restart Codex or open a new session so the skill list reloads.

## Requirements

- Codex with local skills enabled
- Node.js available for `npx`
- `lark-cli` from `@larksuite/cli`
- authenticated Feishu/Lark user access
- `@larksuite/whiteboard-cli`, used through `npx`

Typical setup:

```powershell
npm install -g @larksuite/cli
lark-cli doctor
lark-cli auth status
npx -y @larksuite/whiteboard-cli@^0.2.12 -v
```

## Example Prompts

```text
Use $perfect-feishu-doc to draw a Kafka cluster architecture diagram in my Feishu document.
```

```text
Create a polished editable Feishu whiteboard showing this payment flow as a flowchart.
```

```text
Draw a sequence diagram in Feishu for the login and token refresh process.
```

```text
Turn these notes into a beautiful Feishu infographic, professional and easy to edit.
```

## Repository Layout

```text
perfect-feishu-doc/
  SKILL.md
  agents/
    openai.yaml
  references/
    beautiful-whiteboard-style.md
```

`SKILL.md` is the operational workflow. `agents/openai.yaml` enables implicit invocation in compatible Codex environments. `references/beautiful-whiteboard-style.md` is loaded only when the task needs polished styling.

## Attribution

The styling reference incorporates ideas and Feishu SVG medium rules adapted from the public `zarazhangrui/beautiful-feishu-whiteboard` project. This repository keeps those ideas focused on Codex-style Feishu document delivery.
