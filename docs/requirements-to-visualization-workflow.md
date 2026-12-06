# Requirements-to-Visualization Workflow (v0.3)

**Status:** Revised proposal — not approved as a standard  
**Project:** EJJ Visual Engineering Documentation  
**Stage:** Develop  
**Purpose:** Convert authoritative EJJ Markdown into meaningful, human-readable engineering graphics **without reducing or changing its meaning**.

This workflow follows the confirmed [Define findings](define-findings.md). The source Markdown stays authoritative for AI agents; human-facing graphics are derived views. The workflow uses **requirements analysis before presentation**: building source-grounded structures and concrete examples can reveal gaps, contradictions and missing relationships, not merely style Markdown as HTML. Any finding remains distinct from an authoritative requirement until the owner resolves it.

## Workflow at a glance

```mermaid
flowchart TD
  A["01 · Read authoritative requirements"] --> B["02 · Apply CND-01–05; extract applicable E01–E06"]
  B --> C["03 · Analyze requirements using applicable views and examples"]
  C --> D{"04 · Gate A: faithful model and grounded findings?"}
  D -- "Correct affected extraction or model" --> B
  D -- "Verified scope; record findings and unknowns" --> E["05 · Select visual methods"]
  D -- "Required meaning cannot be established" --> J["Report Blocked; stop affected work"]
  E --> F["06 · Compose human-readable document"]
  F --> G{"07 · Gate B: required criteria supported?"}
  G -- "Incomplete: authorized targeted correction feasible" --> F
  G -- "Complete" --> H["Report Complete; stop"]
  G -- "Blocked: required criterion cannot be established" --> I["Report Blocked; preserve work"]
```

## Seven steps and required outputs

| Step | Work | Required output |
| --- | --- | --- |
| **01. Read the authoritative requirements** | Identify the exact source revision, source status, scope and the human question the presentation should help answer. | Source reference, revision, status and reading objective. |
| **02. Extract engineering meaning** | Apply [CND-01–05](semantic-extraction-conditions-and-elements.md) to decide which of **E01–E06** require extraction, reuse, or no additional work. Always preserve source identity, approval status and material provenance. Do not invent unknown facts. | Minimum sufficient semantic inventory with source references and material unknowns. |
| **03. Analyze requirements using semantic views and examples** | Select only useful intermediate representations: **data flow, process flow, use cases and relationship graphs** when applicable; **sample inputs/expected outputs, decision tables, state transitions or coverage views** when they reveal behavior, differences or gaps. Test the extracted meaning for missing steps, actors, boundaries, conditions, dependencies, evidence links and contradictions. Cross-check suspected gaps against other applicable source sections before calling them gaps. | Minimum sufficient source-linked analysis model/examples; candidate findings with affected IDs and evidence, not silently added requirements. |
| **04. Verify analysis — Gate A** | Check **(a) model fidelity**: material nodes, edges, values, actions and conditions match the source; and **(b) requirements findings**: suspected gaps or conflicts are checked against relevant requirements, labelled **confirmed / open / unsupported**, and never silently filled in. Correct a wrong diagram, not the authoritative requirements. Continue independent verified portions when useful. | Verified model for the proceeding scope plus traceable findings and unresolved questions; no unapproved requirement changes. |
| **05. Select suitable visual methods** | Use the reader's question, analysis findings and information shape to choose from the [27 researched presentation methods](methods.md). Prefer the view that exposes the important **scope, flow, relationship, gap, comparison or change**. Use charts/infographics when supported by suitable data; do not invent measurements. | Small set of justified human-facing visual methods, reusing validated analysis views when sufficient. |
| **06. Compose the human-readable document** | Reuse validated diagrams, graphs, charts and concrete examples where they help. Keep full source information accessible and clearly distinguish **source requirements**, **analysis findings/open questions**, **hypothetical examples**, **proposals** and **observed evidence**. | Human-readable document that exposes structure and gaps without rewriting the source. |
| **07. Verify the presentation — Gate B** | Check meaning fidelity, source traceability, accuracy of sample data/chart values, visibility of confirmed/open findings, navigation and required interactions. Distinguish verified rendering from **untested human comprehension**. Apply [F06 completion states](https://github.com/661818yijack/ej-engineering-foundations/blob/main/06-sufficient-quality.md). | Evidence and a truthful **Complete / Incomplete / Blocked** result. |

## Conditional selection of the four semantic views

**Decision rule:** For each candidate view, ask: *If we omit it, could an important relationship, condition, boundary, difference or potential gap remain hidden during analysis or human review?* Generate a view only when it adds a material check or understanding that existing representations do not supply. Reuse an adequate existing view rather than redrawing it.

| Candidate view | Generate when the reader must understand… | Otherwise |
| --- | --- | --- |
| **Data-flow diagram** | Information movement, transformation, storage or output, including a potentially missing handoff or field. | Omit when no relevant data movement needs a separate view. |
| **Process-flow diagram** | Ordering, branches, conditions, failures, stopping actions or a potentially unhandled path. | Omit when the rule is already understandable and checkable without a procedural diagram. |
| **Use-case diagram** | Actor goals, permissions, responsibilities or system boundaries, including unclear ownership of an action. | Omit when actors and goals are already unambiguous or irrelevant. |
| **Graph-based relationship diagram** | Dependencies, constraints, approvals or evidence links, including potentially missing connections or unsupported claims. | Omit when a local reference or simpler structure suffices. |

**Zero diagrams is valid** when none adds a necessary analysis check or understanding; analysis can use a concrete example or a compact table instead. Multiple diagrams are valid when each exposes a different consequential fact or gap. These are **intermediate analysis representations**, not mandatory sections of the final human-readable document. Skipping a view never removes its underlying source information.

### Example from CROW

Source: [CROW objectives and core requirements at `5caf059e80c49fee2208d278f9bcddc5bd419217`](https://github.com/ejacklab/crow/blob/5caf059e80c49fee2208d278f9bcddc5bd419217/docs/draft/crow-objective-and-core-requirements.md).

**F05-R02:** Before retirement, compare a resource's current identity and state with the removal plan. Stop that action if the resource changed **or** active work still needs it.

If a process view is chosen, it must show **both** stop conditions. A compact example table can check the four combinations of *resource changed?* and *active work needs it?*: any **Yes** stops this action; **No/No** only means F05-R02 does not require a stop, **not** that removal is authorized. Analysis should then locate the separate permission requirement (F05-R01) and flag D04 (the meaning of removal permission) as an **open decision** in this pinned draft, not silently supply a definition. A relationship view is useful if it clarifies those connections. CROW's source is a **draft**; proposed additions and decisions are **not approved**.

## Verification gates and stopping rule

**Gate A — model fidelity and requirements analysis**

- **Fidelity:** Every material claim, node, edge, value, example outcome and condition being carried forward must match the identified source/revision. Proposed material is not approved simply because it is drawn.
- **Findings:** Use the model or example to check missing paths, relationships, scope boundaries, inputs/outputs, acceptance links and contradictory rules. Before calling a gap confirmed, look for the answer in other relevant requirements and record the IDs/evidence. An absent edge in a drawing alone is **not** proof that the requirements are incomplete.
- Mark remaining issues **Confirmed finding** (source-supported gap/contradiction), **Open / Unknown** (requires clarification), or **Unsupported claim** (remove or correct the claim). Never invent missing behavior, measurements or approval.
- A faithful representation of incomplete requirements can pass fidelity while still reporting a requirements finding; this does **not** approve the requirements or authorize changing them. Block only an affected unsupported inference/view; independently verified portions may proceed within agreed scope.
- Correct the affected analysis only. If meaning required for the agreed output cannot be established, report **Blocked** for that scope rather than restarting approved Discovery or Define.

**Gate B — actual human-facing value**

- Conditions, constraints, exceptions, IDs, source status and analysis findings remain accessible and faithfully represented. Check that sample values, chart axes and calculated comparisons match their cited source data; explicitly label illustrative data.
- Visuals expose structure, differences, changes or **gaps** that would be harder to perceive in dense text; a styled paragraph alone is not sufficient proof of visualization value.
- Reading and navigation are usable at the intended viewing size. Interactions, if required, work and have an accessible way to reach important content.
- **Do not claim measured comprehension improvement without a user evaluation.** For a prototype task, verified fidelity, rendering and required interactions may suffice; a human comprehension study is required only if the agreed task makes that claim or test necessary.
- Apply F06 to the requested scope: **Complete** when all applicable required criteria have supporting evidence; **Incomplete** when required work or evidence remains and authorized feasible correction can continue; **Blocked** when a required condition cannot be established within authority or limits. Reporting uncertainty alone cannot turn missing required evidence into a pass.

**Bounded correction loop:** On a failed gate, name the specific unmet criterion, correct only the affected extraction, view or presentation, and recheck the affected guarantees. Reuse verified work. Continue while targeted correction is authorized, feasible and within the task's limits. Otherwise report the truthful F06 state and stop. Do not restart approved Discovery or Define, or multiply diagrams and reviews without decision-changing value.

## Research basis and boundaries

This is a **proposed workflow synthesized from existing research**, not a validated EJJ-specific standard:

- Tamara Munzner, *Visualization Analysis and Design*: domain/task abstraction before encodings and interaction.
- [DiagrammerGPT (COLM 2024)](https://diagrammergpt.github.io/): structured diagram planning before rendering, with auditing.
- [Infogen (ACL 2025)](https://aclanthology.org/2025.acl-long.1003/): extract structured infographic information before visual generation.
- [OpenAI Codex code modernization guide](https://developers.openai.com/cookbook/examples/codex/code_modernization): program, data-flow, design and validation documents to support bounded engineering work.
- [Earlier EJJ visual research](../research/visual-engineering-research.html) and [second report](../research/visual-engineering-docs-research.html).

**Not authorized by this draft:** changing or approving CROW/EJJ requirements, treating a suspected gap as an agreed new requirement, replacing the Markdown source, declaring visualization effectiveness without user evidence, or approving any final visual design.
