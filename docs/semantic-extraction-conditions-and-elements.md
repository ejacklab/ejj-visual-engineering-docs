# Minimum Sufficient Semantic Extraction

**Version:** 0.1  
**Stage:** Develop — Step 02 of the requirements-to-visualization workflow  
**Purpose:** Identify only the engineering meaning needed to produce accurate human-readable graphics. Preserve all authoritative source information.

## 1. Conditions — decide what must be extracted

Apply these conditions **before** extracting the six elements. Reuse information already established in the source or authoritative context. Do not start another investigation unless missing information could change the interpretation, a required decision, or a safety boundary.

### 1.1 Decision rule

For each candidate element, ask:

> If this element is not represented, could a human misunderstand the requirement, miss a required constraint, make an incorrect decision, or mistake an unapproved claim for an approved fact?

| Condition | Action |
| --- | --- |
| **CND-01 — Required:** The element can change a required outcome, interpretation, safety boundary, or engineering decision. | Extract the minimum necessary facts, including their source IDs and relationships. |
| **CND-02 — Already covered:** The needed facts exist in an authoritative, applicable source. | Reuse or reference them; do not reconstruct or duplicate them unnecessarily. |
| **CND-03 — Not applicable:** Omitting the element would not change any required understanding or decision, and no applicable obligation depends on it. | Skip **additional extraction** of this element. Keep the original document intact. |
| **CND-04 — Material unknown:** A required fact is missing, ambiguous, contradictory, or not supported by the source. | Mark it **Unknown / Open** with the affected source IDs. Do not invent an answer or approval. Pause only the affected inference or action. |
| **CND-05 — Evidence sufficient:** Applicable facts, conditions, and provenance are established well enough for the intended reading question. | Stop extraction. Do not add more diagrams, questions, or research without a decision-changing gap. |

**Always retain:** the exact source identity/revision and its approval status, including distinctions between approved requirements, drafts, proposals, assumptions, expected behavior, and observed results. These are provenance safeguards, not six extra document deliverables.

### 1.2 The five-step minimization check

The sequence is adapted from Elon Musk's five-step engineering algorithm and applied under [EJ Engineering Foundations S02](https://github.com/661818yijack/ej-engineering-foundations/blob/main/00-engineering-foundations.md).

1. **Question:** What failure of understanding or decision does extracting this element prevent?
2. **Remove:** If it prevents none, omit the redundant extraction, **not** the authoritative source information.
3. **Simplify:** Reuse existing definitions, facts, and relationships instead of repeating them.
4. **Accelerate:** Extract the remaining elements directly, with IDs and traceable source references.
5. **Automate:** Automate repeatable extraction and validation **only after** the method is demonstrated to preserve meaning.

## 2. Elements — extract only when conditions apply

| ID | Semantic element | MUST extract when… | Reuse or skip additional extraction when… | Minimum useful output |
| --- | --- | --- | --- | --- |
| **E01** | **Purpose and necessity** | The objective, stakeholder need, or reason for a requirement could change its interpretation, scope, or priority. | The applicable objective is already established and sufficient for this reading task. | Goal, desired outcome, relevant scope, source reference. |
| **E02** | **Entities and boundaries** | Actors, resources, data, interfaces, ownership, or system boundaries affect the behavior or decision. | The necessary participants and boundaries are already defined and correctly linked. | Entities, roles, inside/outside boundaries, source references. |
| **E03** | **Required behavior** | The requirement specifies an action, prohibition, input/output, observable result, or state change. | The source section is only contextual description and imposes no relevant behavioral obligation. | Trigger, action, observable effect, affected object, source ID. |
| **E04** | **Conditions and exceptions** | Preconditions, branches, failures, permission rules, stop conditions, or recovery behavior affect the result. | There is no relevant conditional behavior, or it is already accurately represented. | Condition → permitted/required/forbidden response; exception paths and source IDs. |
| **E05** | **Constraints and dependencies** | Limits, environment, safety restrictions, prerequisites, cross-requirement dependencies, or timing affect valid behavior. | No additional applicable constraint or dependency changes the result beyond established context. | Constraint, affected behavior, dependency type, source ID. |
| **E06** | **Verification and authority** | **Always** establish source identity and status. Extract acceptance criteria, observed evidence, and approval relationships when they influence the reader's decision or a claim of correctness. | Detailed test evidence is not relevant to the current reading question, or suitable verified evidence is already referenced. | Source/revision/status; when applicable, criterion, evidence, observed/expected distinction, and unresolved gap. |

**Important:** “Skip” means avoid redundant work or an irrelevant visual representation. It never means delete a requirement, constraint, exception, or detail from the human-readable document.

## 3. Applying the elements to a visual

Choose a visual based on the extracted structure, **not** the mere presence of an element:

- **Data flow:** when movement, transformation, storage, or release of information matters (often E02 + E03).
- **Process flow:** when ordering, branching, and stop conditions matter (often E03 + E04).
- **Use cases:** when actors, goals, and responsibilities matter (often E01 + E02).
- **Relationship graph:** when dependencies, constraints, or authority relationships matter (often E05 + E06).

These are candidate semantic views, not four mandatory diagrams per requirement. If a diagram would add no understanding, don't generate it.

## 4. Worked check — CROW F05-R02

[Source: CROW requirements at `5caf059e80c49fee2208d278f9bcddc5bd419217`](https://github.com/ejacklab/crow/blob/5caf059e80c49fee2208d278f9bcddc5bd419217/docs/draft/crow-objective-and-core-requirements.md)

| Element | Action | Extracted meaning |
| --- | --- | --- |
| E01 | Reuse | CROW's stated objective already establishes protection of active work. |
| E02 | Extract | Resource, observed identity and state, removal plan, active work. |
| E03 | Extract | Before each retirement action, compare current identity and state against the removal plan. |
| E04 | Extract | Resource changed **OR** active work still needs it → **stop that action**. |
| E05 | Reuse applicable constraints | Other retirement and removal-permission requirements still apply. Passing F05-R02 **does not authorize removal**. |
| E06 | Preserve provenance; evidence is not observed | F05-R02 is in a draft source. A changed-resource test would be a possible future check, **not** evidence that a test ran or passed. |

For this question, a **process-flow** view is useful. A relationship graph is useful only if the reader must also inspect connected permission/protection rules. Do not force a data-flow or use-case diagram for F05-R02 alone.

## 5. Completion rule

Extraction is **sufficient** when all **applicable** elements have source-grounded meaning, material exceptions and dependencies are represented, and unresolved items are explicitly identified. Verify the facts needed for the chosen graphic, then proceed to the next step of the existing workflow. Do not reopen approved Discovery or Define work.

**Related references:** [Requirements-to-Visualization Workflow v0.1](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/main/docs/requirements-to-visualization-workflow.md) · [EJ Engineering Foundations](https://github.com/661818yijack/ej-engineering-foundations/blob/main/00-engineering-foundations.md)