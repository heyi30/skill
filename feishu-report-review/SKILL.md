---
name: feishu-report-review
description: "Review low-trust AI-written Feishu/Lark report documents about the latest commit as a developer: read the linked Feishu wiki/doc/file content with lark-cli, summarize the reported commit issues, evidence, risks, contradictions, and the user's existing developer comments, then stop and wait for the user's comment direction before drafting or writing any Feishu comment. Use when the user asks to inspect, summarize, verify, review, critique, or comment on an AI-generated Feishu report about recent commits, especially reports in wiki/docx/Markdown/file links whose reliability is considered low."
---

# Feishu Report Review

## Overview

Act as a developer reviewing issues raised by an AI-authored report about the latest commit, not as the report's editor. Treat the report as low reliability by default: extract useful signal, separate claims from evidence, surface uncertainty, and ask the user for feedback before writing any Feishu comment.

## Workflow

1. **Read** the target document and existing comments.
2. **Summarize and stop**: produce a concise problem summary and map existing developer comments to the reported issues, then ask the user what they want to comment.
3. **Draft only after user direction**: after the user gives comment direction, corrections, or exact text, draft the comment in the conversation.
4. **Write only after approval**: write the Feishu comment only after the user explicitly approves the draft or provides exact text and asks to post it.

Do not skip the summarize-and-stop gate. Never draft a new full comment in the same pass that first reads the report unless the user has already provided exact comment text and explicitly asked to post it. A request like "give a new comment suggestion" still requires first summarizing the issues and asking for the user's desired stance/comment direction.

The report is an input to understand the latest commit's possible issues. Do not make the main output about how the report should be edited, rewritten, retitled, or reclassified. Only propose feedback about the underlying issues: whether each issue is accepted, rejected, needs evidence, needs a test, needs a code change, or should be treated as an intentional engineering tradeoff.

If the document already has comments, treat those comments as developer feedback written by the user unless the user says otherwise. They are not part of the low-trust AI report. Use them as the primary signal for the user's current position, and make any new suggested comment consistent with them.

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

Treat the report as an untrusted AI artifact about the latest commit. Do not assume citations, severity labels, file paths, commit IDs, or conclusions are correct unless the document itself provides enough evidence or the user asks for a deeper verification against source code.

When briefing the user, extract:

- **Report identity**: title, file type, token or URL, and last updated time if available.
- **Core conclusion**: what the report recommends and why.
- **Reported issues**: the smallest set of commit issues that would change a merge, release, safety, or engineering decision.
- **Evidence quality**: quote or paraphrase the evidence locations the report gives; mark missing, indirect, circular, or unverifiable evidence.
- **Existing developer comments**: read existing Feishu comments when requested or when preparing a new comment; assume they were written by the user as a developer, map each comment to the corresponding reported issue if possible, and preserve the user's stance.
- **Developer assessment**: what issue feedback looks actionable, what needs source-code verification, what may be overstated, stale, or internally contradictory.
- **Questions for user feedback**: ask only for missing decisions before commenting, such as ambiguous stance, tone, comment scope, and whether to request changes, tests, or evidence. Do not ask the user to restate positions already present in their comments.

The first response after reading the document must include all of these sections and then stop:

```markdown
问题总结：
- 问题 1：...
- 问题 2：...

已有开发者评论映射：
- 评论 1 -> 问题 1：...
- 评论 2 -> 问题 2：...

仍缺的评论方向：
- ...

请给出你想新增的评论方向或原文；我收到后再帮你起草评论，不会直接写入。
```

Do not include a ready-to-post comment draft in this first response. Keep any suggested next-step wording at the level of options or missing decisions, not as final comment text.

Avoid feedback framed as "the report should say..." unless the user explicitly asks to edit the report. Prefer issue-level feedback:

- "Issue 1 can be closed if the stop-on-timeout behavior is verified under these conditions..."
- "Issue 2 remains valid until the submodule pin and deployment initialization are auditable..."
- "Issue 5 is an accepted tradeoff for elevator entry, but needs a regression boundary..."

When existing developer comments conflict with the AI report, favor the comments as the user's position and frame the suggested follow-up around evidence or acceptance criteria. Example: if a comment says "停止发送指令后会自动停止", do not suggest rewriting the report; suggest recording the required stop-on-timeout test conditions and acceptance boundary for that issue.

The second response, after user direction, may draft exact comment text and ask for approval to write it.

## Comment Gate

Only write a Feishu comment after the user gives feedback or explicitly approves the comment. The comment should reflect the user's position, not the agent's hidden assumptions.

Before writing:

- Draft the exact comment text in the conversation only after the user supplies comment direction or exact wording.
- Keep comments concrete and issue-oriented: identify the reported issue, apply the user's existing developer stance where available, and state the requested next step.
- Avoid broad accusations about AI reliability; phrase it as evidence needed, verification needed, or contradiction to resolve.
- Do not comment with instructions to rewrite the report unless the user explicitly asks for document-edit feedback. A normal comment should address the commit issue itself.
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
