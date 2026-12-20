---
name: tech-docs
description: Write or review technical Markdown documents in any language (現行詳細設計書, reverse engineering from legacy code, implementation specifications, designs As-Is or To-Be, runbooks, ADRs, references, READMEs) grounded in the repository's source. Use when asked to document, design, specify or explain code, Shell scripts, CI workflows or a planned change, or to review such a document.
---

# Technical documents

Write or update a Markdown file for authoring requests. For review only, report findings without editing files.

## 1. Pick the type

Choose by what the reader needs to do after reading. An explicit type or path from the user wins.

| Reader needs to… | Type | Default path |
| --- | --- | --- |
| understand how a component works, or what a change will do | [design](references/types/design.md) | `docs/design/<name>.design.md` |
| carry out a task or recover from a failure | [runbook](references/types/runbook.md) | `docs/runbooks/<name>.runbook.md` |
| know why a choice was made and what it costs | [adr](references/types/adr.md) | `docs/adr/NNNN-<decision>.md` |
| look up parameters, config keys, env vars, formats | [reference](references/types/reference.md) | `docs/reference/<name>.reference.md` |
| get oriented in a repository or directory | [readme](references/types/readme.md) | `README.md` in that directory |

If a request mixes needs, write the main document and link to the others rather than merging them into one.

## 2. Read

- Always: [writing.md](references/writing.md) and the type file.
- [sections.json](references/sections.json) for the section names in the document's language.
- Shell scripts or CI workflow YAML: [shell-workflow.md](references/shell-workflow.md).
- Before drawing: [diagrams.md](references/diagrams.md).
- For 詳細設計書, 详细设计书 or implementation-level specifications, read [detailed-design.md](references/detailed-design.md) and [diagrams.md](references/diagrams.md). Select the mode from the task:
  - Existing program, 現行調査, コードから設計書を起こす, 从代码反推 → **As-Is**. Read [as-is.md](references/as-is.md) and the [Japanese workflow example](examples/sample-repo-ja/docs/design/activity-report.design.md). Start from the running path even when no requirements exist.
  - New feature or requested change → **To-Be**. See the [Japanese change example](examples/sample-repo-ja/docs/design/cancel-order.design.md).
  - Both → separate confirmed present behavior from the proposed delta. Link them by stable rule IDs. Never mix proposals into current behavior.
- For other tasks, use the closest example from [sample-repo](examples/sample-repo/) or [sample-repo-ja](examples/sample-repo-ja/). Do not copy example facts.

## 3. Inspect

Read the target, and the things that call it or that it calls, as far as they affect what the reader needs. Read the requirements if any are given.

Do not run business scripts, trigger CI, deploy, or change source unless the user asks. Harmless local checks (syntax checks, running a script against a temporary test file) are fine when the user allows commands; name them in the document's Basis line.

## 4. Write

Use the project's required template if supplied. Otherwise follow the type's skeleton. Write for a reader who has the repository but not this conversation.

Write in the language the user names. Without one, use the language of the documents already next to the output path; without those, the language of the request. Section headings, header labels and `None.` take that language's names from sections.json. For a language sections.json does not list, translate the English names.

When a fact the reader needs cannot be established (a business rule, an external system's behavior, a missing requirement), do not guess: record it as an open question and finish the rest.

## 5. Check

- For an As-Is detailed design, save the draft, then perform a separate [source reconciliation](references/reconcile.md) before delivery. Read the cited source again for the specific predicates and fields under review. Correct the document, never the program.

- If Python is available, run `python <skill-dir>/scripts/check_doc.py <file>` and resolve findings against the applicable template. Keep mandatory project headings and history even when the bundled checker expects its defaults.
- Reread as the reader. Could they do what they came for without asking you? Is there anything they would skip? Cut it.

## 6. Hand off

Reply with the file path, what you read and ran, and any open questions.

## Reviewing a document

Check it against writing.md, its type file, and the source it describes. For an As-Is detailed design use [source reconciliation](references/reconcile.md). For a detailed design, walk a normal case and a conflicting or failing case as described in [detailed-design.md](references/detailed-design.md). Report findings as `location — problem — fix`, most important first. Do not rewrite it unless asked.

## Updating a document

Keep structure and wording that are still correct. Fix what the source change made wrong; delete what no longer applies.
