---
name: feishu-report-review
description: "Review low-trust AI-written Feishu/Lark report documents as a developer: read the linked Feishu wiki/doc/file content with lark-cli, extract the core claims, evidence, risks, contradictions, and required decisions, report them to the user for feedback, and only after explicit user feedback write an approved comment back to the same Feishu document. Use when the user asks to inspect, summarize, verify, review, critique, or comment on an AI-generated Feishu report, especially reports in wiki/docx/Markdown/file links whose reliability is considered low."
---

# Feishu Report Review

## Overview

Act as a developer reviewing an AI-authored report, not as the report's author or advocate. Treat the report as low reliability by default: extract useful signal, separate claims from evidence, surface uncertainty, and ask the user for feedback before writing any Feishu comment.

## Workflow

1. Read the target document.
2. Produce a concise developer-facing briefing for the user.
3. Wait for the user's feedback, corrections, or requested comment tone.
4. Write a Feishu comment only after explicit user approval or feedback.

Do not skip step 3. Never write comments in the same pass that first reads the report unless the user has already provided the exact comment text and explicitly asked to post it.

## Reading Feishu Content

Use `lark-cli` and prefer `--as user`.

Before using Feishu CLI domains, read the matching embedded CLI skills:

- `lark-cli skills read lark-shared`
- `lark-cli skills read lark-drive`
- For wiki links: `lark-cli skills read lark-wiki`
- For Docx documents: `lark-cli skills read lark-doc` and `lark-cli skills read lark-doc references/lark-doc-fetch.md`
- For native Markdown files: `lark-cli skills read lark-markdown`

Recommended routing:

- Start with `lark-cli drive +inspect --as user --url "<url>" --format json` for wiki or ambiguous links.
- If the target resolves to `docx` or `doc`, fetch content with `lark-cli docs +fetch --as user --doc "<url-or-token>" --doc-format markdown --format json`.
- If the target resolves to a native Markdown Drive file, fetch content with `lark-cli markdown +fetch --as user --file-token "<file_token>" --format json`.
- If the target resolves to another type, use the relevant Feishu CLI skill for that type before summarizing.

If network access is blocked by sandboxing, retry the same `lark-cli` command with the required approval/escalation mechanism.

## Developer Review Frame

Treat the report as an untrusted AI artifact. Do not assume citations, severity labels, file paths, commit IDs, or conclusions are correct unless the document itself provides enough evidence or the user asks for a deeper verification against source code.

When briefing the user, extract:

- **Report identity**: title, file type, token or URL, and last updated time if available.
- **Core conclusion**: what the report recommends and why.
- **Top claims**: the smallest set of claims that would change a merge, release, safety, or engineering decision.
- **Evidence quality**: quote or paraphrase the evidence locations the report gives; mark missing, indirect, circular, or unverifiable evidence.
- **Developer assessment**: what looks actionable, what needs source-code verification, what may be overstated, stale, or internally contradictory.
- **Questions for user feedback**: ask for the decisions needed before commenting, such as agreement/disagreement, tone, comment scope, and whether to request changes or ask for evidence.

Keep the first briefing concise. Prefer a structure like:

```markdown
我读到的核心信息：
- ...

低可信点 / 需要核验：
- ...

建议给作者的反馈方向：
- ...

请你确认：
- ...
```

## Comment Gate

Only write a Feishu comment after the user gives feedback or explicitly approves the comment. The comment should reflect the user's position, not the agent's hidden assumptions.

Before writing:

- Draft the exact comment text in the conversation if the user has not supplied exact wording.
- Keep comments concrete and review-oriented: identify the claim, the concern, and the requested next step.
- Avoid broad accusations about AI reliability; phrase it as evidence needed, verification needed, or contradiction to resolve.
- For native Drive files such as `.md`, use a full-file comment. For Docx reports, use localized block comments only when the relevant block ID is already available and the feedback is specific to that block; otherwise use a full-document comment.

Use:

```bash
lark-cli drive +add-comment --as user \
  --doc "<original-url-or-token>" \
  --full-comment \
  --content '[{"type":"text","text":"<approved comment text>"}]' \
  --format json
```

For comments containing `<` or `>`, escape them as `&lt;` and `&gt;`. Keep total text under the Feishu comment limit; split into separate approved comments if needed.
