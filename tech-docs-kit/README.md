# tech-docs kit

An Agent Skill for technical Markdown documents that a person can read quickly and an agent can use reliably: designs (As-Is and To-Be), runbooks, ADRs, references and READMEs. It writes in the language you ask for; section names for English and Japanese are built in.

## Install

Copy `.agents/skills/tech-docs/` into the work repository:

| Agent | Location |
| --- | --- |
| Codex, or another agent that reads `.agents/skills/` | `<repo>/.agents/skills/tech-docs/` |
| Claude Code | `<repo>/.claude/skills/tech-docs/` |

If the agent does not discover skills, start the task with: `Read .agents/skills/tech-docs/SKILL.md and follow it.`

## Use

Say what you need and where the source is. The skill picks the document type and the output path; name them yourself to override.

```text
Use $tech-docs. Write an As-Is design for .github/workflows/build.yml and scripts/build.sh.
```

```text
Use $tech-docs. Write a To-Be design for the change in docs/requirements/publish-change.md.
```

```text
Use $tech-docs. Write a runbook for re-running the nightly export after a failure.
```

```text
Use $tech-docs. Review docs/design/build.design.md and list what to fix.
```

In Claude Code, use `/tech-docs` instead of `$tech-docs`.

## Japanese detailed designs

### Existing systems / 現行詳細設計書

Start from an entry point, job, screen event or operator action. A current requirements document is optional. For example:

```text
現行コードから、夜間取込の詳細設計書（As-Is）を日本語で作成してください。
対象はジョブ起動から結果通知まで。保守担当者が障害後に再実行の影響を
判断できるようにしてください。改修案は不要です。
```

The [reconstruction guide](.agents/skills/tech-docs/references/as-is.md) follows inputs through branch conditions, durable changes, failures and subsequent runs. The [Japanese workflow example](.agents/skills/tech-docs/examples/sample-repo-ja/docs/design/activity-report.design.md) uses a flowchart for the job outcome and a sequence diagram to show why a failed run can leave a published artifact. The verification table includes an empty ID that still passes the size check.

The [source reconciliation pass](.agents/skills/tech-docs/references/reconcile.md) checks the draft against the actual entry point, tests and persistence paths. To audit an existing document separately:

```text
現行設計書と対象版の実装を突合してください。図の分岐、初回と再実行の差、
障害後に残るデータを含め、相違箇所・根拠・訂正案を報告してください。
```

### Planned changes / 変更詳細設計書

Start with one operation and its source material. Name the boundary, the intended reader and any project template. For example:

```text
受注取消の要件と現行の出荷処理を基に、日本語の詳細設計書（To-Be）を
docs/design/cancel-order.design.md に作成してください。
対象は共通認証後から応答までです。実装と単体テストに使います。
```

Compare the [sample requirements](.agents/skills/tech-docs/examples/sample-repo-ja/requirements/cancel-order.md) with the [finished design](.agents/skills/tech-docs/examples/sample-repo-ja/docs/design/cancel-order.design.md). The concurrent cancellation case shows how a single rule can support implementation and testing. The unresolved audit policy stays separate from the confirmed history requirement.

The [detailed design guide](.agents/skills/tech-docs/references/detailed-design.md) applies only to implementation-level designs. It selects details for screens, reports, APIs, persisted data and batches. Project templates take precedence over the built-in headings.

## Check documents

```bash
python .agents/skills/tech-docs/scripts/check_doc.py docs/
```

It reports broken links, line ranges past the end of a file, missing anchors, leftover placeholders, unknown Mermaid diagram types, and missing, unknown or misordered sections for the document type. Whether the content is right is for review to decide.

## Languages

The document language is the one you name; otherwise the language of the documents already next to the output path; otherwise the language of your request. Identifiers, paths, commands and messages stay as in the source.

`references/sections.json` maps each section to its heading in English and Japanese. To add a language, add one entry under `names` with the same keys. For a language that is not listed, the agent translates the English headings and the checker skips the section check for that document.

## What is inside

| Path | Contents |
| --- | --- |
| `SKILL.md` | Workflow and choice of document type |
| `references/writing.md` | Rules for every document |
| `references/types/` | One file per type: purpose, skeleton, what to leave out |
| `references/sections.json` | Required and optional sections per type, and their headings per language |
| `references/shell-workflow.md` | What to look for in Shell scripts and CI workflow YAML |
| `references/diagrams.md` | When to draw, and which Mermaid diagram |
| `examples/sample-repo/` | A small repository with a finished document of each main type |
| `examples/sample-repo-ja/` | Japanese As-Is workflow and To-Be order cancellation designs with source material |
| `scripts/check_doc.py` | Structural checker (Python 3.8+, standard library only) |

To adapt it to your team, edit the examples first. Agents copy the examples more faithfully than they follow rules. If most of your documents are in a language other than English, add a finished example in that language.

If your organization requires a fixed template (Word, Excel), write the Markdown first and transfer the content.
