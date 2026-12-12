# Project Security Architecture Requirements

**SPEC-SEC-003 · v1.0.0** · Dec 11, 2026 · @Kingo

## 1. Document control, purpose and precedence

Every project must show, in a versioned Project Security Architecture Specification (PSAS) and a machine-readable declaration, how it meets the platform baseline and how it protects its own business operations; the depth required scales with the consequence of compromise.

| Field | Value |
| --- | --- |
| Document ID | SPEC-SEC-003 |
| Version | 1.0.0 |
| Status | Proposed for review, not approved |
| Owner | Head of Security Architecture (proposed) |
| Approvers | CTO and CISO; the accountable business risk owner for project risk acceptance |
| Applies to | All projects, services and material changes on the platform |
| Depends on | SPEC-SEC-001 v1.0.0, SPEC-SEC-002 v1.0.0, REG-CRY-001 v1.0.0, SEC-PAT-001 v1.0.0 (minimum versions; each project records the exact versions it was assessed against, section 15) |
| Review | Annually, jointly with SPEC-SEC-001 and SPEC-SEC-002; on material change or incident |

**What it covers.** Each PSAS identifies the project's business operations, assets, trust boundaries, risks, security invariants, control implementation, behaviour under failure and verification evidence. It may incorporate approved project documents by specific reference rather than duplicate them.

**What it does not cover.** Business rules, credit policy, custody arrangements, transaction thresholds and technology choices are project decisions, documented with accountable owners. This standard requires that they are made, owned and enforced; it does not make them.

**Precedence.**

1. SPEC-SEC-001 governs platform security; SPEC-SEC-002 governs cryptography; this standard sits beneath both and may only add obligations.
2. A project may impose stronger controls. No project may redefine platform policy or waive a mandatory control; a departure requires an exception approved under the platform process (SPEC-SEC-002 section 3 for cryptography; the CISO otherwise).
3. A conflict between this standard and a platform specification is a defect raised to the joint review, not resolved locally.

## 2. Normative language, requirement states and applicability

**Shall** denotes a mandatory requirement; **should** a recommendation from which departure must be justified in the PSAS; **may** a permitted option. Every requirement is mandatory unless its applicability condition is absent.

Each requirement in a PSAS has exactly one state. The states are distinct and are never merged in reporting.

| State | Meaning | Blocks which gate |
| --- | --- | --- |
| Met | Implemented, with linked evidence | None |
| Not applicable | The project does not perform the relevant class of operation; the rationale and supporting evidence are recorded | None, once validated by security architecture |
| Open decision | A design choice is not yet made; it has an owner and a due gate | The gate it is due by |
| Gap | Required, not met, no exception | G2 or later, depending on assurance level |
| Excepted | Not met under an approved exception with owner, compensating controls and expiry | None until expiry; an expired exception becomes a Gap |

A project that does not perform a class of operation records it as Not applicable with evidence (for example, no external mutation endpoints exist in the deployment manifest). Silence is never read as Not applicable.

## 3. Assurance levels

Every project is assigned one of three assurance levels by the most severe credible consequence of compromise, not by its size; the level sets how deep each PSAS concern must go and how independent the review must be.

Consequences assessed: confidentiality loss, integrity loss, incorrect business action, financial or legal consequence, loss of availability, and uncertainty about what happened.

| Level | Assigned when the project... | Typical examples |
| --- | --- | --- |
| L1 Standard | Handles data no higher than Confidential, makes no consequential state changes, and calls no external service that changes state | Internal reporting, read-only dashboards, developer tooling |
| L2 Elevated | Handles Sensitive data, changes authoritative internal state, or calls external services that change state reversibly, and performs no operation in an L3 category | Position and risk services, client data services, internal workflow |
| L3 Critical | Performs any operation in an L3 category, each with the code the declaration uses: execution of orders or trades (EXECUTION); movement of value, payments or settlement (VALUE); signing, or custody of keys or assets (CUSTODY); changes to entitlements (ENTITLEMENT), limits (LIMIT) or controls (CONTROL); deletion or retrospective amendment of regulated records (RECORDS); any other operation with an irreversible external effect (IRREVERSIBLE). Also any project that supports a critical or important function (CIF) | Order execution, payments and settlement, custody, limit administration |

Assurance classification considers both the project's direct operations and the credible consequences for other services that rely on its outputs. Projects processing Highly sensitive data receive at least L2, with L3 assigned where the consequences warrant it.

**Derivation.** The level is derived, not asserted. The PSAS lists the business capabilities in scope (section 5), every operation each capability performs, and the classification of each operation against the table above, with the reason. Every capability in scope has at least one operation; a capability with none is incomplete, not Not applicable. Every authoritative fact on which an invariant depends (section 7) is maintained by an inventoried operation or declared as maintained by the platform. An operation that produces an instruction for a person to execute takes the classification of the action it instructs, unless the person executing it independently verifies its material fields against an authoritative source other than the project. The derivation also states, with reasons, whether the project supports a critical or important function. The project's level is the highest of these results, subject to rule 2.

**Rules.**

1. Security architecture assigns the level at gate G0 from the project's own consequence assessment. Lowering an assigned level needs CISO approval.
2. A project's level is the highest level of any of its operations. A project may split into separately assessed components only where the trust boundary between them is enforced and documented; the PSAS then names each component, its level, the operations it holds and the boundary, and the declaration records the same (section 15).
3. A change that adds a higher-consequence operation re-opens G0.

**Review independence by level.**

| Level | Design review | Pre-production security review | Recovery evidence |
| --- | --- | --- | --- |
| L1 | Security champion in another team | Automated conformance and peer review | Documented recovery procedure |
| L2 | Security architecture | Security architecture, with adversarial tests | Tabletop exercise |
| L3 | Security architecture | Reviewer independent of the delivery team and its management line; external where the firm lacks independence | Rehearsed recovery of critical operations, including unknown external outcomes and restored older state |

## 4. Required PSAS concerns

Fifteen concerns make up every PSAS; at L1 several may be brief or Not applicable, while at L3 every applicable one is required in full.

Key: **Full** = complete evidence as described in the section; **Brief** = a short statement with the key facts and owner; **N/A allowed** = may be recorded Not applicable with evidence.

| ID | Concern | Minimum evidence | L1 | L2 | L3 |
| --- | --- | --- | --- | --- | --- |
| PS-01 | Scope and operating context | Service scope, legal entities, environments, users, suppliers, critical operations, exclusions, regulatory applicability, owners | Brief | Full | Full |
| PS-02 | Assets and security objectives | Asset inventory, classification, authoritative sources, confidentiality lifetime, integrity and availability needs, maximum tolerable consequences | Brief | Full | Full |
| PS-03 | Architecture and trust boundaries | Context, data-flow and deployment diagrams; boundaries, identities, privileged paths, dependencies, enforcement points | Data-flow only | Full | Full |
| PS-04 | Threat model | Adversaries, entry points, abuse cases, loss scenarios, residual risk, traceability | Brief | Full | Full, including common-mode compromise |
| PS-05 | Business security invariants | What must remain true under compromise, concurrency, failure and recovery; owners; enforcement points | Brief, where applicable | Full | Full |
| PS-06 | Identity and access | Actor matrix for humans, machines, external and automated actors; delegation, tenancy, entitlement lifecycle, privileged access | Brief | Full | Full |
| PS-07 | High-consequence operations | Per-operation authority, approval, execution, limits, replay and evidence | N/A | N/A allowed | Full |
| PS-08 | Data and event integrity | Lineage, schemas, authoritative state, provenance, ordering, deduplication, freshness, reconciliation | Brief | Full | Full |
| PS-09 | External integrations | Trust assumptions, credential scopes, supplier failure model, uncertain-outcome handling | N/A allowed | Full | Full |
| PS-10 | Platform control adoption | Mapping to platform clauses and patterns; inheritance evidence | Full | Full | Full |
| PS-11 | Degraded operation and recovery | Failure matrix, permitted operations, stop conditions, recovery objectives, fencing, resumption gates | Brief | Full | Full, rehearsed |
| PS-12 | Observability and audit | Security and business evidence, protection, completeness, alerting, response ownership | Brief | Full | Full |
| PS-13 | Delivery and change | Change review triggers, protected build and deploy, configuration governance, release and rollback criteria | Full | Full | Full |
| PS-14 | Assurance and approval | Traceability, adversarial tests, results, open risks, exceptions, sign-off | Brief | Full | Full, independent review |
| PS-15 | Project security declaration | Machine-readable declaration consumed by the release gate and impact query (section 15) | Full | Full | Full |

## 5. Operating context and assets (PS-01, PS-02)

The project shall state what it does, who bears the consequences when it fails, and where its view of the world can differ from external reality.

1. Identify the business capabilities in scope, the operations each supports, and the parties who bear the consequences of failure. This inventory is the input to the level derivation (section 3).
2. Distinguish internal system state from external reality. Identify systems of record, and any data that is derived, estimated, delayed, provisional or externally asserted.
3. Give each material asset (data, configuration, credentials, model, instruction, entitlement, state or external resource) an owner, classification, authoritative source, allowed uses, security objectives and lifecycle.
4. Classify data using the platform classes (SPEC-SEC-001 section 14) and record each class's **confidentiality lifetime** and **integrity lifetime**: how long it must stay secret, and how long signatures over it must stay verifiable. These two values drive the cryptographic profile classes the project may use and whether long-term evidence is needed (section 11).
5. State maximum tolerable loss or disruption where meaningful, including uncertainty in outcome, and link it to the approved business risk appetite.

## 6. Architecture and threat modelling (PS-03, PS-04)

The project shall show every path data and authority take through it, and shall name which single principal or component, if compromised, could cause a high-consequence outcome.

**Diagrams.** A system context diagram, trust-boundary and data-flow diagrams, and a deployment and control-plane dependency diagram, covering normal, administrative, asynchronous, external and recovery paths (L1: data-flow only). Diagrams are kept as source in the project repository so they are versioned with the code.

**Per boundary.** Origin, destination, identities, data classification, permitted operations, enforcement point, cryptographic **purpose and profile class** (not algorithm), and failure behaviour.

**Threat model.** Consider at minimum: external attackers; malicious or compromised users; compromised workloads; privileged insiders; compromised suppliers, credentials, build and configuration pipelines and control planes; manipulated inputs; replay, substitution, race, rollback and availability attacks; correlated failures. Assumptions about trusted components shall be explicit and justified.

For each significant threat, record preconditions, affected assets, attack path, consequences, control coverage, detection, response, remaining exposure and accountable owner. Consider single-component compromise and common-mode compromise across controls presented as independent (shared identity provider, shared pipeline, shared administrator).

**Concentration of power.** Identify whether any single principal or component can cause a high-consequence outcome alone. Remove that power, bound it, or obtain explicit risk acceptance from the accountable business risk owner.

**Method.** The project may use any recognised threat-modelling method, provided the output contains the fields above. The threat model is reviewed at every gate and on every trigger in section 14.

## 7. Business invariants and authority (PS-05 to PS-07)

An authenticated identity, or administrator privilege, never by itself grants authority to perform a consequential business operation; the project shall represent identity, permission and business authority separately and check all three at the point of execution.

**Invariants.** Define business security invariants independently of mechanism. Each invariant states what must not occur, the authoritative facts needed to evaluate it, its enforcement point, and the behaviour when those facts are unavailable or inconsistent. That behaviour fails in the safe direction for the invariant: where an invariant forbids an action, unavailability means the action is refused; where it requires an action (for example, a margin call that must not be missed), unavailability means escalation to an accountable person within a stated time, never silent refusal or a freeze of the inputs on which the action depends.

**Three separate questions** for any operation with material consequences:

| Question | Represented by |
| --- | --- |
| Who is acting? | Identity (user, workload or delegated pair) |
| What may they attempt? | Application permission |
| Is this specific operation permitted now, in this context? | Business authority: limits, state, approvals, mandates |

**High-consequence operations.** Every operation that the section 3 derivation places in an L3 category is a high-consequence operation; other consequential operations remain subject to the invariants and the three questions above. Give each high-consequence operation a stable operation ID (used in the declaration, section 15) and define:

- Initiating actor, subject, tenant or entity, resource, action and permitted delegation.
- Business prerequisites, state or version, limits, authority source and approval steps.
- Exact instruction content, material fields, validity period and independent execution checks.
- Which control is warranted: maker-checker, quorum, bounded automated mandate or another.
- Revocation, cancellation, amendment, reservation, concurrency and idempotency semantics.
- External acknowledgement, finality, uncertain-outcome and reconciliation rules.
- Evidence, monitoring, stop conditions and recovery.

**Approvals.** Approvers are distinct authorised principals and, for human approvals, distinct natural persons. An approval binds to the exact immutable instruction, with scope and expiry; any material amendment invalidates it. Where thresholds apply, aggregation and transaction splitting are addressed. At L3, an approval is verifiable without trusting the service that performs the operation; SEC-PAT-001 P21 is the platform pattern for this.

**Automated mandates.** A bounded automated mandate states permitted operations, resources, ceilings, duration, prerequisites, revocation and escalation. It is never equivalent to unrestricted service access.

**Enforcement.** The enforcement point verifies authority and current prerequisites immediately before the consequential action, or holds a valid atomic reservation or version check that prevents a time-of-check to time-of-use bypass. The PSAS identifies the compromise assumptions under which its enforcement mechanisms remain effective, together with material residual dependencies and concentrations of authority (for example on the initiating service, its database, the policy administrator or the deployment pipeline).

**Prerequisites.** The facts a high-consequence operation relies on as prerequisites (for example, that a loan is repaid, that collateral has been received, or the current loan-to-value ratio) are maintained under controls no weaker than the operation itself, or are verified against an independent source before the operation relies on them. A source is independent only if no principal able to perform or approve the operation can write to it; a document entered or uploaded by such a principal is not independent. The PSAS names each such fact, every high-consequence operation that relies on it, the operation that maintains it, and which of the two applies.

## 8. Identity, segregation and access lifecycle (PS-06)

The project shall map every actor, including machines and third parties, to explicit permissions by operation and resource, and shall show that no intermediary can widen the authority it was given.

1. **Actor matrix.** Users, machine clients, service identities, batch jobs, scheduled tasks, support staff and third parties, each mapped to permitted operations and resources.
2. **Isolation.** Tenancy and legal-entity isolation, resource ownership and resource-level authorisation, enforced in the service that owns the resource, not only at the edge.
3. **Delegation.** Delegated claims originate from an authorised source and are carried in verifiable form (platform pattern for delegation). Intermediaries may narrow delegated authority and never widen it.
4. **Lifecycle.** Session and credential expiry, revocation, propagation of entitlement changes to running sessions and cached decisions, joiner, mover and leaver dependencies, and periodic access review.
5. **Privilege.** Privileged access is separate from authority to execute business operations. Identify role conflicts, data-export permissions, break-glass scope, approval independence and the audit evidence for each.

## 9. Data, state and events (PS-08)

Authentic data is not necessarily correct data; the project shall define what makes each input fit for the decision it drives, and how authoritative state is protected from substitution, rollback and duplicate effects.

**Inputs.** Document lineage and semantics, validation, identifiers, units, schema version, timestamps and freshness rules. Where external observations inform consequential decisions, specify validity checks, outlier and missing-data handling, source precedence and fallback.

**Authoritative state.** Define allowed transitions, transaction boundaries, consistency requirements, versioning, concurrency, reservations and correction mechanisms. Protect against unauthorised modification, rollback, substitution across records or tenants, and restoration of stale state. Regulated records meet their domain-specific integrity requirements.

**Asynchronous processing.** Adopt the platform event envelope and idempotent-consumer contract, and define on top of it: persistent operation IDs, producer authority, aggregate identity, causation, ordering, deduplication, retries, quarantine and replay. Where side effects are irreversible, durable effect tracking and reconciliation prevent duplicate execution across retries, restarts and disaster recovery. Broker delivery guarantees are never assumed to give exactly-once external effects.

**Security-sensitive configuration.** Rules, limits, models, mappings, policy and approval thresholds have controlled provenance, independent approval proportionate to impact, an effective time, an immutable version, and can be reproduced for any past decision.

## 10. External dependencies (PS-09)

For every external integration the project shall record which controls are actually enforced, and by whom; a timeout is never treated as a failure.

**Per integration.** Independently verified provider identity; endpoint trust; account and resource mapping; supported authentication and request signing (using the platform request-signing pattern where the provider allows); secret lifecycle; least-privilege permissions, with read, mutation, administration and transfer or settlement permissions separated wherever supported; inbound and outbound validation; reconciliation.

**Where each control lives.** Record whether each control is enforced internally, by the provider, contractually, or not at all. Identify shared infrastructure and concentration risk.

**Criticality.** Rank each supplier by the project operations that depend on it and the consequence of its failure or compromise, using the platform ranking method. Industry category does not set criticality. Criticality also reflects services and decisions that depend on this project's own outputs.

**Consequential instructions.** For each, distinguish acknowledgement, execution and finality; define timeout, duplicate and unknown-outcome handling; retry and inquiry rules; independent evidence; and manual resolution.

**Valuable resources held or executed by others.** For outsourced custody or execution, record legal control, provider-enforced restrictions, authorisation and signing policy, settlement finality, recovery and exit. For direct custody, document the key and quorum design and transaction validation, and declare any protocol-mandated keys as External residual assets (section 11). Record Not applicable where the project has no such capability.

## 11. Platform adoption and the platform/project boundary (PS-10)

The project shall map each applicable platform clause to the component that enforces it and the evidence that proves it; a platform control is inherited only when the project shows it actually covers the project's scope.

**Mapping.** Cover workload and user identity; transport, data and messaging protection; network ingress, egress and segmentation; runtime isolation and cloud permissions; secrets and key access; control-plane trust bootstrap; endpoint and administrative access; dependencies, build provenance, admission and runtime policy; audit and telemetry; non-production isolation.

**Cryptography.** The project declares cryptographic **purposes**, each with its profile class and the data class it protects. It never selects algorithms. It inventories keys, libraries, protocol endpoints and supplier dependencies under SPEC-SEC-002, and uses SEC-PAT-001 patterns or obtains approval for an alternative.

**Inheritance.** A platform-managed control may be inherited only where the project demonstrates its scope, configuration, coverage, operational dependency and failure assumptions. Inheritance does not remove project accountability.

**Pattern adoption record.** For each SEC-PAT-001 pattern the project adopts, the PSAS records each of the pattern's Assumptions as Met (with evidence), Gap or Open in the project's deployment, and, for each of its Limitations, how the project covers it or that it is accepted as residual risk. A pattern is adopted only for the problem it states; a project whose design departs from a pattern's assumptions has not adopted it and obtains approval for an alternative. The pattern's conformance tests are run (section 14).

**Boundary.** The platform supplies each mechanism; the project supplies the decisions that only it can make.

| Concern | Platform supplies | Project declares |
| --- | --- | --- |
| Threat modelling | The obligation and review gates | Its threat model and residual risks |
| Failure behaviour | Failure contracts for each control plane | Disposition of each business operation and numerical tolerances (section 12) |
| Supplier risk | Ranking method | Its dependencies and their criticality (section 10) |
| Audit | Integrity, transport and protection of evidence | Business evidence content, retention and legal holds (section 13) |
| Incident response | Incident policy and cryptographic playbook | Domain-specific response such as fraud and loss handling |
| Protocol-mandated cryptography | The External residual disposition | Which such keys it holds, exposure controls and exit triggers |
| Drills | Minimum drill coverage | Custody and signing drills where it holds such keys |
| Request signing to providers | Reusable request-signing pattern | Provider-specific schemes |
| Long-term evidence | Timestamping and evidence renewal | Which records must stay verifiable, and for how long (integrity lifetime) |
| Events | Signed envelope and idempotent-consumer contract | Ordering and side-effect semantics |

## 12. Degraded operation and recovery (PS-11)

For every material failure or compromise, the project shall decide in advance what each operation does; no degraded mode may bypass a mandatory control.

**Failure matrix.** One row per failure (identity, authorisation, keys and key store, policy, configuration, audit, network, data, supplier, infrastructure, deployment control) and one column per critical operation. Each cell takes one disposition:

| Disposition | Meaning |
| --- | --- |
| Deny | The operation stops |
| Read-only | Queries continue; no state changes |
| Quarantine | Requests are accepted and held for later verified processing |
| Verified fallback | An independently verified alternative path is used |
| Bounded continuation | Pre-authorised continuation within stated limits, duration and stop criteria |
| Escalate | The operation cannot be taken automatically; a named accountable person is notified within a stated time with the facts available, and decides |

Distinguish loss of availability from loss of integrity or trust: a compromised control never allows Bounded continuation. Each continuation states its freshness bounds, risk ceiling, monitoring, automatic stop criteria, who authorises entry and exit, and how emergency restrictions propagate. Cells must be consistent with the platform failure contracts (for example, a cached signing capability cannot outlive its platform-stated maximum). Every cell for an operation that a required-action invariant demands (section 7) is Escalate wherever the operation cannot be taken; Deny is never the disposition for a required action.

**Recovery.** By critical operation: recovery time and point objectives, maximum tolerable outage and maximum tolerable data uncertainty. Also backup integrity, restore and key recovery; isolation from compromised environments; split-brain prevention and execution fencing; clock integrity; handling of in-flight work; reconciliation against independent authoritative sources; explicit resumption criteria.

**Evidence.** Demonstrate recovery to the depth set by the assurance level (section 3). At L3 the rehearsal includes unresolved external outcomes and restored older state.

## 13. Audit, detection and response (PS-12)

The project shall define the evidence each consequential operation leaves behind, so that afterwards anyone can establish who acted, under what authority and policy version, and with what outcome.

1. **Evidence content.** For security-relevant and consequential business events: initiator, effective authority, policy and configuration version, instruction, decision, state transition, outcome, time and correlation ID.
2. **Protection.** Platform audit integrity is inherited (section 11). The project defines access, retention, legal hold and deletion for its business evidence, and independent verification where evidence supports regulated records.
3. **No silent loss.** Bounded buffering and capacity are sized from expected volumes; behaviour on telemetry failure follows the failure matrix (section 12).
4. **Long-term verifiability.** Records whose integrity lifetime exceeds the expected life of their signature algorithm use the platform timestamping and evidence-renewal mechanism.
5. **Detection.** Detectable anomalies, alert thresholds, escalation and incident ownership, including business anomalies (unusual volumes, limit approaches, repeated approvals) as well as security signals.
6. **Response.** Containment capabilities, including revocation and suspension of individual operations. Procedures cover business loss and fraud as well as security compromise.

## 14. Change security and assurance (PS-13, PS-14)

Every requirement shall trace from risk to control to test, and the people who operate a high-consequence control shall not be the people who approve changes to it.

**Review triggers.** Changes to trust boundaries, external providers, privileged or high-consequence operations, regulated activities, authorisation, critical configuration, data classification, recovery design or cryptographic purposes. A REG-CRY-001 release that changes the status of a profile the project uses is also a trigger.

**Change control.** Code and configuration follow the platform supply-chain controls. Changes to controls that govern high-consequence operations receive independent review and cannot be self-approved by the affected operator.

**Traceability.** Each project requirement links to its parent PS clause, risk, control, design artefact, implementation and evidence (record fields in the appendix).

**Tests.** Positive and negative cases; abuse scenarios; privilege escalation; cross-tenant access; replay and duplicate operations; concurrent mutations; compromised services; stale input; unavailable control planes; audit failure; supplier timeout; restore and rollback; split-brain; plus domain scenarios from the project's threat model. The platform conformance suites are run, not rewritten.

Each acceptance test states initial state, actor or adversary, trigger, expected decision and side effect, observable evidence, response bound and recovery conditions. Passing a cryptographic or authentication test does not prove business correctness.

## 15. Project security declaration (PS-15)

Each project keeps a machine-readable declaration in its repository so that the release gate, the impact query and auditors check the PSAS against what is actually built and running.

```yaml
# security/declaration.yaml (versioned with the code)
project: example-service
psas: { id: PSAS-EXAMPLE, version: "1.2" }
assurance_level: L3                        # highest component level
baseline: { spec_sec_001: "1.0.0", spec_sec_002: "1.0.0", spec_sec_003: "1.0.0", reg_cry_001: "1.0.0", sec_pat_001: "1.0.0" }  # exact versions assessed against
owners: { project: "<name>", risk: "<name>", security_architect: "<name>" }
critical_or_important_function: false      # answered in the section 3 derivation
components:                                # one entry unless split (section 3, rule 2)
  - { id: core, level: L2 }
  - { id: execution-gateway, level: L3, boundary: "<diagram or ADR reference>" }
operations:                                # every operation from the section 3 derivation
  - { id: OP-01, capability: "<capability>", component: core, level: L2 }
  - { id: HC-01, capability: "<capability>", component: execution-gateway, level: L3,
      category: VALUE }   # code from section 3
high_consequence_operations: [ "HC-01" ]   # exactly the operations at L3
data_classes:
  - { class: sensitive, confidentiality_lifetime_years: 5, integrity_lifetime_years: 10 }
crypto_purposes:                           # profile classes, never profile IDs
  - { purpose: events.example, profile_class: ENV, data_class: sensitive }
  - { purpose: tokens.internal, profile_class: TOK-SIG, data_class: internal }
patterns_adopted: [ P1, P2, P3, P10 ]      # each with an adoption record (section 11)
dependencies:
  - { supplier: "<provider>", operations: ["<op-id>"], criticality: high }
external_residual_assets: open             # a list, [] only when known to be none, or open
long_term_evidence: []                     # record types needing evidence renewal
exceptions: [ "EX-..." ]
open_decisions: [ "OD-01" ]                # PSAS decision IDs not yet made
threat_model: docs/security/threat-model.md
```

**Rules.**

1. The release gate fails if the running configuration uses a cryptographic purpose not declared, if a declared purpose's profile class cannot protect the declared data class for its confidentiality lifetime, or if a listed exception has expired.
2. The impact query (SPEC-SEC-002 section 8) reads declarations to find affected projects, owners and operations.
3. A change to the declaration is a review trigger (section 14) when it adds a purpose, data class, dependency, high-consequence operation or exception.
4. The declaration summarises the PSAS; where they disagree, the release is blocked until both are corrected. The gate validates the declaration against the build and configuration evidence available to it; this establishes consistency with the inspected artefacts, not the completeness of the project's declared capabilities.
5. The gate also checks the declaration against itself: the assurance level equals the highest component level, and each component's level the highest operation level within it; the high-consequence list holds exactly the operations at L3; baseline versions are exact; no field whose value is not yet known is recorded as empty (it is recorded as open); and a declaration with open decisions cannot pass G3.
6. Each L3 operation's category is one of the section 3 category codes. Cryptographic purposes name profile classes, never profile IDs, so a register release changes profiles without changing the declaration; transport protected under P9 is not declared as a purpose. The baseline includes this standard's own version.

## 16. Approval gates and ownership

Five gates take a project from intake to operation; the assurance level decides who may pass each gate, and no one may approve their own work or accept risk beyond their delegated authority.

| Gate | Required to pass | Passed by |
| --- | --- | --- |
| G0 Intake | Consequence assessment; capability and operation inventory with each operation classified; assurance level derived, per component where split; PSAS and declaration skeleton created | Security architecture |
| G1 Scope and design | Concerns at the depth required for the level: scope, boundaries, critical operations, invariants, threat model, controls and owners; pattern adoption records; consistency between sections (level and operations, failure matrix and dependencies, PSAS and declaration); open high-impact decisions explicitly gated | L1: security champion. L2: security architecture. L3: security architecture, with a reviewer who did not author the PSAS |
| G2 Implementation | Named owners and enforcement points; platform adoption evidence; configuration controls; traceability from requirement to test; declaration matches the build | Security architecture |
| G3 Production | Acceptance tests pass; review at the independence the level requires; recovery evidence at the level's depth; no unaccepted material risk; no Gap; no expired exception; emergency controls operational | L1: security architecture. L2: security architecture with business risk owner. L3: independent reviewer, business risk owner and CISO |
| G4 Operation and change | Controls and exceptions monitored; affected risks and tests re-assessed on material change, incident, register release affecting the project, or evidence of control failure | Project owner, reporting to security architecture |

**Ownership.** The project owner is accountable for completeness. Security architecture validates design. Engineering delivers controls. Independent assurance verifies evidence. The business risk owner accepts residual business risk within delegated authority. The CISO approves security exceptions within policy. Final production approval follows the firm's release governance.

**Small teams.** One person may hold several of these roles, provided no one authors and approves the same artefact, and L3 independence is met by a reviewer outside the delivery line, engaged externally if necessary. An author may be a person or an automated agent; a review by the same agent, or by an agent given the author's working context, is not independent.

## Appendix A. PSAS response template

1. Document control, assurance level and platform baseline versions.
2. Business context, scope, regulatory applicability and exclusions.
3. Capability and operation inventory, each operation's classification and the derived level (per component where split); asset inventory; data classes with confidentiality and integrity lifetimes.
4. Architecture diagrams and trust boundaries.
5. Threat model and risk register.
6. Business invariants and the operation and authority matrix.
7. Access, delegation, tenancy and privileged roles.
8. State, data, event and configuration integrity.
9. External dependencies and where each control is enforced.
10. Platform control mapping, pattern adoption records and cryptographic purposes.
11. Degraded-operation and recovery matrix.
12. Audit, incident and operational monitoring.
13. Acceptance criteria, tests and release gates.
14. Open decisions (with the IDs used in the declaration), exceptions, residual risks and approvals.
15. Link to the project security declaration.

## Appendix B. Traceability record

Fields: project requirement ID; parent PS clause; risk ID; requirement state (section 2); applicability rationale; control and owner; implementation reference; evidence or test ID; exception ID and expiry; residual risk; approver.

**Illustrative row** (not a prescribed business domain):

| Requirement | Risk | Invariant | Enforcement | Failure disposition | Evidence |
| --- | --- | --- | --- | --- | --- |
| PR-001 | Duplicate irreversible action | One approved operation produces at most one intended external effect | Durable operation ID, reservation, execution gateway, provider inquiry | Quarantine on unknown outcome; no blind retry | Concurrent-retry and restore tests; reconciliation log |

## Appendix C. Open decisions

- [ ] Confirm document numbering, ownership and gate approvers.
- [ ] Confirm the assurance-level criteria with one pilot project of each level.
- [ ] Set risk-acceptance thresholds per role, aligned with delegated authorities.
- [x] Add SPEC-SEC-003 to the SPEC-SEC-001 document hierarchy (SPEC-SEC-001 v1.0.0).
- [ ] Agree the declaration schema with platform engineering and build it into the release gate.
- [ ] Name the security champion role and how it is trained and recertified.

**Known limitations, recorded for later revision.** Correlated failures across controls that share an identity provider, pipeline or administrator are covered by the threat model (section 6) rather than by a separate requirement. Approval lifecycle (expiry, re-approval after material change) relies on the existing change-review triggers (section 14) for now. Completeness of the capability inventory cannot be checked mechanically; it relies on review at G1 by someone other than the author. None is a prerequisite for adopting this standard.

## Appendix D. Version history

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 11 Dec 2026 | First baseline release. Consolidates the pre-release drafts, which were corrected through four PSAS-TRAD-001 pilot passes. |
