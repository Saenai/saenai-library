# Reverse engineering / 現行詳細設計書

Use for existing systems, including undocumented legacy programs. The deliverable explains the behavior of an identified version well enough to maintain it, investigate an incident and predict the effects of a change. This guide overrides the change-oriented instructions in the short design guide. Keep the project's required format. Otherwise use the existing design headings and descriptive Japanese subheadings.

## Reconstruct before writing

1. Bound the investigation by a real business event. Identify the deployed entry point if available, otherwise the source entry point. Record the revision, relevant configuration, data scope and last observable result. Name excluded systems. Follow calls only until the outcome is established. Do not inventory a repository.
2. Trace one ordinary input from the caller through transformations, decisions, reads and writes to the final consumer. Then trace empty and invalid input, overlapping conditions, partial completion and the next invocation. Inspect guards, early returns, loop exits, exception scopes, deferred work and cleanup. For an old system look beyond application code where applicable: launch scripts, job definitions, SQL, stored procedures, triggers, shared copybooks, file layouts, feature flags and environment overrides.
3. For each consequential effect note its key, ordering, persistence boundary and recovery evidence. Trace every assignment to a result. An initial classification can be overwritten by a later lookup. Distinguish item outcome, durable state and overall outcome. Derive aggregate counts and return codes from their actual expressions.
4. Compare implementation with tests, configuration, existing documents and sample outputs. A test double proves the caller's response to a simulated condition. It cannot establish a remote transaction guarantee. Where sources disagree, show both, identify the active path and state what remains unknown. Do not silently correct surprising behavior. Never claim a production observation from a source snapshot.

## Compose the document

- **概要** — name the business trigger and observable result. Put a small system or processing flow diagram here for a multi-stage operation. Show the important alternative exit. Give the reader a route to the sections for normal operation and recovery.
- **背景** — when needed, state the system boundary, selected variant and dependencies. Record verified identifiers with relative source links. Define local evidence labels once, e.g. S1 = file + entry symbol. Keep source, test and external evidence distinguishable.
- **インターフェース** — group actual inputs, outputs and persisted records by purpose. Trace meaningful fields from source to destination, including keys, nulls, formats and units. Distinguish identity from display labels. Document read/write/delete operations where they affect later processing.
- **動作** — use business steps, not one section per method. Show order and precedence, which errors stop one item, a batch or the whole operation, and what remains after each stop. For concurrent, persisted or remote work add a second view: a sequence at the handoff or a state diagram of one durable entity. Follow [diagrams.md](diagrams.md). Put exact guards and evidence in a nearby narrow table keyed to the diagram. Show the next invocation from each recoverable state and what happens when inputs change. Distinguish a failed response from a failed write.
- **検証** — give reproducible observations, not desired improvements. Include input and prior state, action, expected visible result and persisted effects. Reference relevant tests by symbol. Distinguish read-only analysis, a test actually run, and an unverified production dependency. Use safe fixtures only when authorized. No live writes.
- **未解決事項** — only uncertainties that change interpretation or block a maintenance decision. State what evidence would resolve each one. Do not add proposed fixes, new business rules, invented intent, or before/after tables.

## Verify the reconstruction

Read the document as if investigating a support ticket. Can you predict whether the next item runs, which records remain, what the caller sees, and what a repeat does? Walk the diagram and tables against the code for a normal case and the hardest counterexample. Check each edge for direction, guard, order and scope. Trace each major claim back to a file and symbol, then check the source for omitted exits. Remove working notes and unneeded repetition.

## Keep recovery readable

Put an operational question before the reference detail, e.g. “Can a failed item already have been saved?” Link the answer to the rule that decides it. For a long design give direct links to the outcome table and recovery steps. Separate the stored states from the outcomes shown in a report. When an initial result can be overridden, show the order of checks in a compact decision tree or priority table.

In a recovery sequence show which responses allow a repeat write and which stop it. Trace an acknowledgement mismatch or lookup error as well as success. Draw a shared final arrow only if every branch reaching it performs that action. Otherwise keep it inside the applicable branch. If an edge is omitted for readability, state the exact scope in the caption and link to the omitted branch.

Keep source links and long test identifiers out of crowded cells. Use short, locally defined references. Move protocol constants and field-by-field payloads below the main behavior when they would bury the operational answer. Break an explanation that spans several actions into numbered steps.

After drafting, use the [source reconciliation pass](reconcile.md) to catch losses introduced by compression.
