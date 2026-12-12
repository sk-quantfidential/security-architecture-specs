# Security Architecture Specification

**SPEC-SEC-001 · v1.0.0** · Dec 11, 2026 · @Kingo

## 1. Document control and hierarchy

This specification states the security outcomes the platform must achieve; it names no algorithm, product or standard as a requirement. Cryptographic choices live in REG-CRY-001, implementation in SEC-PAT-001, and each project's obligations in SPEC-SEC-003.

| Field | Value |
| --- | --- |
| Document ID | SPEC-SEC-001 |
| Version | 1.0.0 |
| Classification | Internal architecture standard |
| Owner | Head of Security Architecture |
| Approvers | CTO and CISO (to be named) |
| Companions | SPEC-SEC-002 (reviewed jointly); SPEC-SEC-003 (project requirements) |
| Review | Every 12 months, jointly with SPEC-SEC-002 and SPEC-SEC-003, and on any trigger in section 15 |

### Security document set

| Tier | Document | Says | Changes when | Approved by |
| --- | --- | --- | --- | --- |
| 1 Policy | SPEC-SEC-001 Security Architecture Specification | What must be true of the platform, and why | Best practice, regulation or the platform's risk profile changes | CTO and CISO |
| 1 Policy | SPEC-SEC-002 Cryptographic Management Specification | How cryptography is governed | As above, reviewed together with SPEC-SEC-001 | CISO |
| 1 Policy | SPEC-SEC-003 Project Security Architecture Requirements | What every project must demonstrate, at a depth set by its assurance level | As above | CTO and CISO |
| 2 Control list | REG-CRY-001 Cryptographic Algorithm and Protocol Register | Profiles, their dispositions and risk basis, library minimums, known vulnerabilities | Cryptanalytic, regulatory, vendor or vulnerability events; at least quarterly | Cryptography Owner; CISO and a second signer for any loosening (SPEC-SEC-002 section 3) |
| 3 Implementation | SEC-PAT-001 Security Architecture Patterns | How engineers build it, through purposes and the platform SDK | Register changes, platform or tooling changes, incident lessons | Head of Platform Engineering, with Security Architecture review |
| Project | Project Security Architecture Specification and declaration | How one project meets SPEC-SEC-003 | With the project | Per SPEC-SEC-003 gates |

### Precedence and versioning

1. **Domains.** SPEC-SEC-002 governs cryptography; this specification governs everything else; SPEC-SEC-003 sits beneath both and may only add obligations. A conflict between tier-1 documents is a defect raised to the joint review, never resolved locally by choosing the stricter text.
2. **Lower tiers.** A lower tier may be stricter than a higher tier, never weaker. On conflict the higher tier prevails and the lower tier is corrected.
3. **Versions.** Every document in the set uses semantic versions (major.minor.patch) and is released independently. Each document states the minimum versions of the others it depends on; each SEC-PAT-001 release states the REG-CRY-001 range it supports.
4. **Register releases are production changes.** A REG-CRY-001 release can change running behaviour without a software release, by design. Each is therefore signed, staged, applied to a canary environment first and reversible, under the controls in SPEC-SEC-002 section 3.
5. No tier-1 document is re-issued solely because the register or the patterns changed.

## 2. Purpose and scope

The trading and risk platform must stay secure when its infrastructure, its suppliers and the cryptography it relies on change. Security is an architectural invariant: it is enforced by the platform's structure and its delivery pipeline, not by the environment it runs in.

**Scope.** All production, staging, development and disaster-recovery environments; all internal and external services; all suppliers that process or protect firm data; digital-asset custody and signing systems.

**How requirements are written.** Each requirement states a property to achieve and the evidence that proves it. Standards and frameworks are cited only as evidence mappings (section 16). Where a requirement depends on a cryptographic mechanism, it names a profile class (for example, "an approved service-to-service transport profile") and REG-CRY-001 names the profile that currently satisfies it.

**Design basis.** Zero trust principles and Clean Architecture boundaries. Environments that cannot meet these requirements are non-conforming and must be adapted before deployment.

### 2.1 Normative references

Infrastructure controls owned by other firm standards are adopted by reference, not restated. Where no standard exists, the gap is recorded here and closed by a new standard or a clause in this document.

| Control area | Owning standard | Status |
| --- | --- | --- |
| Network segmentation, ingress and egress | Network security standard | To be confirmed |
| Cloud identity and access management | Cloud security standard | To be confirmed |
| Host, container and runtime hardening | Hardening baseline | To be confirmed |
| Secure software development and build | Secure development standard | To be confirmed |
| Change management | Change management policy | To be confirmed |
| Incident management | Incident management policy | To be confirmed |
| Logging retention and access | Logging standard | To be confirmed |
| Endpoint and privileged-workstation security | Endpoint standard | To be confirmed |

Each row names the owner and version once confirmed; a row still unconfirmed at approval is an open item, not an implicit exemption.

## 3. Security axioms

Seven axioms are non-negotiable; every later section applies one or more of them.

1. **Zero implicit trust.** Nothing is trusted because of network location, VPC, namespace, DNS, VPN, environment label, ownership or past behaviour. Trust is established cryptographically, evaluated continuously and revocable.
2. **Identity precedes connectivity.** Reaching a service grants nothing. A caller is identified, the identity is verified by the peer, the action is authorised, and only then is the connection used.
3. **Authorisation includes domain logic.** Business rules with security effect are enforced in the domain, not only by gateways or policy engines. Each project defines its own such rules under SPEC-SEC-003; limits, ownership and eligibility checks are typical examples.
4. **Every request crosses a trust boundary.** Service calls, data-store queries, messages, cache and file operations and administrative actions are all authenticated, authorised and attributed.
5. **Compromise is assumed.** Services, credentials, networks, dependencies, administrators and cryptographic algorithms may fail or be broken. The architecture limits blast radius, preserves evidence and supports re-establishing trust.
6. **Controls are invariants.** No control is bypassed because an environment is "trusted", "internal", "development" or "a demo".
7. **Cryptography is inventoried and replaceable.** No key, certificate, library or protocol is used before it is admitted to the register. No algorithm is named in application logic. Replacing an algorithm is a measured capability: most changes are configuration-only; some need library or protocol work, within the lead times set in SPEC-SEC-002.

## 4. Clean Architecture security model

Each control has one owning layer, which is accountable for it; other layers may enforce it again for defence in depth. A change of mechanism, such as a new signature algorithm, is owned by infrastructure configuration and never requires a change to business logic.

**Four distinct concepts.** Identity (who is acting), delegation (on whose behalf), permission (what may be attempted) and business authority (whether this operation is permitted now, in this context) are represented separately. None implies another.

| Layer | Owns | Must enforce | Must never |
| --- | --- | --- | --- |
| Domain | What must always be true | Project business invariants (SPEC-SEC-003), state integrity, irreversible-action constraints | Trust identity claims without application-layer validation; call cryptographic primitives |
| Application | Who may attempt which action | A verified security context on every use case; permission and business-authority checks before domain execution; delegation rules; idempotency; audit attribution | Parse tokens or certificates; choose algorithms |
| Infrastructure | Who is calling, and with what protection | Identity verification, transport protection, key and secret delivery, policy distribution, audit transport; the crypto port and protocol adapters | Make business authorisation decisions; widen delegated authority |
| Interface | Is this input safe to process | Authentication before use-case invocation; schema validation; rate limiting; security-context creation from verifiable claims; output sanitisation | Pass unauthenticated or unvalidated input inward |

**Crypto port and protocol adapters.** Application code obtains cryptographic operations (sign, verify, seal, open, MAC, derive) only through the crypto port, naming a purpose rather than an algorithm. Protocol stacks (TLS, SSH, VPN, database drivers) use their native libraries, configured from the register by the platform's protocol adapters. Neither application code nor service teams select algorithms.

## 5. Trust model, actors and isolation

Seven kinds of actor are recognised; each authenticates with a mechanism matched to its risk, has a managed lifecycle, and shares no credential with any other.

| Actor | Authentication property | Authorisation | Lifecycle |
| --- | --- | --- | --- |
| Human users | Federated identity with phishing-resistant multi-factor authentication; session no longer than 8 hours | Role- and attribute-based, least privilege | Joiner, mover, leaver; quarterly access review |
| Service workloads | Platform-attested workload identity on an approved WID profile; no static secrets | Explicit per-service permissions, checked per action | Issued at start, renewed automatically, revoked on decommission |
| Machine clients (external systems calling in) | Dedicated credential per client on an approved external profile; mutual authentication where the client supports it | Scoped to named operations and resources | Registered owner; rotation per SPEC-SEC-002; revoked when the contract ends |
| Automated actors (batch jobs, schedulers, agents) | Workload identity of the runner; no human credentials | Bounded mandate: named operations, resources, ceilings, duration | Mandate expires; renewal is an approval |
| Platform operators | Hardware-backed multi-factor authentication | Just-in-time, time-limited elevation; no standing production access | Section 10 |
| Control plane (identity provider, CAs, key stores, policy distribution, register pipeline, audit) | Strongest available credentials; keys at the validated-hardware protection level | Separately administered; dual control for key operations | Ceremony records audited independently |
| External dependencies | Dedicated credentials per counterparty, on an approved external profile or a recorded exception | Least privilege, with read, mutation and administration separated where supported | Section 13 |

**Isolation.** Tenants and legal entities are isolated at every layer that holds their data or acts for them: separate authorisation scope, separate encryption keys, and no shared mutable state without an explicit tenant key. Resource-level authorisation is enforced by the service that owns the resource.

**Trust-root bootstrap.** Each control plane's root of trust (workload attestation, configuration-signing root, CA roots) is provisioned by a recorded ceremony, delivered to workloads by platform attestation or the signed image, and has a documented recovery procedure. No control plane depends for its own trust on a plane it secures.

## 6. Security control planes

Security is delivered by six control planes with named owners; each is operated independently so the failure of one does not disable the others, and each has a stated failure contract.

| Plane | Delivers | Owner |
| --- | --- | --- |
| Identity | User identity, sessions, multi-factor authentication | Identity lead |
| Workload trust | Workload attestation, workload credentials, trust bundles | Platform engineering |
| Authorisation | Policy authoring, signed policy distribution, decision points co-located with services | Security architecture |
| Cryptography and key management | Asset register, REG-CRY-001 and its release pipeline, crypto port, key stores and HSMs, exceptions, known vulnerabilities | Cryptography Owner (SPEC-SEC-002) |
| Audit and telemetry | Security events, attribution, evidence integrity, cryptographic usage telemetry | Security operations |
| Software supply chain | Build provenance, artefact signing, SBOM and CBOM, deployment and runtime admission | Platform engineering |

### 6.1 Failure contracts and revocation clocks

Every credential and configuration class has one stated lifetime, renewal point and revocation path, measured end to end in drills. Revocation is distributed to reachable enforcement points within the stated target; established sessions are terminated or prevented from exercising revoked authority as the enforcement mechanism allows; disconnected enforcement points remain bound by credential expiry and configuration-staleness limits. Stronger guarantees during network partitions need freshness or lease mechanisms, and projects identify where the residual exposure is unacceptable. Projects decide how each business operation behaves under these failures (SPEC-SEC-003); they may not assume better behaviour than this table.

| Class | Maximum lifetime | Renewal | Revocation reaches enforcement | Established sessions and caches |
| --- | --- | --- | --- | --- |
| Workload credential | 24 hours | At 50% of lifetime; alarm at 75% | Deny-list at decision points within 60 seconds | Connections from the revoked identity drained within 5 minutes |
| User session | 8 hours | Re-authentication | Session store within 1 minute | Streaming sessions closed within 1 minute |
| Signed access token | 15 minutes | Re-issue | Verification key withdrawn within 5 minutes | Tokens already issued die within their lifetime |
| Authorisation decision cache | 5 minutes | Re-evaluate | Flushed at once on any credential, key or entitlement revocation |  |
| Policy bundle | Until replaced | Poll and push | New bundle active within 5 minutes | Last verified bundle used for at most 15 minutes when distribution fails, then deny |
| Crypto configuration (register release) | Until replaced | Signed release | Emergency restrictions active within 5 minutes; other releases after approval (6.3) | Ports refuse configuration older than the minimum version |
| Public certificate | Public CA rules | 30 days before expiry | Revoked within 24 hours of confirmed compromise |  |
| Data-encryption key | SPEC-SEC-002 limits | Usage budget or schedule | Decrypt rights withdrawn within 5 minutes | Cached unwrapped keys discarded at once |

**Control-plane outage behaviour.**

| Plane unavailable | Platform behaviour |
| --- | --- |
| Identity | No new logins; sessions run to expiry |
| Workload trust | Running workloads keep credentials until renewal fails at 75% of lifetime, then alarm; no new workloads start |
| Authorisation distribution | Last verified bundle for at most 15 minutes, then deny |
| Key store | Unwrapped data keys cached in memory for at most 15 minutes, then fail closed. Signing for operations a project marks high-consequence is never served from cache |
| Audit | Buffer locally to a bounded size; when full, refuse state-changing operations (6.2) |
| Supply chain | No new deployments; running workloads continue |

### 6.2 Audit integrity

Sequencing, hash chaining, signing and independent storage provide evidence of integrity and support detection of missing or modified records. They do not, on their own, establish the completeness of events generated by a compromised source. Operations that require mandatory audit evidence do not proceed when it cannot be durably recorded.

1. Events carry a per-source sequence number; gaps are detected and alarmed.
2. Time comes from an authenticated, monitored time source; drift beyond 1 second raises an alarm.
3. Evidence is hash-chained and signed in batches at source, and stored in a store administered separately from the systems it records.
4. When a local buffer fills, the service refuses state-changing operations rather than discard events (block, not drop).
5. Retention and access follow the logging standard (2.1); business evidence content and retention are set by each project under SPEC-SEC-003.

### 6.3 Register integrity

Whoever can publish a register release can change every service's cryptography, so the fast path is limited to a fixed list of restrictive operations.

1. **Tightening** (emergency path): one authorised signer may publish only these operations: revoke a key, disable a profile, remove a profile from an accept list, suspend an exception. The emergency signer can never publish a replacement register. Applied at once.
2. **Loosening** and every other change follow ordinary maker-checker approval; changes that add acceptance, improve a disposition or grant or extend an exception also need the CISO and a 24-hour delay before activation, except under a declared incident.
3. Every release is recorded in an append-only transparency log; crypto ports reject a release whose version is lower than one already applied.

## 7. Boundary model

Seven boundaries define where controls apply; each names the profile classes it uses, and REG-CRY-001 names the profiles currently approved for each class.

| Boundary | Required properties | Profile classes |
| --- | --- | --- |
| North-south (external to platform) | Encrypted, server-authenticated transport using the strongest version the peer supports; forward secrecy; quantum-resistant key establishment for data whose confidentiality lifetime requires it; user and machine-client authentication; session management; rate limiting; schema validation; every request logged | TLS-EXT, TOK-SIG, TOK-SYM, REQ-SIG |
| East-west (service to service) | Mutually authenticated, encrypted transport; quantum-resistant key establishment; caller authorised per action; authority taken only from verifiable original claims | TLS-INT, WID, CTX |
| Counterparty circuits | Private or legacy links to exchanges, brokers and banks that cannot carry an approved transport profile; named peers only. Private connectivity gives network isolation; it is not by itself evidence of confidentiality, peer authentication or integrity, and any missing property is recorded against the integration | PRIV-CIRCUIT |
| Application (infrastructure to use case) | No use case runs without a verified security context; permission and business authority checked before execution; validated input | None (structural) |
| Data (service to store) | Identity-based authentication to every store; encryption at rest with keys separated from data administrators; access logged by identity; tenant separation | ENV, TLS-INT |
| Administrative (operator to platform) | Hardware-backed authentication; just-in-time elevation; approval; session recording; separation of duties | SSH-ADM, VPN |
| CI/CD (build to runtime) | Signed artefacts verified at admission and at runtime; recorded provenance; dependency and cryptographic inventory checked | ART-SIG, POL-SIG |

**Rules for every boundary.**

1. Mutual authentication is never sufficient on its own: the authenticated identity must be authorised for the specific action.
2. A service may forward or narrow another principal's authority, never assert or widen it. Propagated context proves who forwarded it; the authority inside it must be verifiable back to its original issuer.
3. TLS 1.3 early data (0-RTT) is disabled on every listener. Session resumption never outlives the credential that established the session, and revocation invalidates resumption.
4. A legacy or classical-fallback profile is offered only on a dedicated listener for named peers under an exception; it is never added to a shared listener's negotiation list.

## 8. Deployment profiles

The security model is identical in every environment; only the scale and hosting of the control planes differ.

| Profile | Allowed | Required | Forbidden |
| --- | --- | --- | --- |
| Developer | Local, reduced control planes; locally issued workload credentials from a development trust root; local policy bundles; mocked external services | Services authenticate to each other; authorisation unchanged; the crypto port and security context used exactly as in production; audit enabled | Production secrets, production trust roots or production data; disabling identity, authorisation or the crypto port; issuing on Red profiles (Red artefacts are allowed only as negative-test fixtures in non-deployable test code) |
| Staging | Smaller scale; verbose logging | Same control planes as production in a separate trust domain; artefacts identical to production; same REG-CRY-001 version | Shortcuts not present in production |
| Production | None beyond this specification | Full workload attestation; managed trust roots in validated hardware; central policy distribution; immutable audit; admission control; only Green or excepted Amber profiles | Any bypass mode |

## 9. Mandatory and forbidden patterns

These properties are mandatory in every service; SEC-PAT-001 shows how to meet each one, and the pipeline and runtime admission check them where they can.

### Mandatory

1. **Workload identity.** Every service has its own cryptographic identity; no shared credentials.
2. **Mutual authentication.** Every service-to-service call is mutually authenticated on an approved TLS-INT profile.
3. **Explicit authorisation.** Every operation is authorised for the calling identity; authentication alone grants nothing.
4. **Verifiable authority.** Delegated or propagated authority is verifiable back to its original issuer; intermediaries only narrow it.
5. **Secret minimisation.** Services hold no long-lived secrets; credentials are delivered at runtime against workload identity.
6. **Crypto through the port.** Application cryptography goes through the crypto port by purpose; outputs carry profile and key identifiers.
7. **Admission before use.** Every key, certificate, library and protocol profile is admitted to the register before production use. Short-lived assets are admitted by their issuer and template; instances are reconciled continuously from telemetry. No secret material is ever recorded in the register.
8. **Immutable audit.** Security events are attributable and tamper-evident (section 6.2).
9. **Signed configuration.** Policy and crypto configuration are signed, verified over the exact bytes loaded, and protected against rollback.
10. **Secure bootstrap and continuing compliance.** A service obtains and verifies identity, secrets, policy and crypto configuration before serving traffic, and keeps re-checking them while it runs.

### Forbidden

Violations fail code review, the release gate, deployment admission or runtime admission.

- Static or shared service credentials; shared service accounts.
- Private or symmetric keys exported beyond their approved protection boundary. Approved protocol implementations and workloads may hold key material in memory where their profile permits. Group keys may be shared for confidentiality only; origin is never proved by a shared symmetric key.
- Trust by network location; unauthenticated service calls.
- Identity or authority headers that are unsigned, unbound to the peer, or asserted by a forwarder.
- Hard-coded secrets; secrets in images, repositories or plain configuration.
- Cryptographic primitives called by application code outside the port; algorithms named in application code.
- An algorithm chosen from untrusted input (for example a token header naming its own algorithm).
- New issuance on a Red profile in any environment; acceptance of a Red profile except under a runtime-enforced migration exception; acceptance of any compromised key.
- Amber profiles in production without a live exception.
- Unregistered cryptographic libraries, keys or certificates.
- TLS 1.3 early data.
- Production bypass modes; unaudited break-glass.
- Direct database access without workload or user identity.
- Credentials that outlive the lifetimes in section 6.1 and SPEC-SEC-002.

## 10. Administrative security

No one holds standing write access to production; every elevation is approved, time-limited, recorded, and ends when it expires or the person's credentials are revoked.

| Role | Authentication | Maximum session | Approval |
| --- | --- | --- | --- |
| Platform administrator | Hardware-backed | 4 hours | Per session, by a peer (maker-checker) |
| Security administrator | Hardware-backed | 4 hours | Per session, by a manager |
| Database administrator | Hardware-backed | 2 hours | Per session, by a peer |
| Key-store or HSM officer | Hardware-backed, quorum | Per ceremony | Dual control or M-of-N quorum |
| Developer, read-only diagnostics | Multi-factor | 8 hours | Pre-approved role, recertified quarterly; every session recorded; sensitive fields removed at source. Anything beyond read-only needs per-session approval |

**Privileged endpoints.** Administrative sessions start only from managed, hardware-attested devices through a recording gateway; the gateway cannot be bypassed and enforces the approved scope.

**Session termination.** Sessions end automatically at expiry. Revoking a person's credentials or approval terminates their active sessions within 1 minute.

**Break-glass.** A request states the reason, scope and duration (at most 4 hours) and is logged immutably. A second authorised person approves; the approval binds to that request, requester and scope, expires if unused, and is single-use. Recording must be live before access is granted, and access is revoked if recording fails. Credentials expire on their own at the end of the approved duration. Review within 2 business days. Break-glass to key stores, HSMs or CAs needs dual control and never permits key export.

**Separation of duties.** No one may both write and release a change, change a policy and approve it, administer keys and read the data they protect, or read audit logs and delete them. Role combinations that would allow this are blocked at assignment, not detected later.

## 11. Software supply chain

Only a reviewed, signed, provenance-recorded build whose cryptographic inventory is registered and approved can run in production.

1. **Source.** Protected branches; a reviewer other than the author approves every merge; commits are attributable. Secure development practice follows the referenced standard (2.1).
2. **Build.** Isolated, reproducible builds; provenance recorded for every release, at the maturity level set in SEC-PAT-001.
3. **Inventory.** Every build produces an SBOM and a CBOM, including transitive and bundled cryptographic libraries, linked to the asset register.
4. **Release gate.** The release fails on an unregistered cryptographic library, a library without evidence that known vulnerabilities are fixed (version or distribution backport), a Red profile, an Amber profile without a live exception, or a project declaration that does not match the build.
5. **Signing.** Artefacts are signed on an approved ART-SIG profile with keys at the protection level the profile requires, usable only by the pipeline's workload identity.
6. **Deployment and runtime admission.** The platform verifies signature, provenance and policy before a workload starts, and continuously re-inventories running workloads; a workload whose artefact, libraries or exceptions stop complying is flagged and, after the service level in SPEC-SEC-002 section 8, evicted.
7. **Dependencies.** Vulnerabilities are remediated within the service levels of SPEC-SEC-002 section 8; images and runtimes are rebuilt at least monthly.

## 12. Recovery and trust re-establishment

Planned change and compromise follow different paths: a planned rotation overlaps old and new and can be rolled back; a compromise stops trust in the affected material at once and is never rolled back.

| Situation | Path | Rollback |
| --- | --- | --- |
| Planned key rotation or profile migration | Overlap: new key accepted everywhere, then issued, then old key retired after the longest output lifetime | Yes, to the previous issuing key, while it is still accepted |
| Suspected or confirmed key or credential compromise | Containment: issuance and acceptance stop within the 6.1 clocks; dependants rotated; sessions terminated | Never to the compromised material |
| Profile moved to Red with no compromise | Migration: issuance stops at once; acceptance only under a time-boxed migration exception | Never to issuing on the Red profile |
| Trust-root rollover, including a change of algorithm | Dual trust bundles for at least the longest credential lifetime in use, then removal of the old root | Yes, until the old root is removed, unless compromised |

**Historical verification.** Records signed before a compromise remain verifiable through trusted timestamps and evidence renewal (SPEC-SEC-002 section 9), not by continuing to trust the compromised key.

**Clean redeployment.** From the last known-good signed artefact, on new infrastructure, with new identities and secrets, and with fencing so that obsolete writers cannot modify resources that enforce the current epoch (fencing does not control systems outside the mechanism). Forensic evidence is preserved before anything is destroyed.

Procedures and drills are defined in SPEC-SEC-002 section 8 and implemented in SEC-PAT-001.

## 13. External dependencies

External providers are untrusted but necessary; each is ranked by what depends on it and what its failure or compromise would cost, not by its industry category.

**Ranking method.** For each provider, list the business services that depend on it; take the worst consequence of its failure, and separately of its compromise, across confidentiality, integrity and availability; and add concentration (several critical services on one provider, or one provider's dependency on another). The highest result sets the tier.

| Tier | Worst consequence | Minimum controls |
| --- | --- | --- |
| Critical | Halts or corrupts a critical or important function | Redundancy or tested manual fallback; service-level monitoring; annual assessment; exit plan |
| High | Material financial, legal or client harm | Isolated credentials; enhanced monitoring; annual assessment |
| Medium | Operational disruption | Least privilege; periodic review |
| Low | Inconvenience | Standard controls |

For Critical and High providers, contracts require disclosure of the cryptography they use, notice of cryptographic vulnerabilities within 72 hours, a dated post-quantum roadmap and support for the firm's approved external profiles (SPEC-SEC-002 section 7.3). A connection that cannot meet an approved profile runs only under a recorded exception with compensating controls, or on the counterparty-circuit class (section 7). Each project records its own dependencies and their tiers under SPEC-SEC-003.

## 14. Data protection

Three properties of data are set independently and drive different controls: its classification (harm if disclosed), its confidentiality and integrity lifetimes (how long it must stay secret, and how long signatures over it must stay verifiable), and its retention (how long it is kept).

| Classification | Examples | Protection |
| --- | --- | --- |
| Highly sensitive | Key material, strategies, positions, custody data | Field-level envelope encryption; decryption only by named workload identities; key-establishment profiles rated for its confidentiality lifetime on every path |
| Sensitive | Client personal data, trade history, counterparty data | Envelope encryption at rest; key-establishment profiles rated for its confidentiality lifetime; access logged |
| Confidential | Risk models, internal communications | Encryption at rest and in transit |
| Internal | Operational logs, metrics | Encryption in transit; sensitive fields removed at source |
| Public | Published documentation | Integrity only |

**Rules.**

1. Each project records classification, confidentiality lifetime, integrity lifetime and retention for each data set (SPEC-SEC-003). SPEC-SEC-002 maps lifetimes to the profile classes and effective dates that can protect them.
2. Encryption at rest alone is not access control. Keys are released only to named workload identities; data administrators cannot use decryption keys, and key custodians cannot reach the data.
3. Message streams, caches, backups and exports are data at rest and follow the same rules, including tenant separation.
4. Retention follows legal and regulatory requirements; legal holds suspend deletion; deletion is controlled, recorded and, where keys are per data set, achieved by destroying the key.
5. Records whose integrity lifetime exceeds the expected life of their signature algorithm use trusted timestamps and evidence renewal.
6. Non-production environments use synthetic or masked data, never copies of production.

## 15. Governance, joint review and change triggers

The three tier-1 specifications are reviewed together at least every 12 months, so that architecture, cryptographic policy and project obligations never diverge.

**Joint review.** Chaired by the CISO with the Head of Security Architecture, the Cryptography Owner and the Head of Platform Engineering. It confirms that the specifications reflect current best practice and regulation, that every requirement maps to a risk and a named control owner, that the normative references (2.1) are current, and that REG-CRY-001 and SEC-PAT-001 are consistent with them.

**Triggers for an out-of-cycle joint review.**

- A regulator, standards body or national security agency changes guidance or a timeline.
- A practical attack, or a credible warning of one, against an algorithm class in use.
- A material change to the platform's risk profile, scope, jurisdictions or custody model.
- A major incident whose root cause lies in architecture or cryptographic governance.

**What does not trigger a specification change.** A new profile, a disposition change, a library minimum, or a new or revised pattern. These are handled in REG-CRY-001 and SEC-PAT-001 under their own approval.

**Change and incident management.** Platform changes follow the change management policy and incidents the incident management policy (2.1). This specification adds only the security triggers above, the cryptographic playbook in SPEC-SEC-002 section 8, and project-level duties in SPEC-SEC-003.

**Control ownership.** Every mandatory property in section 9 and every control plane in section 6 has a named owner, an evidence source and a measure in section 17.

**Operating cadence.** Quarterly crypto review and access review; semi-annual policy review and incident exercise; annual penetration test and supplier assessment; continuous vulnerability scanning; automated credential rotation; scheduled platform conformance drills.

## 16. Compliance alignment

Frameworks are used as evidence maps, not as design inputs: each row shows where this specification produces evidence an assessor will ask for. Certification depends on operation as well as design.

| Framework | Evidence produced | Sections |
| --- | --- | --- |
| ISO/IEC 27001 and 27002 | Access control, cryptography, supplier, change and incident controls | 5, 6, 9, 10, 11, 13 |
| SOC 2 Trust Services Criteria | Logical access, change management, monitoring, confidentiality | 5, 9, 10, 11, 14 |
| NIST zero trust architecture guidance | Per-request identity, policy decision and enforcement, continuous monitoring | 3, 6, 7 |
| FCA and PRA operational resilience | Important business services, impact tolerances, recovery | 12, 13 |
| UK GDPR | Security of processing, breach notification | 14; SPEC-SEC-002 section 8 |
| EU DORA (only where an EU entity or EU service is in scope) | ICT risk management, cryptographic controls, certificate register | SPEC-SEC-002 sections 3 to 8 |

Cryptography-specific evidence and mappings are maintained in SPEC-SEC-002 section 10.

## 17. Metrics

The joint review tracks these measures each quarter; baselines are set in the first quarter after approval.

| Metric | Target |
| --- | --- |
| Service calls on an approved TLS-INT profile | 100% |
| Use cases that require a verified security context | 100% |
| Cryptographic operations outside the crypto port (static scan) | 0 |
| Hard-coded secrets detected | 0 |
| Unsigned or unverified artefacts admitted | 0 |
| Production assets on Red profiles without a live exception | 0 |
| Security events captured in the audit plane | 100% |
| Credentials past their maximum lifetime | 0 |
| Revocation drills meeting the section 6.1 clocks end to end | 100% |
| Undetected audit sequence gaps found in reconciliation | 0 |
| Privileged sessions recorded | 100% |
| Production projects with an approved PSAS at their assurance level | 100% |
| Normative references confirmed (section 2.1) | 100% before approval |

Cryptography metrics (register coverage, exceptions, advisory response, migration progress) are defined in SPEC-SEC-002 section 10.

## Summary

The platform enforces identity, authorisation and audit on every request and trusts nothing by default. It states outcomes rather than mechanisms, so it stays valid when standards move. Cryptographic choices change in REG-CRY-001 and engineering practice changes in SEC-PAT-001, without re-issuing this specification.

## Version history

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 11 Dec 2026 | First baseline release. Consolidates the pre-release drafts used to validate the document set against the PSAS-TRAD-001 pilot. |
