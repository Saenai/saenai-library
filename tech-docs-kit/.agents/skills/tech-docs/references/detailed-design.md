# Detailed design / 詳細設計書

Use with [design.md](types/design.md) for implementation, maintenance or test design. This file takes precedence for detailed designs. Keep the design headings in [sections.json](sections.json). Put the relevant topics below under `###` headings. Follow an explicit project template where required.

For current behavior, follow [As-Is reconstruction](as-is.md) first. Use the field, condition and verification guidance here for confirmed behavior only. Skip proposal and change instructions. For a multi-stage design, read [diagrams.md](diagrams.md) and place an overview before the detailed rules.

## Find the right unit

Start at one observable event, such as 「確定ボタン押下」, an API request, or a scheduled import. Follow it to the last result a caller, operator, or later process can observe. Group events that share a decision or transaction. Split independent changes and link them. Use the project's existing feature, screen, item, message and requirement IDs. Give each rule referenced elsewhere a short local ID. Keep IDs stable through edits.

Read the requirement and the actual entry point, shared rules, callers, schemas and relevant tests. Check a neighboring design for terminology. Distinguish current behavior, agreed changes and proposed implementation decisions. A test is evidence of what it checks. If sources conflict, cite both claims and the affected branch, and say which decision is needed. Keep writing the parts that do not depend on it.

## Keep requirements and proposals separate

A requirement covers only the cases it states. A rule for “no matching rows” says nothing about “rows matched but all were skipped.” For a missing business outcome, status code or externally visible default, give the open question an ID. Reference it in the affected branch and checks. Do not put a guessed value in an expected result, even as a proposal. Still specify the parts that are known. Keep proposed implementation mechanisms separate from agreed behavior. If an implementation depends on an unconfirmed mechanism, mark that dependency at the point of use.

## Write for three readers

**概要 / 背景.** Give the actor, trigger, precondition, outcome and scope. For a change, show the current and intended difference once. For a new feature, describe the new contract directly. Put any blocking decision next to the affected rule using its question ID. State who owns upstream checks and where this design starts.

**インターフェース.** Group related items by input, output or handoff. Use separate narrow tables when their attributes differ. Link the canonical schema. For each consequential mapping show the business name, exact identifier, source, transformation or constraint, and destination. Distinguish absence, null, empty, zero and default only where the contract treats them differently. Include units, rounding stage, date boundaries and time zone where they affect the result. For a changed interface show both values. Claim compatibility only for behavior checked against the baseline.

**動作.** Give the normal path in execution order. At a branch, use a decision table with rule ID, condition, observable outcome and applicable requirement or source. State first-match versus cumulative evaluation, precedence when conditions overlap and what happens if none match. Keep a decision in one place. Refer to the rule ID from the flow, state changes and checks. Use concrete result values instead of 「適宜処理する」「エラーとする」.

Select only the rows that affect this feature. These are questions to investigate, not new requirements.

| 対象 | 読者が判断できること |
| --- | --- |
| 画面・帳票 | 初期値と編集可否、イベント発火条件、項目間チェック、エラー表示箇所、入力保持、遷移先、出力順・改ページ条件 |
| API・外部連携 | 呼出先、要求と応答の対応、権限、結果コード、タイムアウト時の確定・未確定、再送時の扱い |
| DB・状態遷移 | 検索・更新キー、対象件数が 0 件または複数件の扱い、変更前後の値、排他条件、確定単位、失敗時に残る状態 |
| バッチ・ファイル | 対象期間、抽出・並び順、文字コード、欠損行、部分成功、終了コード、再実行の開始位置と二重処理の有無 |

For writes, locate the commit point. Show effects before and after a failure there, including effects outside the transaction. A rollback covers only the resources in that transaction. Describe retry, locking and compensation only when supported by the source or proposed explicitly as a design decision with a reason.

**設計判断.** Record a non-obvious choice and the constraint it satisfies. Label proposals as proposals. Do not decide missing business policy. For As-Is keep only documented rationale.

**検証.** Required for a detailed design. For As-Is give reproducible observations of the existing contract. For To-Be give acceptance cases. Use concrete initial values, event, expected response, state and side effects, and rule references. Cover the success path, meaningful boundaries, competing conditions, and failures that could leave work behind. Include a case preserving existing behavior when modifying a system. Group equivalent cases. A table is a lookup aid. Put shared fixtures above it and extract a long multi-step scenario into a named subsection with numbered steps. Never squeeze a paragraph into one cell. For ordered inputs give distinct sort keys or an explicit tie. A reader must be able to tell two plausible implementations apart. Mark unexecuted checks as planned. If a result depends on a decision, identify the blocked check instead of inventing the expected value.

**未解決事項.** Give each unresolved point an ID, the precise question, evidence and affected result or test. Put uncertainties here once. Use 「なし。」 when none remain.

## Read back before delivering

1. Follow each requirement to a rule and a check, then trace each proposed side effect back to a requirement or an explicit design choice. Repair gaps in the document.
2. Walk one ordinary case and the hardest overlapping or failing case using only the document and its links. Can the implementer determine the next action and the tester predict both the response and what remains stored?
3. For each numeric threshold, time boundary, return value and state change in the checks, locate the rule that authorizes it. Keep fixture values distinct from contract values.
4. Check that names, IDs, ordering and values agree across tables, prose, diagrams and examples. Keep the working checklist out of the deliverable.

For Japanese prose use 常体, project terms and explicit subjects where responsibility changes. Use descriptive headings such as 「取消可否の判定」. Retain meaningful 項目定義・処理仕様・例外処理・テスト観点. Omit cover sheets, repeated sign-off boxes, empty CRUD matrices, copied DDL, and line-by-line pseudo-code unless the project requires them.

See the [worked Japanese design](../examples/sample-repo-ja/docs/design/cancel-order.design.md) and its [source brief](../examples/sample-repo-ja/requirements/cancel-order.md).
