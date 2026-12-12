# Security Architecture Specifications

Quantfidential's platform security specification set for regulated trading, risk and crypto-lending systems.

A specification states an achievable security property. A pattern shows a technically correct way of achieving that property, under stated assumptions. An assurance test establishes that those assumptions hold in the deployed environment.

## Documents

| ID | Document | Version | Role |
| --- | --- | --- | --- |
| [SPEC-SEC-001](specs/SPEC-SEC-001-security-architecture.md) | Security Architecture Specification | 1.0.0 | Platform security outcomes and document hierarchy |
| [SPEC-SEC-002](specs/SPEC-SEC-002-cryptographic-management.md) | Cryptographic Management Specification | 1.0.0 | Governance of cryptography, incident handling, post-quantum migration |
| [SPEC-SEC-003](specs/SPEC-SEC-003-project-security-requirements.md) | Project Security Architecture Requirements | 1.0.0 | What each project's PSAS and declaration must establish; assurance levels and gates |
| [SEC-PAT-001](specs/SEC-PAT-001-security-patterns.md) | Security Architecture Patterns | 1.0.0 | Implementation patterns P1–P21 with assumptions and limitations |
| [REG-CRY-001](specs/REG-CRY-001-crypto-register.md) | Cryptographic Algorithm and Protocol Register | 1.0.0 | The only place approved algorithms, profiles and libraries are named |

## Precedence

SPEC-SEC-001 sets platform outcomes. SPEC-SEC-002 governs cryptography and the register. SPEC-SEC-003 sets per-project obligations. SEC-PAT-001 shows how to meet them. REG-CRY-001 names the cryptographic choices, which arrive in services as signed configuration rather than code.

## Authoring skill

[`skills/psas-authoring/SKILL.md`](skills/psas-authoring/SKILL.md) is the agent skill used to draft a Project Security Architecture Specification (PSAS) and its `security/declaration.yaml` against SPEC-SEC-003.

## Versioning

Every document uses semantic versioning and states the minimum versions of the others it depends on.
