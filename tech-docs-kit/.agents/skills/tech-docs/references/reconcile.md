# Source reconciliation / 現行仕様の突合

Use after drafting an As-Is detailed design or when reviewing one. Use the source revision named in the document. If it is unavailable, identify the revision you can check. For review only, report discrepancies; for writing or correction tasks, fix confirmed discrepancies directly and retain unrelated text.

1. Read the actual entry point, final output builder and the tests first. Derive observable invariants without relying on the draft's explanation. Include assertions about absence, skipped work, exact values, duplicates and order. Match those invariants against the document.
2. Challenge every “required” input and environment assumption with an absent or empty value. Look for validation, defaulting, per-item skips and whole-operation rejection. Do not promote the normal directory layout or a sample configuration into a precondition.
3. Compare the first and subsequent invocations field by field. Look for flags present only in one request, changed response shapes and omitted identifiers that tests explicitly check. Check the summary as strictly as the tables.
4. Trace a failure before a write, after a write and during cleanup. Read exception handlers and finalizers, including temporary files and state persisted by later successful steps. Follow the next run from what actually remains.
5. Follow each diagram edge against the code in both directions. A label like “no work” must match the entire early-return condition. Use a rule reference when the predicate will not fit. Do not imply a successful check from a missing error.
6. Recheck altered facts in all figures, examples and checks. Do not add general warnings or a self-assessment. For an unresolved discrepancy, cite the competing evidence and the observable effect.
