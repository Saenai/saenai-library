# Diagrams

Draw a diagram only when it shows a relationship faster than a table or a paragraph. Many good documents have none.

## Choose by the reader's question

| Question | Use |
| --- | --- |
| What depends on what? Which branch leads where? | `flowchart` |
| Who sends what to whom, in what order? | `sequenceDiagram` |
| Which states does a persistent item go through? | `stateDiagram-v2` |
| How do data entities relate? | `erDiagram`, or link the schema |
| How do types compose or inherit? | `classDiagram` |
| What are the inputs and outputs? | a table |
| Why was this chosen? | prose |

## Rules

- One level of abstraction per diagram. A job graph does not show shell commands.
- Draw only edges and states that exist in the source (As-Is) or follow from a decision (To-Be). Do not invent an order between independent jobs.
- Show the failure paths that matter. A success-only picture of a branching flow misleads.
- Use the same names as the tables.
- One sentence under the diagram saying what it shows.
- `flowchart LR` usually reads better for pipelines and dependencies, `TD` for branch-heavy control flow.
- Use common Mermaid syntax; GitHub's renderer lags the latest Mermaid release. Preview it if you can.

## Example

```mermaid
flowchart LR
  build[build] -->|success| validate[validate]
  build -->|failure| skipped[validate skipped]
```

## Illustrating detailed designs

For a multi-stage detailed design, draw the main flow near the overview. When a separate question involves a protocol, state, timing or recovery, draw that view at the relevant section. A simple lookup needs only its table. Respect a request for a specific diagram or for text only.

- Give each figure a numbered, descriptive caption that answers a question. Place it next to the text it explains. Keep labels in the document language and preserve technical identifiers in the accompanying text.
- Keep the overview readable at normal Markdown width. Prefer top-to-bottom for long labels. Aim for about 5–9 nodes per view. Split a dense chart at a named handoff. Use short ASCII node IDs, quoted labels and short edge labels. Avoid relying on color, HTML, external icons, custom CSS or interactive features.
- A flowchart covers control flow; label mutually exclusive paths. A sequence diagram names the owner of each write, response and timeout. Use `alt` for alternatives and `loop` only when repetition is real. A state diagram follows one entity and labels transitions with their trigger. Do not draw a reporting status as a persistent state unless it is stored.
- Keep the decision table as the textual reference for conditions and effects. Use the same rule IDs or exact terms in both views so a reader without a renderer can follow the specification. Diagrams should reveal ordering and ownership, not reproduce all columns.
- Render locally if available. Check clipping, crossings and text size at reading width. If rendering is unavailable, inspect syntax and trace paths manually. The bundled checker recognizes diagram types only. Never send project diagrams to a public rendering service.

### Review each figure against the implementation

For every merge point, follow each incoming branch through the next action. Check especially that a reject or timeout cannot follow the success arrow. For reruns, show the boundary between attempts. Cover separate questions with separate views: overall flow, interaction order, and state or decision priority. Add the third view only when the first two leave a distinct question unanswered.
