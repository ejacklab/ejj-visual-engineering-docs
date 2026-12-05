# Define — Human-readable EJJ engineering documentation

**Status:** Confirmed — Define complete (approved by EJ, 2026-12-05)  
**Date:** 2026-12-05  
**Input:** Completed Discovery findings from the conversation and the existing research catalogue.  
**Decision:** Define is confirmed complete. Proceed to Develop when requested; no presentation design or implementation has been approved.

## 1. Problem statement

AI-oriented EJJ Markdown can be difficult for human developers to read, navigate, understand and evaluate. Dense text, poor orientation and missing visual relationships increase effort; simplified presentations can lose conditions, constraints or evidence that are essential to accurate engineering decisions.

The objective is to improve the **human reading experience for the same engineering information**, not to summarize away necessary details or replace the agent-readable source.

## 2. Priority problems

| ID | Priority problem | Discovery evidence |
| --- | --- | --- |
| P01 | High initial reading effort and disengagement | Dense Markdown and technical formatting; EJ's senior felt tired and did not want to read it. |
| P02 | Losing the big picture and navigation context | Long AI explanations, scrolling CLI output, ASCII diagrams and hard-to-recover information. |
| P03 | Poor visibility of information relationships | Hierarchies, dependencies, conditions, comparisons and changes over time appear in similarly dense prose. |
| P04 | Oversimplification and meaning loss | Simplified web views and summaries can omit constraints, exceptions or required effects. |
| P05 | Difficulty making reliable engineering decisions | Mixing processing commentary with conclusions, repeated loss of scope and unsupported or incomplete evidence contribute to misunderstandings and wasted effort. |

**Boundary note:** P05 includes an AI-interaction continuity problem. A visual document may help the reader recover context but is not expected to solve agent reasoning loops or orchestration behavior.

## 3. Scope and boundaries

**In scope:** Research and evaluate human-facing presentations of existing EJJ Markdown for understanding objectives, requirements, use cases, architecture, algorithms, design alternatives and verification evidence. Study reader behavior and information structure. Use the existing 27-method catalogue as candidate techniques; combinations remain unapproved.

**Out of scope:** Replacing or redesigning the EJJ Markdown format; rewriting engineering requirements; summarizing away decision-critical detail; changing implementation, engineering methodology or AI-agent behavior; treating one visual layout as universally suitable.

**Source-of-truth rule:** EJJ Markdown remains authoritative. A derived human view must preserve source meaning and explicitly distinguish source facts, proposals, assumptions, simulated examples and actual evidence.

## 4. Success criteria to evaluate later

These are evaluation criteria, **not measured achievements or newly approved implementation requirements**.

| ID | Criterion | How to assess it |
| --- | --- | --- |
| S01 | Accurate comprehension | Can a reader correctly explain a requirement, including its conditions and exceptions? |
| S02 | Efficient navigation | Can a reader find the objective, constraints, related requirements and supporting evidence without rereading everything? |
| S03 | Correct decisions | Can a reader distinguish viable options or supported acceptance claims using the actual information shown? |
| S04 | Reduced reading effort | Compare time, perceived effort and willingness to engage against the existing Markdown reading experience. |
| S05 | Meaning preservation | Check that no source condition, exclusion, relationship, status or decision-critical detail is silently omitted, changed or invented. This is mandatory even if other metrics improve. |

No numerical improvement target has yet been agreed; later evaluation must specify comparable tasks and an answer key before interpreting results.

## 5. Readiness decision

**Define is confirmed complete and approved.** All five outputs are available and no further broad Discovery or questionnaire is needed to describe the problem. Remaining unknowns—relative benefit of visual combinations, individual preferences and maintenance cost—are matters for subsequent evaluation, not blockers to completion of Define.

**Next stage:** Develop, when EJ chooses to proceed: compare a small number of candidate human presentations against the *same* authoritative EJJ source, without presupposing which method wins.

## References

- [Combined 27-method catalogue](methods.md)
- [Existing visual engineering research](../research/visual-engineering-research.html)
- [Second research report](../research/visual-engineering-docs-research.html)
- [EJ Engineering Foundations](https://github.com/661818yijack/ej-engineering-foundations)
- [EJJ Requirements Standard](https://github.com/661818yijack/ejj-requirements-standard)
