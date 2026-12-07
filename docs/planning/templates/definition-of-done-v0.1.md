---
format_version: 1
id: visual.requirements.definition-of-done-template
kind: project-record
record_state: working
version: "0.1"
updated: "2026-12-07"
based_on: "docs/planning/three-phase-planning-units-v0.1.md"
---

# Definition of Done — Reusable EJJ Template

**Purpose:** Use the same compact Definition of Done (DoD) record structure when planning and closing any of the [13 agreed planning units](../three-phase-planning-units-v0.1.md). Fill criteria only for the unit currently being planned.

**Decision:** The **template structure and evidence/stop rules** are the default. This file is a reusable **unfilled template**, not an approved completion checklist or permission to implement. Each populated baseline must be agreed for that unit before it is used to declare completion. The number of criteria and exact tests are **not** fixed here.

**Grounding:** [Project scope](../../project-scope-v0.1.md), [verification strategy](../../verification/verification-testing-strategy-v0.1.md), [telemetry decision](../../architecture/telemetry-feedback-and-learning-v0.1.md), [EJJ Engineering project-record template](https://github.com/ejacklab/ejj-engineering/blob/main/src/skills/ejj-rrdp/references/templates/project-record.md) and [F06 Sufficient Quality](https://github.com/661818yijack/ej-engineering-foundations/blob/main/06-sufficient-quality.md).

## 1. Target — which result is being accepted?

Copy the following fields into the actual DoD record for a planning unit:

| Field | Fill for the current unit |
| --- | --- |
| **Unit ID** | One of `P1-01` through `P3-04`; keep its agreed ID |
| **Expected outcome** | What must visibly work or exist when this unit is done |
| **Accepted scope reference** | Relevant approved plan/requirements and exact revision |
| **Constraints** | Applicable source-integrity, security, phase or integration guarantees |
| **Approval reference** | Who agreed this unit's criteria and which baseline revision was approved |

An unspecified approval reference means the actual DoD is **not yet accepted**. Do not invent one. Do not require an additional planning unit just to fill this template.

## 2. Completion criteria — what is observably done?

For each **necessary** criterion, record a stable ID and an observable result. State the input/condition and the expected behavior. If a criterion is conditional, record its trigger and leave applicability unresolved until the trigger is evaluated. Optional improvements must not silently become release blockers.

The structured fields below deliberately match the existing EJJ Engineering `readiness.py` **`dod.baseline` / `dod.checklist`** interface. The two entries are placeholders; substitute the *same accepted criterion* in both baseline and checklist when instantiating this template.

```yaml
{
  "target": "<PLAN-ID>",
  "stage": "planning",
  "dod": {
    "baseline": [
      {
        "id": "<PLAN-ID>.DOD-01",
        "name": "<Necessary outcome or guarantee>",
        "mandatory": true,
        "applicable": true,
        "criterion": "Given <representative input and condition>, when <behavior is exercised>, then <observable expected result and relevant constraint>."
      }
    ],
    "checklist": [
      {
        "id": "<PLAN-ID>.DOD-01",
        "name": "<Necessary outcome or guarantee>",
        "mandatory": true,
        "applicable": true,
        "criterion": "Given <representative input and condition>, when <behavior is exercised>, then <observable expected result and relevant constraint>.",
        "status": "pending",
        "verified": false
      }
    ]
  }
}
```

**How to use it:**

- Add only criteria that trace to a necessary accepted outcome, constraint or relevant risk. For each proposed required item ask: *If omitted, which agreed result would be unverified?*
- Preserve the approved `dod.baseline`; update `dod.checklist` as work proceeds. A changed required criterion, removal, or downgrade to optional needs the owner's authorization and a change record.
- Use `mandatory: false` for agreed optional work. Use `applicable: "unknown"` only when the condition is truly unresolved; record the applicability condition in the surrounding record.
- Keep `status: "pending"` and `verified: false` until actual results are evaluated. A completed task, an existing file or a green CI badge is not sufficient by itself.
- Do not use an empty checklist, dummy criterion, a test that exercises no applicable behavior or `verified: true` without supporting evidence to obtain a passing verdict.

## 3. Evidence — what actually happened?

Maintain an evidence record for each satisfied required criterion. One evidence item can support several criteria when it truly exercises all of them.

Minimum evidence fields:

| Field | What to record |
| --- | --- |
| **Criterion ID(s)** | Exactly which required result the evidence supports |
| **Observed revision and inputs** | Actual code/source revision and fixture or test input, not merely a planned revision |
| **Method and expectation** | Command/test/review/demonstration used, and what success should look like |
| **Actual observation** | Measured output, comparison, result, failure or reason a check was not executed |
| **Evidence location** | Log, test report, artifact, diff or reproducible reference |
| **Verification status** | `REPORTED` when only asserted; `VERIFIED` only after a meaningful check against evidence |

Example **evidence record shape**, compatible with the EJJ project record's evidence vocabulary (placeholder only):

```yaml
{
  "evidence": [
    {
      "id": "<EVIDENCE-ID>",
      "supports": ["<PLAN-ID>.DOD-01"],
      "revision": "<ACTUALLY-OBSERVED-REVISION>",
      "input": "<ACTUALLY-USED-FIXTURE>",
      "command": "<EXECUTED-CHECK-OR-METHOD>",
      "exit_code": null,
      "expected": "<EXPECTED-OBSERVATION>",
      "observed": "<ACTUAL-RESULT-OR-NOT-YET-EXECUTED>",
      "location": "<ARTIFACT-OR-LOG-REFERENCE>",
      "verification": "REPORTED"
    }
  ]
}
```

Never fill the placeholders as if an experiment actually ran. Report how many cases or assertions were *executed*, which were skipped, and which claims are unsupported when this matters to the verdict. The EJJ readiness checker evaluates **declared fields**; it does not independently prove the evidence is authentic or that a test is meaningful.

## 4. Verdict — stop, continue or report a blocker

Apply **F06** to the accepted unit scope, using actual supporting evidence:

| State | Required condition | Next action |
| --- | --- | --- |
| **Complete** | Promised outcome and all applicable required criteria are supported by meaningful evidence; no blocking issue remains | Deliver and stop; record material limits |
| **Incomplete** | Required work, correction or evidence remains and authorized feasible work can continue | Do only the affected work and recheck the affected guarantees |
| **Blocked** | A required condition cannot be established within access, authority, safety or applicable limits | Preserve progress; report the exact blocker and needed decision/input |

Include a short completion note: **state**, **evaluated revision**, **unmet criterion IDs**, **blocking issues**, **deferred optional items**, and **evidence references**.

**Important distinction:** The existing EJJ `readiness.py` uses machine results `DONE`, `NOT_DONE` and `UNKNOWN`. Those results are aids to evaluation, **not automatic equivalents** of F06's three human-facing states. In particular, a `NOT_DONE` or `UNKNOWN` result must not be silently relabelled Complete; feasibility and authority determine whether work is Incomplete or Blocked.

A phase is not deemed complete merely because a set of unit checklists exists. When a phase-exit verdict is needed, evaluate the phase's agreed outcome and integration evidence using this same structure; do not create a second incompatible template.

## 5. Change record — preserve the accepted baseline

| Field | Fill when a material change is made |
| --- | --- |
| Date and decision reference | Why the actual baseline needed a change and who authorized it |
| Affected criteria | Stable criterion IDs added, superseded, changed, removed or reclassified |
| Effect on existing evidence | Which prior observations still hold and which affected checks need rerunning |

**Stop rule:** Once the promised outcome and all applicable required criteria have genuinely sufficient evidence, report **Complete** and stop discretionary work. More checks or polish require a concrete unresolved criterion or meaningful risk, not pursuit of impossible 100% certainty.

## Template review (structural only)

| Check | Result |
| --- | --- |
| EJJ Markdown layout: YAML front matter + Markdown | Designed accordingly |
| Retains existing EJJ `dod.baseline` and `dod.checklist` vocabulary | Yes; not a replacement checker |
| Criteria separated from evidence and from the verdict | Yes |
| Prevents vacuous `DONE` from blank checklists or unrun checks | Explicit rule; runtime enforcement depends on real evaluation |
| Optional items and conditional applicability distinguished from required items | Yes |
| Avoids freezing sample methods, thresholds or examples as global rules | Yes |
| Preserves source, approved scope and authority to change criteria | Yes |

**Review limitation:** This is an engineering template review. No live planning unit has been evaluated and no tests or implementation gates have been executed by creating this document.

## Change log

- 2026-12-07 — Created one reusable Definition of Done structure for all 13 planning units, consistent with EJJ project records and F06, without preapproving the contents of any particular unit's checklist.
