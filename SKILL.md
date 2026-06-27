---
name: perfect-feishu-doc
description: Use when the user wants Codex to create, update, or polish a Feishu/Lark document with an editable diagram or whiteboard. Trigger for Feishu docs, Lark docs, Feishu whiteboards, editable boards, architecture diagrams, flowcharts, sequence diagrams, mind maps, timelines, topology maps, process maps, infographics, posters, or visual explainers that should be drawn inside a Feishu/Lark document. Also use when another diagram skill needs a live editable Feishu output.
---

# Perfect Feishu Doc

Build polished Feishu/Lark document outputs, with a strong default for editable whiteboard diagrams. The job is end-to-end: understand the diagram, design an import-safe SVG, write it into Feishu, verify the rendered board, and return the live link plus preview.

## Start

1. Identify the target:
   - Existing whiteboard token: update that board.
   - Existing doc URL/token: add or update a whiteboard in that doc.
   - No target and user allows creation: create a new doc with a whiteboard.
   - "Current Feishu doc" but no URL/token: ask for the doc URL or token. The CLI cannot infer the current browser document.

2. Check local tools:
   ```powershell
   lark-cli --version
   lark-cli doctor
   lark-cli auth status
   npx -y @larksuite/whiteboard-cli@^0.2.12 -v
   ```
   Completion: CLI versions are visible and auth status says whether `--as user` can write.

3. Read official local Lark instructions before writing:
   ```powershell
   lark-cli skills read lark-shared
   lark-cli skills read lark-doc
   lark-cli skills read lark-doc references/lark-doc-xml.md
   lark-cli skills read lark-doc references/lark-doc-create.md
   lark-cli skills read lark-doc references/lark-doc-update.md
   lark-cli skills read lark-doc references/lark-doc-whiteboard.md
   lark-cli skills read lark-whiteboard
   lark-cli skills read lark-whiteboard references/lark-whiteboard-update.md
   ```
   Completion: current CLI syntax, supported XML/SVG forms, and auth requirements are known from the installed tools.

## Plan The Board

Pick the diagram grammar from the content:

- Architecture or topology: layered system map with grouped boundaries and directional connectors.
- Flowchart or process: left-to-right or top-to-bottom steps with decisions and terminal states.
- Sequence: vertical lanes with ordered messages.
- Timeline or roadmap: chronological axis with milestones.
- Mind map or concept map: central topic, radial or clustered branches.
- Comparison or matrix: rows/columns with consistent scale and labels.
- Infographic or poster: editorial hierarchy, fewer elements, stronger visual rhythm.

If the content, audience, or visual style is unclear, ask one short question. If the user wants speed or gives enough detail, choose a professional balanced style without asking.

For polished, beautiful, branded, poster-like, infographic, or style-specific requests, read [references/beautiful-whiteboard-style.md](references/beautiful-whiteboard-style.md) before drawing. Read only that reference unless a specific external style skill is explicitly requested.

You may invoke another diagram skill for structure, such as Mermaid or a technical-graph skill, then rewrite the result into Feishu-safe SVG before publishing.

## SVG Rules

Use a self-contained SVG. Keep it editable and Feishu-native:

- Use real `<text>` and `<tspan>` labels.
- Prefer `<rect>`, `<circle>`, `<ellipse>`, `<line>`, and connector `<polyline>`.
- Use `marker-end` or `marker-start` on lines/connectors for arrows.
- Avoid `font-family`; Feishu uses its own board font.
- Avoid gradients, filters, blur, masks, clip paths, patterns, alpha opacity, and decorative organic paths.
- Avoid polygon or freeform path arrowheads; they flatten or render roughly.
- Use solid lighter hex colors instead of opacity.
- Leave generous padding for CJK text; wrap long labels with `<tspan>`.
- Put only artifact content on the board. Do not print the user's prompt, file paths, source notes, style name, process notes, or tool metadata on the canvas.

Completion: every visible item is a useful artifact element, arrows are native connectors, and no forbidden SVG feature is needed for meaning.

## Windows Encoding Rule

Do not pipe SVG/XML containing Chinese or CJK text through PowerShell stdin or a PowerShell pipeline. It can corrupt labels into question marks inside Feishu.

Write SVG/XML as a UTF-8 file and pass it by file reference. On Windows, call `cmd /c lark-cli.cmd` when using `--source @file.svg` so PowerShell does not interpret `@file`:

```powershell
cmd /c lark-cli.cmd whiteboard +update --whiteboard-token <WHITEBOARD_TOKEN> --input_format svg --source @diagram.svg --overwrite --as user --json
```

For document XML content, prefer a file-based `--content @relative-file.xml` pattern when the local CLI docs support it. Keep file references relative to the current working directory when required.

Completion: the exact UTF-8 SVG/XML file on disk is what the CLI receives; no CJK payload crossed a PowerShell pipe.

## Auth

Prefer user-owned writes:

```powershell
--as user
```

If user auth is missing, start the user login flow and return the URL/QR for authorization:

```powershell
lark-cli auth login --domain docs --no-wait --json
lark-cli auth qrcode <verification_url> --output .\lark-auth-qr.png
lark-cli auth login --device-code <device_code>
```

Completion: `lark-cli auth status` shows the user is ready, or the final answer clearly states that authorization blocks the write.

## Validate And Publish

Validate local SVG syntax:

```powershell
python -c "import sys, xml.etree.ElementTree as ET; ET.parse(sys.argv[1]); print('ok')" diagram.svg
```

Render and check locally when possible:

```powershell
npx -y @larksuite/whiteboard-cli@^0.2.12 -i diagram.svg -o diagram.png -f svg
npx -y @larksuite/whiteboard-cli@^0.2.12 -i diagram.svg -f svg --check
```

Inspect the image and fix text overflow, tight padding, overlaps, clipping, wrong arrows, and blank output. Apply small targeted SVG edits; do not regenerate the whole SVG for local layout fixes.

After writing to Feishu, export a live preview:

```powershell
lark-cli whiteboard +query --whiteboard-token "<WHITEBOARD_TOKEN>" --output_as image --output .\lark-whiteboard-preview --overwrite --as user --json
```

Inspect the preview. Check that the board is not blank, CJK text is not corrupted, labels do not overlap, arrows point correctly, and all requested diagram elements are present. For text color, trust the live board or raw output more than PNG export.

## Finish

Return:

- Feishu doc URL or token.
- Whiteboard token when available.
- Local preview image path when exported.
- The chosen diagram grammar and style, briefly.
- Any auth, permission, unsupported-element, or preview limitation.

Do not claim completion until the write succeeds and a preview or equivalent live verification has been checked.
