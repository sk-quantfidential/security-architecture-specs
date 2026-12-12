# Cryptographic Management Specification

**SPEC-SEC-002 · v1.0.0** · Dec 11, 2026 · @Kingo

## 1. Document control and purpose

This specification sets how the firm governs cryptography so that any weakness, whether announced, discovered or suspected, can be located across the estate within hours and removed within defined service levels. It sets outcomes and processes; it names no algorithm as a requirement. The approved algorithms, parameters, protocols and libraries are listed in REG-CRY-001, which changes under section 3 without re-issuing this document.

| Field | Value |
| --- | --- |
| Document ID | SPEC-SEC-002 |
| Version | 1.0.0 |
| Classification | Internal |
| Approver | CISO (to be named) |
| Owner | Cryptography Owner (to be named) |
| Companion | SPEC-SEC-001 v1.0.0 and SPEC-SEC-003 v1.0.0 (reviewed jointly); REG-CRY-001 v1.0.0 (control list); SEC-PAT-001 v1.0.0 (implementation) |
| Review | Every 12 months jointly with SPEC-SEC-001, and on any trigger in SPEC-SEC-001 section 15 |

**Scope.** All production, staging, development and disaster-recovery environments; internal and external services; suppliers that process or protect firm data; digital-asset custody and signing systems.

**Objectives.**

1. Know every cryptographic asset and what depends on it (section 4).
2. Admit only cryptography that meets the criteria in section 5, through named profiles.
3. Manage every key and certificate through a controlled lifecycle (section 6).
4. Replace any algorithm by configuration, not redesign (section 7).
5. Be able to produce an impact list for any advisory within 4 hours, and respond within the severity service levels of section 8.
6. Retire quantum-vulnerable public-key cryptography on the roadmap in section 9.

**Definitions.**

- **Cryptographic asset:** any key, certificate, trust anchor, cryptographic module, library, protocol configuration, token format or API whose security depends on cryptography.
- **CBOM:** cryptographic bill of materials; the machine-readable form of the register.
- **Purpose:** what a cryptographic operation is for (for example, propagating security context). Application code names purposes; it is the application contract.
- **Profile:** a named, immutable definition of an approved construction, or a bounded set of approved constructions, for a purpose. Where alternatives are permitted, the construction actually deployed or negotiated is identifiable through configuration or telemetry. Configuration maps purposes to profiles.
- **Profile class:** the kind of purpose a profile can serve (section 5). Specifications refer to classes.
- **Disposition:** the status REG-CRY-001 gives a profile or primitive: Green, Amber, Red or External residual (section 5), with a recorded **risk basis**.
- **Crypto-agility:** a measured capability to change the profile behind a purpose; section 7.1 classes the changes by effort.
- **Confidentiality lifetime:** how long data must stay secret. **Integrity lifetime:** how long signatures over it must stay verifiable.
- **Key-protection levels:** **validated hardware** (keys generated and used inside a certified module, never exportable); **hardware-backed** (non-exportable keys in a hardware-protected key service without full certification); **software non-exportable** (keys held by the key store and used only through its API). Every profile and key class names the minimum level.

**Control terms.** Each is used only for the case it names.

- **Maker-checker:** one person initiates, a different authorised person approves before it takes effect. Used for approvals: exceptions, register changes, releases, access requests, custody transfers.
- **Dual control:** two or more authorised people must act together; no one can complete the operation alone. Used for generating, importing, exporting and recovering high-value keys.
- **Split knowledge:** each participant holds only part of a secret. Paired with dual control in key ceremonies.
- **M-of-N quorum:** at least M of N named holders take part. Used for HSM administration and custody signing.

## 2. Risks this specification addresses

Every rule here reduces at least one of the fourteen risks below; a rule that maps to none should be removed. Likelihood and impact are scored in the review workshop.

| ID | Risk | Consequence | Sections |
| --- | --- | --- | --- |
| R1 | Unknown cryptography: unregistered keys, certificates, libraries or token formats | Advisories cannot be acted on; blind spots in incidents | 4, 8 |
| R2 | Weak or deprecated algorithms or parameters in use | Data decrypted or signatures forged by classical attack | 5 |
| R3 | Harvest now, decrypt later of long-lived confidential data | Client records, positions and strategies disclosed once public-key cryptography is broken | 5, 9 |
| R4 | Forgery of signatures (PKI, code, tokens, custody keys) | Impersonation, malicious releases, fraudulent transfers | 5, 9 |
| R5 | Key theft, misuse or loss | Breach, forged transactions, unrecoverable data or assets | 6 |
| R6 | Certificate expiry or CA failure | Outage of critical or important functions | 6 |
| R7 | Vulnerable or outdated cryptographic libraries | Remote compromise, key leakage or silent integrity failure | 7, 8 |
| R8 | Weak cryptography at suppliers and counterparties | Breach through a third party; forced exceptions | 7 |
| R9 | Developer, administrator or maintenance access to production data | Insider misuse, accidental disclosure, regulatory breach | 6, 7 |
| R10 | Tampered builds or releases | Malicious or untested code in production | 7 |
| R11 | Slow or uncoordinated response to a cryptographic incident | Longer exposure, larger loss, late notification | 8 |
| R12 | Protocol-mandated quantum-vulnerable keys (for example blockchain custody keys) | Loss of digital assets; impaired collateral values | 5, 9 |
| R13 | Non-compliance with applicable regulation and certification expectations | Audit findings, enforcement, loss of client trust | 3, 10 |
| R14 | Cryptanalytic surprise: an algorithm in use is weakened suddenly, by a classical or quantum advance, possibly announced without technical detail | Forced emergency migration across many systems at once | 5, 7, 8 |

## 3. Roles, governance and exceptions

One named Cryptography Owner is accountable for this specification and for REG-CRY-001; every cryptographic asset has a named owner in the register.

| Role | Accountable for |
| --- | --- |
| CISO | Approves this specification, every move of a profile to Red, and exceptions above medium risk |
| Cryptography Owner | Maintains the asset register and REG-CRY-001; approves Green and Amber changes (maker-checker); chairs the quarterly crypto review; owns the migration plan |
| Asset owners | Keep register entries accurate; rotate and remediate within service levels |
| PKI and key-store operators | Operate CAs, key stores and HSMs; run key ceremonies |
| Engineering leads | Keep SBOM and CBOM current; keep code on the crypto port and on profile IDs |
| Supplier managers | Obtain and track suppliers' cryptographic and post-quantum attestations |
| Incident lead | Runs the cryptographic incident playbook (section 8) |

**REG-CRY-001 releases.** The register is a controlled list with its own semantic version, and each release is a production change because it alters running behaviour through the crypto port.

- A **patch** corrects data without changing any disposition; a **minor** adds a profile or improves a disposition; a **major** worsens any disposition or shortens a sunset.
- **Emergency path. Releases on this** path may contain only these operations: revoke a key, disable a profile, remove a profile from an accept list, suspend an exception. They need one authorised signer and take effect at once; the emergency signer can never publish a replacement register. All other releases follow maker-checker approval. **Loosening** releases (a profile added to an accept list, a better disposition, an exception granted or extended) need two signers including the CISO and activate after 24 hours, except under a declared incident.
- Every release is signed, recorded in an append-only transparency log, applied to a canary environment first, and reversible. Ports refuse a release older than one already applied.
- Each release records its reason and sources, separating national-security guidance, published cryptanalytic evidence and the firm's own risk decision.

**Exceptions.** There are four kinds, and every one is enforced by the crypto port at runtime as well as by the release gate.

| Kind | Covers | Approver | Maximum term |
| --- | --- | --- | --- |
| Migration | Continued use of a Red profile by existing deployments until its cessation date, then acceptance only; or use of an Amber profile by named assets while they migrate | Cryptography Owner; CISO above medium risk | 12 months, renewable once |
| Class-wide | Every use of an Amber profile that is the best deployable option in its class | Cryptography Owner and CISO | 12 months, renewed annually until the profile's sunset or until a Green profile is deployable |
| Standing | External residual cryptography fixed by an external protocol | CISO | Reviewed quarterly against exit triggers |
| Emergency | Isolated recovery operations during an incident, for example verifying historical records | Incident lead and CISO | The incident's duration, at most 7 days |

Each exception records assets, reason, compensating controls, monitoring, risk owner, migration target and expiry. No exception ever permits acceptance of a key or credential known or suspected to be compromised. When an exception expires, the port stops the use it covered at the next configuration refresh, and the release gate fails.

**Transitional provision for Red profiles.** The prohibition on new issuance under a Red profile takes effect on the cessation date recorded in the approved transition plan (REG-CRY-001 section 10). Until that date, existing deployments may continue under an approved migration exception; new deployments shall not adopt the Red profile. This provision does not apply to suspected or confirmed key compromise, or to mechanisms subject to an immediate cessation requirement.

**Known vulnerabilities.** Weaknesses found in the estate are listed in REG-CRY-001, each linked to its exception and register entries.

**Cadence.** Quarterly crypto review (register completeness, exceptions, known vulnerabilities, migration progress); register review at least quarterly; board or risk-committee report twice a year on post-quantum migration.

## 4. Cryptographic asset register

The register is the single source of truth for cryptography in use; assets are admitted before production use, and anything discovered in use without admission is flagged at once and evicted by runtime admission within the section 8 service level.

**Asset classes.** Each is an asset in its own right:

| Class | Examples |
| --- | --- |
| Keys | Data keys, transport keys, signing keys, token keys, context-MAC keys, custody and wallet keys, API secrets |
| Certificates and trust anchors | Root, issuing and leaf certificates; workload credentials; pinned certificates; trust bundles |
| PKI and key services | Certificate authorities, workload-identity servers, key-management services, HSMs, MPC signing services |
| Cryptographic libraries | Each library and language runtime crypto module, with exact version |
| Protocol configurations | Each deployed transport, tunnel, shell, token or storage configuration, referenced by profile ID |
| Internal APIs | Each endpoint with its profile, identity mechanism and keys |
| External APIs and suppliers | Each counterparty endpoint with the supplier's own cryptography and attestations |
| Protected data stores | Databases, object stores, message streams, backups and archives, with retention and confidentiality lifetime |

**Mandatory attributes per entry.**

- **Identity:** unique ID, class, name, environment, owner, business service, critical or important function (yes/no).
- **Cryptography:** profile ID and its RAG status; algorithm and parameters as resolved; library and exact version; validated-module certificate where one exists.
- **Lifecycle:** created, expires, rotation period, last rotation, storage location, rotation runbook link.
- **Risk:** quantum-vulnerable flag; public-key exposure (published, on request, never); confidentiality lifetime; exposure (internet, partner, internal).
- **Migration:** target profile, target date, status, exception ID, known-vulnerability ID.
- **Dependencies:** links library → profile → key → certificate → API → supplier → business service, so one query answers "what is affected?"

**Population.** The register is held as a machine-readable CBOM in an open schema named in SEC-PAT-001. It is populated by automated discovery (certificate and transport scanning, build-time inventory, key-store and HSM inventories, crypto-port usage telemetry) and reconciled monthly with manual entries.

**Short-lived assets.** Workload credentials, session keys and similar assets that live minutes or hours are admitted through their issuer and template (the workload-identity server, a key-store role, a certificate profile), not per instance. Instances are reconciled continuously from crypto-port and issuer telemetry, recording identifiers, issuer, profile and lifetime only. No secret material is ever recorded in the register.

**Update triggers.** New deployment; key or certificate issue or rotation; library change; new supplier or API; decommissioning; any REG-CRY-001 release that changes the status of a profile the asset uses; any incident.

**Regulatory views.** The register can produce, on demand, the list of certificates and certificate-storing devices supporting critical or important functions, with expiry dates, for any regime that requires a certificate register.

## 5. Algorithm and protocol admission

Cryptography enters use only as an atomic, named profile in REG-CRY-001 with a disposition and a recorded risk basis assigned against the rules below; this section sets the rules and the register applies them.

### 5.1 Dispositions

| Disposition | Meaning | New issuance | Acceptance of existing outputs |
| --- | --- | --- | --- |
| Green | Meets the admission criteria for the purpose | Permitted | Permitted |
| Amber | Meets the floor but carries a known limitation, with a sunset date | Only where no Green profile is deployable for the purpose; in production only under a live exception | Permitted until the sunset |
| Red | Fails the floor, or a credible authority advises against it, or its key architecture is unsafe | Forbidden for new deployments; existing deployments stop on the cessation date in the transition plan (section 3). Negative-test fixtures in non-deployable code excepted | Only under a time-boxed migration exception, enforced at runtime; never for compromised material |
| External residual | Fixed by an external protocol the firm cannot change, for example a blockchain's signature scheme | Only as the protocol requires, under a standing exception | As the protocol requires |

**Risk basis.** Every Amber, Red or External residual entry records why: cryptanalytic weakness, quantum vulnerability, authority advisory, key architecture or construction, implementation, or protocol-mandated. The basis decides the response: a shared-key architecture is fixed by redesign, a quantum-vulnerable primitive by migration, a protocol-mandated one by exposure control.

### 5.2 Security objectives

**Floor.** Every Green or Amber profile gives at least 112-bit classical security today with no published practical attack, uses authenticated encryption for confidentiality, and has a maintained implementation without an unfixed high or critical vulnerability.

**Purpose objectives.** REG-CRY-001 states, for each profile class, the objectives a profile must meet: classical and quantum security level, whether collision or only preimage resistance is needed, key and output sizes, and the lifetime it is rated for. It distinguishes the **minimum** a Green profile needs, the **preferred** parameter set, and any **protocol-imposed** choice. Preferred sets are adopted after benchmarking (5.5), not by default.

**Quantum resistance.** Public-key mechanisms protecting data or identities beyond their class's rated date are quantum-resistant or hybrid.

### 5.3 Admission routes to Green

1. **Standard route.** The construction is specified by a recognised standards body and has sustained public cryptanalysis.
2. **Construction route.** The construction is built only from Green primitives, has a stable published specification, and has an independent review on record (for example, token formats such as PASETO). The review is attached to the register entry.

Either route also requires: no adverse authority advisory; an implementation on the approved library list, preferably a validated module; use through the crypto port or a platform protocol adapter with profile and key identifiers carried alongside outputs.

### 5.4 Hybrid and composite profiles

1. A hybrid is assessed as one construction. Confidentiality rests on its quantum-resistant component; the classical component must meet the floor but may be one the register rates Red on its own. A hybrid containing X25519 can therefore be Green while X25519 alone is Red.
2. For composite profiles the register records the assurance of each material security property (for example key establishment and peer authentication); admission decisions take account of all properties required for the declared purpose.
3. During the transition, key establishment and signatures protecting data or identities beyond 2030 are hybrid. A purely quantum-resistant profile replaces the hybrid once REG-CRY-001 rates it Green for that purpose.
4. **Effective dates by data class.** Endpoints carrying Sensitive or Highly sensitive data use hybrid or quantum-resistant key establishment from the approval of this version for new endpoints, and by end-2028 for existing ones. A classical fallback is offered only on a dedicated listener for named peers under a migration exception; there is no implicit exception.

### 5.5 Profile definition and benchmarking

A profile defines an approved construction or a bounded set of approved constructions for a purpose. Where alternatives are permitted (TLS negotiation, externally imposed or provider-specific options), the effective construction is identifiable through configuration or telemetry. Before a preferred parameter set becomes the default for a class, it is benchmarked on representative deployments for latency, size, HSM support, proxy and header limits, storage and queue cost, and peer interoperability; results are attached to the register entry.

### 5.6 Profile classes

| Class | Purpose |
| --- | --- |
| TLS-EXT | Transport to external clients and counterparties |
| TLS-INT | Service-to-service and service-to-store transport |
| PRIV-CIRCUIT | Counterparty links that cannot carry an approved transport profile |
| SSH-ADM | Administrative shell and file transfer |
| VPN | Network and site tunnels |
| WID | Workload identity credentials |
| TOK-SIG | Signed tokens verified by other parties |
| TOK-SYM | Tokens issued and verified by the same party, or opaque references |
| CTX | Origin authentication of propagated security context |
| ENV | Envelope encryption of data at rest and in messages |
| MSG-SIG | Signing of events and messages |
| REQ-SIG | Request signing and machine credentials towards external providers |
| ART-SIG | Artefact, image and code signing |
| POL-SIG | Policy and configuration signing, including register releases |
| EVID | Trusted timestamps and evidence renewal for long-lived records |
| PKI-CA | Root and issuing certificate authority keys |
| KDF, PWD, HASH, MAC | Primitives |
| CUSTODY | Protocol-mandated digital-asset signing (External residual) |

REG-CRY-001 maintains at least one Green or Amber profile for every class except CUSTODY, or records explicitly that no target is available yet.

## 6. Key and certificate lifecycle

Every key and certificate has an owner, a profile, a protection level, a maximum lifetime and a tested replacement procedure; planned replacement and compromise follow different paths.

1. **Generation.** Inside a key store or HSM using an approved random source, at the protection level the profile requires. CA, custody, token-signing and artefact-signing keys require at least **hardware-backed** protection; root and issuing CA keys and custody master keys require **validated hardware**, generated under dual control with split knowledge in a recorded ceremony.
2. **Admission.** Registered with its profile ID before first use (short-lived assets through their issuer and template, section 4).
3. **Storage.** Never in source code, images or plain configuration. Data keys are wrapped by key-store keys.
4. **Distribution.** Private and symmetric keys are not exported beyond their approved protection boundary. Approved protocol implementations and workloads may hold key material in memory where their profile and key-protection level permit (for example TLS traffic keys, workload credentials, unwrapped data keys).
5. **Use.** One purpose per key. Permissions are operation-specific: a service that verifies MACs is granted verify only, never generate. Group keys may be shared for confidentiality; origin is never proved by a shared symmetric key.
6. **Usage budgets.** Each ENV and MAC profile states a per-key message and byte budget and its nonce construction; usage is reserved before each encryption so that no key is used beyond its budget. Random nonces avoid dependence on restored or coordinated counter state; residual collision risk is managed by the usage limits and approved random generation. Budget values are completed when implementations and workloads are known.
7. **Stateful signatures.** Hash-based stateful schemes are admitted only where an HSM manages the state with anti-rollback; otherwise they are not admitted.
8. **Planned rotation.** At or before the maximum lifetime, or when a profile moves to Red. The new key is accepted everywhere before it is issued with; the old key is retired after the longest output lifetime. Rollback is to the previous key while it is still accepted.
9. **Compromise.** On suspected or confirmed compromise: issuance and acceptance stop within the SPEC-SEC-001 section 6.1 clocks; dependent credentials are rotated; no rollback to the compromised key. Records signed before the compromise are verified through trusted timestamps and evidence renewal (section 9), never by continuing to trust the key.
10. **Revocation and destruction.** Certificates are revoked within 24 hours of confirmed compromise or misissuance. Decryption keys are archived only as long as the data they protect; destruction is recorded.

**Maximum lifetimes and renewal.** Renewal points for each credential class are set in the SPEC-SEC-001 section 6.1 table; this table sets maximum lifetimes.

| Asset | Maximum lifetime |
| --- | --- |
| Root CA key | 15 years, reviewed at every profile change |
| Issuing CA key | 5 years |
| Public TLS leaf certificate | As public CA rules require |
| Workload credential | 24 hours |
| Token-signing and context keys | 90 days, plus verify-only retirement of at least the longest token lifetime |
| Data-encryption keys | 12 months, or the profile's usage budget if sooner |
| API secrets and machine-client credentials | 90 days, or replaced by workload identity |
| Custody and wallet keys | Per the digital-asset key policy |

**Privileged access.** No standing human access to CA, key-store or HSM administration. Access is just-in-time, approved under maker-checker, recorded, and uses separate officer and auditor roles with an M-of-N quorum for HSMs. Rights are reviewed quarterly.

### 6.1 Key-access separation

Encryption at rest stops lost media, not insiders; insider protection comes from field-level encryption and key-access policy.

1. Decrypt rights are granted only to the named workload identities that need the data; human principals are denied except through break-glass.
2. Key custodians and data administrators are different people.
3. Maintenance jobs (backup, restore, replication, migration, re-indexing) operate on ciphertext and hold no decrypt rights.
4. Non-production environments use synthetic or masked data.
5. Logs, traces, dumps and exports are scrubbed of secrets and sensitive fields at source.
6. Every decrypt of confidential data is logged; unusual volume or callers raise an alert.

## 7. Libraries, protocols, APIs and release integrity

Applications never implement or select cryptography; they call the crypto port with a purpose, and protocol stacks are configured by platform adapters from REG-CRY-001.

### 7.1 The crypto port and protocol adapters

1. **Purpose in, profile out.** Application code names an operation and a purpose; configuration maps the purpose to an immutable profile ID; the profile ID travels with every output. The purpose is the application contract.
2. **Purpose authorisation.** A service may use only the purposes declared for it; the port refuses others.
3. **Self-describing outputs, allow-listed inputs.** Outputs carry profile and key identifiers. Verifiers accept only profiles and keys allow-listed for that purpose and issuer; an identifier inside a message selects among allowed options and never adds one.
4. **Exact bytes and canonical form.** Signatures and MACs cover the exact bytes that are then parsed; structured inputs are canonicalised by the port; inputs have size limits.
5. **Errors.** Verification and decryption failures return one generic error to callers and a detailed event to telemetry; no partial output is ever returned.
6. **Status-aware at runtime.** Dispositions, key states and exception expiry are configuration, re-checked on every refresh; an emergency restriction takes effect within the SPEC-SEC-001 section 6.1 clock without a code release.
7. **Observable.** Every operation emits purpose, profile, key ID and outcome. If telemetry is unavailable the port buffers within bounds; it does not stop protecting data, and a full buffer is handled as SPEC-SEC-001 section 6.2 requires.
8. **Protocol adapters.** TLS, SSH, VPN and database drivers use their native, validated libraries; the platform renders their configuration from the register. The port does not replace protocol stacks.

**Agility classes.** Changing the profile behind a purpose is one of three kinds of change, each with its own lead time and escalation:

| Class | Example | Lead time | Escalation if late |
| --- | --- | --- | --- |
| Configuration-only | Switch a purpose to another profile the libraries already support | Hours to days | Cryptography Owner |
| Library change | A new primitive needing a library, module or HSM firmware upgrade | Weeks | Head of Platform Engineering |
| Protocol or wire change | New token format, header-size limits, constrained or external peers | Months | Joint review; exception if a deadline is at risk |

### 7.2 Libraries

REG-CRY-001 lists supported library, runtime and provider combinations per language, with module requirements. Compliance is judged on vulnerability evidence, not version numbers alone: distribution backports count when the distribution's own advisory shows the fix. Build-time inventory is complemented by runtime inventory of every running workload, including transitive and bundled libraries. A library without evidence of fixes for known high or critical vulnerabilities fails the release gate and is flagged at runtime. Base images and runtimes are rebuilt at least monthly.

### 7.3 Protocols and APIs

Each deployed protocol configuration references a profile ID of the right class (section 5). Gateways and proxies enforce the profile and refuse weaker negotiation. Each internal API's register entry names its transport profile, identity mechanism and keys. Counterparties that cannot meet an approved external profile are connected only under an exception with compensating controls such as a private link or an additional encryption layer.

Outbound calls to external providers authenticate on a REQ-SIG profile where the provider supports request signing (canonical request, credential scope, timestamp, nonce, replay window); provider-specific choices are recorded by each project. Links that cannot carry an approved transport use a PRIV-CIRCUIT profile with its compensating controls.

**Supplier terms** for critical functions require disclosure of the cryptography used, notice of cryptographic vulnerabilities within 72 hours, a dated post-quantum roadmap, and support for the firm's external profiles. Attestations are reviewed annually.

### 7.4 Release integrity and developer access

1. Production changes are deployed only by the pipeline.
2. Protected branches use maker-checker review.
3. Artefacts are signed on an approved ART-SIG profile with keys usable only by the pipeline's workload identity; deployment and runtime admission reject anything unsigned or unverified.
4. Build provenance is recorded for every release.
5. The release gate fails on unregistered cryptographic libraries, Red profiles, Amber profiles without a live exception, expired exceptions and a mismatch with the project's declaration (SPEC-SEC-003).
6. Developer access to production follows SPEC-SEC-001 section 10: a pre-approved, recorded, read-only diagnostic role; any write access only through break-glass.

## 8. Vulnerability, reclassification and incident response

The firm maintains the capability to turn any cryptographic advisory into a list of affected assets, dependants, owners, projects and services within 4 hours (tested in drills); the response itself runs to the severity service levels below.

**Sources monitored.** National cryptographic and cyber-security authorities in the firm's jurisdictions and those of its counterparties; standards bodies; library and vendor advisories; CVE and OSV feeds matched against SBOM and CBOM; certificate-transparency logs for firm domains; supplier notices; published cryptanalysis and quantum resource estimates. The current list is kept in REG-CRY-001.

**Service levels.**

| Severity | Example | Impact list | Remediated or mitigated |
| --- | --- | --- | --- |
| Critical | Private key or CA compromise; exploitable flaw in an internet-facing library | 1 hour | 24 hours (emergency rotation or profile revocation) |
| High | Practical attack on a profile in use; high-severity library vulnerability | 4 hours | 7 days |
| Medium | Weakened margin; an authority advising against a profile without published detail | 2 business days | Interim profile within 90 days; full migration added to the plan |
| Low | Hygiene finding; exception nearing expiry | 5 business days | Next release cycle |

**Reclassification.** When a credible source advises against a profile, the Cryptography Owner issues a REG-CRY-001 release within 2 business days that confirms or worsens its disposition, recording separately what national-security guidance says, what cryptanalytic evidence has been published, and the firm's decision. An advisory without technical detail is treated as at least Medium and moves the profile to no better than Amber with a sunset; it moves to Red when a practical attack is published or the advisory says to stop use. An undisclosed warning is never recorded as proof of a break.

**Two response paths.**

| Path | Trigger | What happens | Rollback |
| --- | --- | --- | --- |
| Migration | Profile worsened, no key compromise | Issuance on the profile stops; acceptance continues only under a migration exception while purposes move to their next profile | To the previous profile while it is still accepted |
| Containment | Key or credential compromise, suspected or confirmed | Issuance and acceptance stop within the SPEC-SEC-001 section 6.1 clocks; dependants rotated; sessions terminated; historical records verified only through timestamps and evidence renewal | Never to the compromised material |

**Drills.** At least twice a year, rehearse containment for one CA path, one token-signing key, one context key and one data key, and migration for one profile, timing each against these service levels. Projects that hold custody or signing keys add a drill for each key type they hold (SPEC-SEC-003).

**Cryptographic incident playbook.**

1. Declare the incident, assign an incident lead, choose the path (migration or containment).
2. Run the impact query: all transitive dependants, dormant and retained assets, backups, suppliers and projects; record what could not be seen.
3. Contain: revoke, disable, refuse weak negotiation, isolate.
4. Rotate keys, reissue certificates or switch profiles, dependants included.
5. Assess data exposure, including data that may have been recorded for later decryption.
6. Notify regulators, data-protection authorities and counterparties as the incident management policy requires.
7. Recover, verify, review; update the register, REG-CRY-001, SEC-PAT-001 and affected project declarations.

## 9. Crypto-agility and post-quantum migration

The firm retires classical-only public-key cryptography by end-2033, moving key establishment first, and moves authentication off the weakest classical parameters during 2027 rather than waiting for the signature phase.

**Why this order.** Recorded traffic can be decrypted later, so key establishment carries the earliest risk for long-lived data. Signatures cannot be broken retrospectively, but they must be replaced before the day they can be broken, because public verification keys are already in an attacker's hands. Authorities issued warnings in December 2026 about some classical parameters without publishing detail; the firm treats that as risk R14 and hardens authentication early.

```mermaid
flowchart LR
  P1["1 Discover and harden<br/>2027"] -->|"Register 100% for critical functions;<br/>no Red profile in production without an exception"| P2
  P2["2 Key establishment<br/>2027 to 2028"] -->|"No classical-only key establishment<br/>by end-2028"| P3
  P3["3 Signatures and PKI<br/>2029 to 2030"] -->|"Quantum-resistant signatures on<br/>all critical paths by end-2030"| P4
  P4["4 Retire classical<br/>2031 to 2033"] --> G4(["Classical-only public-key<br/>cryptography off everywhere by end-2033"])
  style P2 stroke-width:3px
```

Phase 2 is highlighted because key establishment carries the earliest risk; each gate is detailed below.

**Gates.** Each phase ends at a measurable gate reported to the risk committee.

| Phase | Window | Outcome | Gate |
| --- | --- | --- | --- |
| 1 Discover and harden | 2027 | Register complete for critical functions; crypto port in all services; hybrid transport at the edge; authentication moved off Red parameters; supplier roadmaps collected | Register 100% for critical functions; no Red profile in production without an exception |
| 2 Key establishment | 2027 to 2028 | Hybrid or quantum-resistant key establishment on every external and internal link, tunnel and shell | No classical-only key establishment by end-2028 |
| 3 Signatures and PKI | 2029 to 2030 | Quantum-resistant or hybrid CAs, token profiles, artefact signing and workload credentials | Quantum-resistant signatures on all critical paths by end-2030 |
| 4 Retire classical | 2031 to 2033 | Suppliers and devices migrated; archives re-keyed; classical-only negotiation disabled | Classical-only public-key cryptography off everywhere by end-2033 |

**Principles.** Agility first: no migration hard-codes the new algorithm. Hybrid during transition. Priority by confidentiality lifetime, then by exposure (internet-facing first), criticality and supplier dependency. Critical suppliers show dated roadmaps by the end of phase 1.

**External timelines tracked.** The roadmap is checked against published national timelines at each joint review. As of this draft these include UK guidance (discovery and plan by 2028, priority systems by 2031, all systems by 2035) and US standards guidance (quantum-vulnerable public-key algorithms deprecated after 2030 and disallowed after 2035). Trigger to accelerate: any new resource estimate, hardware milestone, authority advisory or practical attack that brings the threat window forward.

**Protocol-mandated cryptography.** Custody keys on protocol-mandated curves are External residual: the firm cannot migrate them alone, so the target is exposure control and a defined exit, not retirement by 2033. Each project that holds them records the keys, their public-key exposure, and per-asset exit triggers (for example, a chain's adoption of a post-quantum output type), reassessed quarterly.

- Custody transfers follow maker-checker; signing uses an M-of-N quorum under the digital-asset key policy.
- Minimise public-key exposure: no address reuse; prefer outputs that hide the public key until spend; avoid exposed-key outputs for long-term holdings.
- Track each chain's post-quantum proposals and set a migration trigger per asset.
- Collateral and risk models flag exposed-key holdings as a distinct risk class.

**Long-term evidence.** A forgery possible tomorrow can impersonate a signature made today. Records whose integrity lifetime outlasts their signature algorithm's rated date are protected by trusted timestamps on an EVID profile at signing, periodic evidence renewal (re-timestamping under a newer profile before the old one weakens), independent anchoring of evidence hashes, and archival verification procedures. The platform provides the mechanism; each project names the records that need it (SPEC-SEC-003).

**Benchmarks before mandates.** Before any phase gate makes a parameter set the default for a class, it is benchmarked as section 5.5 requires. A gate that cannot be met for performance reasons is escalated to the joint review with the measured results, rather than silently relaxed.

## 10. Assurance, metrics and control mapping

Compliance is evidenced by register data, crypto-port telemetry, pipeline gates and drills, reported quarterly.

| Metric | Target |
| --- | --- |
| Discovered cryptographic assets reconciled to the register | 100% for critical functions; 95% overall |
| Assets with a named owner | 100% |
| Crypto-port coverage (operations through the port, by telemetry and static scan) | 100% of services by end of phase 1 |
| Production use of Red profiles without a live exception | 0 |
| Amber profiles in production without a live exception | 0 |
| Advisories resolved to an impact list within service level | 100% |
| Time from authority advisory to REG-CRY-001 release | 2 business days or less |
| Certificates expiring without renewal in flight | 0 |
| Quantum-vulnerable key establishment on external connections | Falling each quarter; 0 by end-2028 |
| Exceptions past expiry | 0 |
| Rotation and profile-switch drills on schedule | 100% |

**Assurance activities.** Annual internal audit of this specification; annual penetration test covering transport and token configuration; quarterly automated scans of external endpoints; annual supplier attestation review; key-ceremony records audited by a party independent of the operators.

**Control mapping.** The mapping below shows where this specification produces evidence; it does not adopt any framework as a design requirement.

| Section | ISO/IEC 27002:2022 | SOC 2 | EU DORA RTS 2024/1774 (where in scope) |
| --- | --- | --- | --- |
| 2 Risks | 27001 clause 6.1 | CC3.1 to CC3.4 | Art. 3 |
| 3 Governance, exceptions | 5.1 to 5.4 | CC1.3, CC5.1 to CC5.3 | Art. 6(3) to 6(5) |
| 4 Asset register | 5.9, 5.12 | CC6.1 | Art. 7(4) certificate register |
| 5 Admission | 8.24 | CC6.1, CC6.7 | Art. 6(2), 6(4) |
| 6 Lifecycle, key access | 8.2, 8.11, 8.18, 8.24 | CC6.1 to CC6.3, C1.1 | Art. 7, including 7(5) renewal |
| 7 Libraries, protocols, release | 5.19 to 5.23, 8.9, 8.25, 8.28, 8.32 | CC8.1, CC9.2 | Art. 6; third-party provisions |
| 8 Vulnerability, incidents | 5.7, 5.24 to 5.28, 8.8, 8.16 | CC7.1 to CC7.5 | Art. 10; incident reporting |
| 9 Migration | 8.24, 5.7 | CC3.4 | Art. 6(4) |

Article references are to be verified against the regulation text before approval (section 11).

## 11. Open items and version history

### Open items

- [ ] Name the CISO approver and the Cryptography Owner, and a deputy for each.
- [ ] Approve REG-CRY-001 v1.0.0 and publish it through the signed release pipeline.
- [ ] Approve exceptions for the known vulnerabilities in REG-CRY-001.
- [ ] Choose the post-quantum signed-token profile (REG-CRY-001 decision D2).
- [ ] Confirm workload-identity, HSM, key-store and mesh vendors' post-quantum support and dates.
- [ ] Run the section 5.5 benchmarks for hybrid transport and post-quantum signatures on representative services.
- [ ] Build the register schema, including disposition, risk basis, protection level and admission by issuer and template.
- [ ] Verify the regulatory article references in section 10 and record which EU entities, if any, bring DORA into scope.
- [ ] Define the digital-asset key policy referenced in sections 6 and 9.
- [ ] Select the EVID timestamping service and evidence-renewal interval.
- [ ] Decide which remaining gaps join this specification or other policies: endpoint and mobile cryptography, CI/CD secrets, custody key backup and inheritance, engineer training, testing of cryptographic implementations.

### Version history

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 11 Dec 2026 | First baseline release. Consolidates the pre-release drafts used to validate the document set against the PSAS-TRAD-001 pilot. |
