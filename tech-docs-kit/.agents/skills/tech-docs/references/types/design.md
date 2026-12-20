# Design

Explains how a component works (**As-Is**) or specifies a change (**To-Be**). Fits anything from one script to a multi-job workflow: the depth varies, the skeleton does not.

For implementation-level designs, apply [Detailed design](../detailed-design.md). Its rules for interfaces, behavior and verification override the short form below. Include Verification even for a detailed As-Is design. For a new system, state the scope and proposed contract without manufacturing a previous version.

File: `docs/design/<name>.design.md`

Examples: [As-Is](../../examples/sample-repo/docs/design/activity-report.design.md), [As-Is in Japanese](../../examples/sample-repo-ja/docs/design/activity-report.design.md), [To-Be](../../examples/sample-repo/docs/design/reject-empty-report.design.md)

## Skeleton

Summary, Interfaces, Behavior and Open Questions are required. Include Verification for detailed designs. For the short form it is optional, as are Context and Decisions. Keep this order. Write `None.` when a required section is genuinely empty. Use `###` subsections freely.

```markdown
# {{Component}} — Design (As-Is | To-Be)

Source: {{links to the target files}}
Requirements: {{link; To-Be only}}
Basis: {{what was read; what was run, or "not executed"}}

## Summary
## Context
## Interfaces
## Behavior
## Decisions
## Verification
## Open Questions
```

Section names and the `Source` / `Requirements` / `Basis` labels in other languages are in [sections.json](../sections.json).

## Sections

**Summary.** Two to five sentences: what it is, what it does (or what changes), and the most important consequence. For changes to existing behavior, add a Before / After table. Omit it for new systems.

**Context.** Where it runs and who calls it: platform, interpreter, trigger, callers, dependencies, constraints from requirements, and what is out of scope. Only what the reader needs for the rest and cannot get from Summary or Interfaces; leave the section out when that is nothing.

**Interfaces.** Everything that crosses the boundary, in one table: arguments, flags, env vars, stdin, input files, outputs, stdout/stderr, exit codes, artifacts, job outputs, permissions. Columns: name, kind, required/default, meaning, consumer. For a change, only list affected interfaces, with Before and After columns. Name the baseline for any claim that other interfaces are unchanged.

**Behavior.** What happens under which condition, for the conditions a reader would get wrong or miss: outcomes that cross a boundary, failure paths, side effects, partial writes, skipped steps, what downstream sees. Usually a table: condition, behavior, source (file link and identifier). A branch whose whole effect is an exit code or message already listed under Interfaces gets no row. Add an ID column (`B1`, `B2`, …) when another section refers to the rows. If failure effects need more than the table, add `### Failure effects`. A diagram goes here if one helps.

**Decisions.** To-Be: each design choice, its reason, and rejected alternatives, briefly. A decision that will outlive this change belongs in an [ADR](adr.md); link it. As-Is: only reasons that are recorded somewhere; leave the section out when none are.

**Verification.** To-Be: the checks that will show the change works. Table: check, expected result, status. Status is `Planned`, `Passed (<where>)` or `Failed (<where>)`. A check is `Passed` only if it was run. Short As-Is: leave the section out; the Basis line says what was run.

**Open Questions.** Facts the reader needs that could not be established, and what each one blocks. As-Is: also behavior that looks risky and deserves a decision, stated as an observation. `None.` is a good outcome.

## Depth

Go deeper only where the risk is.

| Risk | Example | Must cover |
| --- | --- | --- |
| Local | single script, small change | entry, interfaces, main branches, exit codes |
| Integrated | multi-job workflow, script calling services | producer/consumer contracts, skip and failure propagation |
| Consequential | deletes, deploys, data integrity, permissions, concurrency | partial state, re-run behavior, authorization, rollback |

## As-Is and To-Be

- As-Is describes the source as it is. No fixes in the body.
- For a change to an existing system, To-Be describes only the delta and links the As-Is design (or the source) for the rest. Requirements are the authority; a missing business rule is an open question, not a choice to make silently.

## Leave out

Copies of the source, function-by-function walkthroughs, diagrams that repeat a table, and behaviors nobody would ask about.
