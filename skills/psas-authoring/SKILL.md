---
name: "psas-authoring"
description: "Use when drafting or revising a Project Security Architecture Specification (PSAS) and its security/declaration.yaml under SPEC-SEC-003, from project architecture inputs."
---

# Authoring a PSAS

A PSAS records the security decisions only the project can make. SPEC-SEC-003 says what a PSAS must establish; this skill says how to produce one that holds up at review. The governing rule: **derive, don't fill.** Every section heading invites plausible text; a section is finished only when its content follows from earlier sections and agrees with the rest.

## Inputs

Read, in full and at the exact versions you will cite: SPEC-SEC-001, SPEC-SEC-002, REG-CRY-001, SPEC-SEC-003, SEC-PAT-001, and the project's architecture documents. Record the exact versions; never write a range. If any of these documents is missing or only partly available, stop before drafting and list what you need; do not draft sections that depend on text you have not read.

Treat the architecture as an input to question, not a fact. Before writing, list every business capability the project description names (applications, business lines, user journeys) and check that the architecture has components for each. A capability with no component is a finding to raise with the project owner, not a gap to paper over.

## Order of work

Work in this order; each step consumes the previous one.

1. **Capability and operation inventory.** For each capability in scope, list every operation it performs that changes state, discloses data or reaches outside the project. A capability with no operations is incomplete. Then list every authoritative fact your invariants will depend on (limits, thresholds, eligibility, haircuts, assignments, role grants, source rankings) and make sure an inventoried operation maintains each one, or state that the platform does.
2. **Classify each operation** against the SPEC-SEC-003 section 3 table, quoting the criterion that applies. Any operation in an L3 category is a high-consequence operation; there are no others. Read the criteria literally: calling an external service is an L2 criterion only if the call changes state there. An operation that produces an instruction for a person to execute takes the class of the action instructed, unless that person independently checks its material fields against a source outside the project; say which applies. Do not stretch a criterion to reach a level you have already chosen: if an operation does not meet a criterion as written, it is not in that level. Answer separately, with reasons, whether the project supports a critical or important function.
3. **Derive the level.** It is the highest operation level. If you propose a component split, name the components, the operations each holds, and the enforced boundary between them; if you cannot describe how the boundary is enforced, there is no split.
4. **Assets, data classes and lifetimes.** Confidentiality lifetime is how long disclosure causes harm, not the retention period. Credentials and keys get their own class.
5. **Boundaries, threats, invariants, actors**, built from the operation list. Every operation appears in the authority model; every high-consequence operation gets the full section 7 record (instruction content, approvals bound to it, uncertain outcome, stop conditions), not a one-line control. For each invariant, decide the safe direction of failure: a prohibition fails by refusing; a required action (a margin call that must not be missed) fails by escalating to a named person within a stated time, never by freezing its inputs. Where a component enforces its own maker-checker, its compromise bypasses it; say what verifies approvals independently of that component (at L3, SEC-PAT-001 P21 where adopted). For every high-consequence operation, list the facts its prerequisites rest on (a repayment recorded, collateral received, a current valuation) and show that each is maintained under controls as strong as the operation, or verified against an independent source before the operation relies on it. A source is independent only if no one who can perform or approve the operation can write to it: a statement uploaded by such a person is not independent. Check every high-consequence operation that relies on the fact, not only the first one you find (a recorded top-up can enable a collateral return and also suppress a margin call). If the independent source is not in scope, say so and name the dependency or the independent person who checks instead. An automated initiator acts under a bounded mandate that states its ceilings, duration, who can revoke it and how it escalates.
6. **Pattern adoption records.** For each SEC-PAT-001 pattern adopted, copy its Assumptions word for word from the pattern's Assumptions section in SEC-PAT-001 (never a review's wording of them) and mark each Met (with evidence), Gap or Open for this project; for each Limitation, say who covers it. Check the pattern's Problem: a pattern used outside the problem it states is not adopted (for example, workload token binding does not apply to browsers; emergency revocation is not routine session revocation; platform break-glass is not business authority).
7. **Failure matrix and recovery.** One row for every control plane and every declared dependency, including the key store; one column for every critical operation. Recovery covers fencing, restore gates and reconciliation. An operation that a required-action invariant demands is Escalate in every cell where it cannot be taken, never Deny. A degraded mode that removes something an operation needs (step-up authentication, approval verification) means Deny for that operation, even where other operations continue, except for a required action: that rule always wins. An automated mandate that needs no step-up continues; a manual required action escalates through a channel that does not depend on the failed component.
8. **Declaration last**, generated from the PSAS, never written separately.

## Unknowns

Write Open, with a decision ID and an owner, whenever a fact is not known. Never invent a value, and never record an unknown list as empty. An honest Open passes review; an invented value fails it later and costs more.

## Revising a PSAS

Re-derive every section against the current spec versions; do not carry text forward from the previous version because it was there. Start the revision with a disposition table of every finding from the previous review (fixed, where; or not fixed, why), and treat a finding with no entry as not fixed. Mark a finding Fixed only when every part of it is done; otherwise mark it Partly fixed and say what remains. Never point to a superseded version ("as in v0.2"): write the content out. Sections the previous review did not mention still get re-checked: unreviewed is not the same as correct.

## Self-check before handing over

Run every check and fix what fails; report what you could not fix.

- Level equals the highest operation level (per component), and the high-consequence list is exactly the L3 operations.
- No section contradicts another: tolerable loss against recovery point, tenancy statements, "no high-consequence operations" against any listed.
- Every capability named in scope appears in operations, invariants and actors.
- Every adopted pattern has an adoption record, and no design choice breaks a pattern assumption marked Met (for example, idempotency kept outside the effect's transaction; deduplication retention shorter than broker retention).
- Every control claimed against a threat actually addresses that threat's attack path; if a compromised component builds the request, binding that request does not protect it.
- Every declared dependency and control plane has a failure-matrix row.
- Declaration and PSAS agree field by field; versions are exact; unknowns are open, not empty.
- Every invariant's authoritative facts are maintained by an inventoried operation or the platform.
- No statement asserts conformance, completeness or the absence of conflicts while the record that would support it is Open.
- Every profile relied on under an exception has that exception declared; provider-dictated cryptography (for example exchange API signing keys) is recorded as External residual, or as open.
- IDs are identical in the PSAS and the declaration, and the declaration lists everything, not a sample.
- Each L3 category is a SPEC-SEC-003 section 3 category code (EXECUTION, VALUE, CUSTODY, ENTITLEMENT, LIMIT, CONTROL, RECORDS, IRREVERSIBLE), and CIF is answered separately; purposes name profile classes, not profile IDs; transport is not declared as a purpose; the baseline includes SPEC-SEC-003.
- Every Fixed entry in the disposition table is true of the document as it now stands: check each one before handing over.

## Handover

State in the covering note what you derived, what is Open and why, and any findings against the input architecture. Do not review your own PSAS for gate purposes: at L3 the G1 review is by a reviewer who did not author it and does not share your working context.