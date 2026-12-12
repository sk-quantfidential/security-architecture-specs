# Cryptographic Algorithm and Protocol Register

**REG-CRY-001 · v1.0.0** · Dec 11, 2026 · @Kingo

## 1. Document control and use

This register is the only place the firm names approved cryptographic constructions, parameters, protocols, token formats and libraries; each release is a signed production change under SPEC-SEC-002 section 3.

| Field | Value |
| --- | --- |
| Register ID | REG-CRY-001 |
| Version | 1.0.0 |
| Governed by | SPEC-SEC-002 v1.0.0 sections 3 and 5 |
| Owner | Cryptography Owner (to be named) |
| Release signing | Emergency path, one signer, limited to: revoke a key, disable a profile, remove a profile from an accept list, suspend an exception. All other releases: maker-checker; adding acceptance, improving a disposition or granting an exception also needs the CISO and a 24-hour delay |
| Review | At least quarterly, and within 2 business days of any authority advisory |
| Consumers | Crypto port configuration, protocol adapters, release gate, deployment and runtime admission, SEC-PAT-001, project declarations |

**Dispositions** (defined in SPEC-SEC-002 section 5.1): **Green** permitted; **Amber** permitted with a condition and sunset, in production under an exception; **Red** no new issuance, acceptance only under a migration exception and never for compromised material; **External residual** fixed by an external protocol, under a standing exception.

**Risk basis codes** (every non-Green entry carries one): **C** cryptanalytic weakness; **Q** quantum-vulnerable; **A** authority advisory; **K** key architecture or construction; **I** implementation or vulnerability; **P** protocol-mandated.

**Protection levels** for keys: **VH** validated hardware; **HB** hardware-backed; **SN** software non-exportable (SPEC-SEC-002 section 1).

**How engineers use it.** Application code names purposes, never profiles. Platform configuration maps each purpose to a profile ID below; protocol adapters render transport configuration from the same profiles. Sections 4 to 8 explain the primitive-level reasoning.

**Profile IDs.** `<CLASS>-<n>`. Each profile names an approved construction, or a bounded set of approved constructions, and never changes after release; any change creates a new ID. Where a profile allows alternatives (for example negotiated TLS groups), the effective choice is visible in configuration or telemetry.

## 2. Basis for this release

Dispositions in this release rest on three different kinds of input, recorded separately so that guidance is not mistaken for evidence of a break.

| Input | Source | What it establishes | Firm's decision |
| --- | --- | --- | --- |
| National-security guidance | NSA advisory PP-26-4956 and press release, 1 to 2 Dec 2026 ([NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)) | National security systems should flag elliptic curves other than P-384 and P-521, EdDSA and deprecated Diffie-Hellman groups, move to TLS 1.3 and use hybrid key exchange. No broken algorithm is named; the joint US statement says the threat is not immediate and widespread | Flagged curves and EdDSA are Red for new use (risk basis A, Q) |
| Standards transition | NIST IR 8547 final, 27 Oct 2026 ([NIST](https://csrc.nist.gov/pubs/ir/8547/final)) | All quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035; AES and SHA-2/SHA-3 remain approved; hybrids are accommodated | P-384, P-521 and RSA-3072+ are Amber with sunset no later than end-2030 (basis Q) |
| Published cryptanalytic evidence | None known to the firm against P-256, X25519 or Ed25519 at release date | No practical classical break is public | Recorded as no evidence; the Red disposition rests on guidance and quantum risk, not on a demonstrated break |
| Implementation vulnerabilities | OpenSSL advisory, 1 Dec 2026 ([OpenSSL](https://openssl-library.org/news/secadv/20261201.txt)) | Fixes in 4.1.1, 4.0.4 and 3.5.10 | Library minimums raised (section 9; basis I) |
| New standard | RFC 9964, ML-DSA for JOSE and COSE ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9964.html)) | Standard algorithm identifiers for post-quantum signed tokens | TOK-SIG-3 admitted Green by the standard route |

## 3. Named profiles

Each profile names one approved construction or a bounded set with an identifiable effective choice; where a class has no deployable Green profile yet, the Amber profile listed is the one to build to now, and a class with no target at all says so.

| Profile | Class | Construction | Disposition | Basis | Keys | Condition or sunset |
| --- | --- | --- | --- | --- | --- | --- |
| TLS-EXT-2 | TLS-EXT | TLS 1.3; groups SecP384r1MLKEM1024 then X25519MLKEM768; AES-256-GCM preferred; no early data; resumption tickets no longer than the credential | Green (key establishment); Amber (server authentication, via PKI-CA-1) | Q (authentication) | HB | Default for new external endpoints |
| TLS-EXT-1 | TLS-EXT | TLS 1.3; P-384 or P-521 only | Amber | Q | HB | Dedicated listener, named peers; not for Sensitive data after end-2028 |
| TLS-EXT-0 | TLS-EXT | TLS 1.2; ECDHE P-384; AES-256-GCM only | Amber | Q | HB | Dedicated listener per named counterparty; sunset end-2027 |
| TLS-INT-2 | TLS-INT | TLS 1.3 mutual; groups as TLS-EXT-2; credentials per WID profile; no early data | Green (key establishment); Amber (peer authentication, via WID-2) | Q (authentication) | HB | Default for all services and stores |
| TLS-INT-1 | TLS-INT | TLS 1.3 mutual; P-384 key exchange | Amber | Q | HB | Where a mesh or driver lacks hybrid; sunset end-2028 |
| PRIV-CIRCUIT-1 | PRIV-CIRCUIT | Private circuit to a named counterparty; link encryption on VPN-2 where the circuit allows; session-level authentication; traffic and session monitoring. Gives network isolation; confidentiality, peer authentication and integrity only where these controls are present, with missing properties recorded per integration | Amber | Q, P | HB | Per counterparty; reviewed annually |
| SSH-ADM-2 | SSH-ADM | Key exchange mlkem768x25519-sha256; user and host keys ECDSA P-384 in hardware tokens; AES-256-GCM | Green (key establishment); Amber (authentication) | Q (authentication) | VH (user keys) | Authentication moves to post-quantum in phase 3 |
| VPN-2 | VPN | IKEv2 with an additional ML-KEM key exchange; P-384 group; AES-256-GCM; P-384 authentication | Green (key establishment); Amber (authentication) | Q (authentication) | HB |  |
| VPN-1 | VPN | WireGuard with pre-shared key layer | Amber | Q | SN | Sunset end-2028 |
| WID-3 | WID | X.509 workload credential signed with ML-DSA-65 | Green |  | HB | Not deployable until the workload-identity server supports it (W4) |
| WID-2 | WID | X.509 workload credential, ECDSA P-384, 24 hours or less | Amber | Q | HB (CA), SN (leaf) | Class-wide exception EX-WID-1; sunset end-2030 |
| CTX-2 | CTX | HMAC-SHA-384 per issuing service; keys never leave the key store; verifiers hold verify-only permission; header carries profile and key ID; claims bound to peer, audience and request | Green |  | HB |  |
| CTX-3 | CTX | ML-DSA-65 detached signature per issuing service | Green |  | HB | Where libraries support it; removes verify fan-out |
| ENV-2 | ENV | AES-256-GCM; 96-bit random nonce; usage reserved before each encryption, at most 2^32 messages per data key (final parameters D8); data key per tenant and resource set, wrapped by key-store key; header with profile, key ID, nonce, authenticated; associated data binds tenant, resource ID, field and version | Green |  | HB (wrapping key) |  |
| ENV-3 | ENV | AES-256-GCM-SIV, otherwise as ENV-2 | Green |  | HB | Where nonce misuse is a credible risk |
| MSG-SIG-2 | MSG-SIG | ML-DSA-65 detached signature, key ID | Green |  | HB | Where libraries support it |
| MSG-SIG-1 | MSG-SIG | ECDSA P-384, SHA-384, key ID | Amber | Q | HB | Class-wide EX-MSG-1; sunset end-2030 |
| REQ-SIG-2 | REQ-SIG | Mutual TLS on TLS-EXT-2 plus request signature on MSG-SIG-1 or MSG-SIG-2 over canonical request, timestamp and nonce | Green |  | HB | Where the provider supports it |
| REQ-SIG-1 | REQ-SIG | Provider-defined request signing (for example HMAC-SHA-256 over a canonical request) with a scoped credential in the key store | Amber | P | SN | Provider-imposed; recorded per integration by the project |
| APPR-SIG-1 | APPR-SIG | Canonical approval statement (SDK) signed by a per-person key in a user-verifying authenticator: WebAuthn assertion over the statement hash; ECDSA P-384 where the authenticator supports it, P-256 pending D11; user verification required for every signature; key registered to one natural person and never exported | Amber | Q | HB (VH where the authenticator is certified) | Pairs with SEC-PAT-001 P21. Default for approvals of high-consequence operations. Approvals are short-lived, so the quantum risk is forgery within validity, not long-term exposure; approval evidence kept beyond the profile's life uses EVID. No post-quantum target yet (W6) |
| TOK-SYM-2 | TOK-SYM | Opaque reference token, 256 random bits, server-side state | Green |  |  | Preferred for sessions and refresh tokens |
| TOK-SYM-3 | TOK-SYM | PASETO v3.local (AES-256-CTR, HMAC-SHA-384) | Green |  | SN | Construction route (SPEC-SEC-002 5.3); independent review evidence still to be documented (D9); same issuer and verifier |
| TOK-SYM-1 | TOK-SYM | PASETO v4.local (XChaCha20, BLAKE2b-MAC) | Amber | K | SN | Existing tokens only (D1) |
| TOK-SIG-3 | TOK-SIG | JWS ML-DSA-65 (RFC 9964); key ID required; algorithm from allow-list | Green |  | HB | Internal tokens; header-size budget checked; 2027 pilot |
| TOK-SIG-6 | TOK-SIG | Composite JWS ML-DSA-65 with ES384 (IETF draft) | Amber | K | HB | Pilot only until standardised |
| TOK-SIG-2 | TOK-SIG | PASETO v3.public (ECDSA P-384); key ID in footer | Amber | Q | HB | Interim target for KV-01; class-wide EX-TOK-1; sunset end-2030 |
| TOK-SIG-4 | TOK-SIG | JWS ES384; key ID from allow-list | Amber | Q | HB | Edge and third-party interoperability; EX-TOK-1; sunset end-2030 |
| TOK-SIG-5 | TOK-SIG | JWS PS384, RSA-3072 or larger | Amber | Q | HB | Where a peer cannot verify ECDSA; EX-TOK-1; sunset end-2030 |
| TOK-SIG-1 | TOK-SIG | PASETO v4.public (Ed25519) | Red | A, Q |  | KV-01 |
| ART-SIG-2 | ART-SIG | ML-DSA-65 signature, key in HSM | Green |  | VH | Where signing and admission tooling support it |
| ART-SIG-3 | ART-SIG | LMS single-tree, state managed by HSM with anti-rollback | Green |  | VH | Firmware and long-lived code signing |
| ART-SIG-1 | ART-SIG | ECDSA P-384, key in key store, pipeline identity only | Amber | Q | HB | Class-wide EX-ART-1; sunset end-2030 |
| POL-SIG-1 | POL-SIG | ES384 over the exact bundle bytes; key ID; SHA-384 file hashes; audience, version, expiry in the signed manifest | Amber | Q | HB | No post-quantum target available yet (W5); EX-POL-1; also signs register releases |
| EVID-2 | EVID | Trusted timestamps from a timestamp authority signing with ML-DSA or SLH-DSA; evidence hashes anchored independently | Green |  | VH (authority) | Where a provider offers it |
| EVID-1 | EVID | Trusted timestamps signed with RSA-3072+ or P-384, renewed under a newer profile at least every 2 years and on any downgrade | Amber | Q | VH (authority) | Until EVID-2 is available |
| PKI-CA-2 | PKI-CA | ML-DSA-87 root and issuing CAs | Green |  | VH | New hierarchy in parallel with PKI-CA-1 |
| PKI-CA-3 | PKI-CA | SLH-DSA (category 5) root | Green |  | VH | Long-lived roots |
| PKI-CA-1 | PKI-CA | ECDSA P-384 or RSA-3072+ CAs | Amber | Q | VH | No new root after end-2027; class-wide EX-PKI-1; sunset end-2030 |
| CUSTODY-1 | CUSTODY | Protocol-mandated signatures, for example secp256k1 ECDSA or Schnorr | External residual | P, Q | VH or MPC | Standing EX-CUST-1; exposure controls and per-asset exit triggers in each project |

**Prohibited constructions** (Red; no profile is issued for them): PASETO v4.public; JWS EdDSA, ES256 and RS256 or any RSA below 3072 bits; JWS HS\* shared across services; `alg: none` or algorithms taken from the token; X.509 credentials on P-256 (KV-02); one HMAC key shared across services (KV-03); Fernet for new data (KV-04); keyless P-256 signing as the sole release gate (KV-05); RS256 or HMAC bundle signing (KV-06); TLS early data.

**Class-wide exceptions.** Each covers every use of an Amber profile that is the best deployable option in its class, renewed annually until its sunset or until a Green profile becomes deployable.

| Exception | Profiles | Closes when |
| --- | --- | --- |
| EX-WID-1 | WID-2 | WID-3 deployable (W4) |
| EX-TOK-1 | TOK-SIG-2, TOK-SIG-4, TOK-SIG-5 | TOK-SIG-3 adopted (D2) |
| EX-MSG-1 | MSG-SIG-1 | MSG-SIG-2 available in every platform language |
| EX-ART-1 | ART-SIG-1 | Tooling supports ART-SIG-2 |
| EX-POL-1 | POL-SIG-1 | A post-quantum policy signature becomes available (W5) |
| EX-PKI-1 | PKI-CA-1 | PKI-CA-2 hierarchy in service |
| EX-CUST-1 (standing) | CUSTODY-1 | Never closes by date; reviewed quarterly against exit triggers |

All other Amber uses in production need a per-asset exception.

## 4. Key establishment

Hybrid post-quantum key establishment is the default everywhere; classical-only key exchange ends on external links by end-2028 because recorded traffic can be decrypted later.

| Mechanism | Status | Condition or sunset | Reason |
| --- | --- | --- | --- |
| Hybrid SecP384r1MLKEM1024 | Green | Preferred hybrid | Both components at the firm's highest level; aligned with the NSA's accepted curves |
| ML-KEM-1024 alone | Green | Where hybrid is not required | Quantum-resistant, highest parameter set |
| Hybrid X25519MLKEM768 | Green | Accepted for interoperability | Security rests on ML-KEM-768 while the X25519 component is in doubt |
| ML-KEM-768 alone | Green |  | Quantum-resistant; widely deployed |
| ECDH on P-384 or P-521, alone | Amber | Sunset end-2028 for key exchange | Quantum-vulnerable; harvest-now-decrypt-later risk; deprecated after 2030 by NIST IR 8547 |
| Finite-field DH 3072-bit or larger | Amber | Legacy only, exception required | Quantum-vulnerable; slow |
| X25519 alone, X448 alone, ECDH on P-256 | Red |  | Curves flagged by NSA PP-26-4956; no quantum resistance |
| RSA key transport (any size); DH below 3072 bits; static DH | Red |  | No forward secrecy or below minimum strength |

## 5. Signatures

New signing keys use a post-quantum scheme where tooling allows, otherwise P-384 or RSA-3072+ as an interim; Ed25519 and P-256 are Red for new use.

| Scheme | Status | Condition or sunset | Reason |
| --- | --- | --- | --- |
| ML-DSA-87 | Green | CAs, long-lived keys and high-value signing | Quantum-resistant, highest parameter set |
| ML-DSA-65 | Green | Default for tokens, messages and workload credentials, subject to the SPEC-SEC-002 5.5 benchmarks | Quantum-resistant, mid parameter set |
| SLH-DSA, category 5 parameter sets | Green | Roots of trust and long-lived signatures | Hash-based; conservative assumptions; large signatures |
| LMS or XMSS, single-tree | Green | Only where an HSM manages state with anti-rollback | Hash-based; state must never be reused |
| Composite ML-DSA with ECDSA P-384 | Amber | Pilot until standardised | Hybrid assurance; specifications still in draft |
| ML-DSA-44; SLH-DSA category 1 sets; multi-tree HSS or XMSS^MT | Amber | Not for keys verified beyond 2030 | Lower margin, or outside the firm's preferred sets |
| ECDSA P-384 or P-521 | Amber | No new key valid beyond end-2030; sunset end-2030 | Quantum-vulnerable; accepted by NSA as interim; deprecated after 2030 |
| RSA-PSS or PKCS#1 v1.5, 3072 bits or larger | Amber | As ECDSA P-384 | Quantum-vulnerable; large keys |
| Ed25519, Ed448 (EdDSA) | Red |  | Flagged by NSA PP-26-4956 |
| ECDSA P-256 | Red |  | Flagged by NSA PP-26-4956 |
| RSA below 3072 bits; DSA | Red |  | Below minimum strength |
| secp256k1 ECDSA or Schnorr | Red (protocol-mandated) | Only under CUSTODY-1 | Fixed by external protocols; quantum-vulnerable; public-key exposure managed |

## 6. Symmetric, hash, MAC, derivation and password primitives

Symmetric cryptography is not materially weakened by quantum computers at 256-bit key sizes; the Red items here fail on classical, construction or key-architecture grounds, as the basis column says.

| Primitive | Disposition | Basis | Condition or sunset |
| --- | --- | --- | --- |
| AES-256-GCM | Green |  | 96-bit random nonces; at most 2^32 messages per key; rotate before budget; never restore nonce state |
| AES-256-GCM-SIV | Green |  | Where nonce misuse is a credible risk |
| AES-256-SIV | Amber | I | Associated data before plaintext; patched OpenSSL only (CVE-2026-120666) |
| ChaCha20-Poly1305, XChaCha20-Poly1305 | Amber | K | TLS negotiation and TOK-SYM-1 only; outside the AES-only default (D6) |
| AES-128-GCM | Amber | K | TLS cipher choice and existing data; not for new data whose confidentiality lifetime extends beyond 2030 |
| AES-CBC with HMAC, encrypt-then-MAC | Amber | K | Legacy decryption only |
| Fernet (AES-128-CBC with HMAC-SHA-256) | Red for new data | K | Authenticated, but has a 128-bit key, no key or algorithm identifier and no associated data; existing data read only by migration jobs (KV-04) |
| AES-ECB; unauthenticated CBC or CTR; 3DES; RC4; Blowfish | Red | C |  |
| SHA-384, SHA-512, SHA3-384, SHA3-512, SHAKE256 | Green |  |  |
| SHA-256, SHA3-256 | Green for preimage-only uses; Amber for collision-dependent signatures beyond 2030 |  | Per class objective (SPEC-SEC-002 5.2) |
| SHA-1, MD5 | Red | C | Any security use |
| HMAC-SHA-384, HMAC-SHA-512, KMAC256 | Green |  |  |
| HMAC-SHA-256; keyed BLAKE2b | Amber | P | Provider-imposed or TOK-SYM-1 |
| HKDF-SHA-384, HKDF-SHA-512 | Green |  |  |
| HKDF-SHA-256 | Amber | P | Protocol-fixed only |
| Argon2id, parameter profile PWD-1 | Green |  | See below |
| PBKDF2-HMAC-SHA-512, scrypt, bcrypt | Amber | K | Existing stores; rehash to PWD-1 on next successful login |
| Unsalted, fast or reversible password storage | Red | C |  |
| Operating-system or validated-module random generator | Green |  |  |
| Non-cryptographic random generators for any secret | Red | C |  |

**Password profile PWD-1 (Argon2id).** Memory at least 64 MiB, iterations at least 3, parallelism 1 to 4, 16-byte random salt, 32-byte output. Parameters are benchmarked on production hardware each year so that one hash takes 250 to 500 ms; when parameters rise, each stored hash is upgraded at its next successful login. Parameters are stored with each hash.

## 7. Protocols

TLS 1.3 with a hybrid group is the only Green transport; TLS 1.2 survives only as a named-counterparty exception until end-2027 because it cannot negotiate post-quantum key exchange.

| Protocol and options | Status | Condition or sunset |
| --- | --- | --- |
| TLS 1.3 with a hybrid group (section 4) | Green | Profiles TLS-EXT-2, TLS-INT-2 |
| TLS 1.3 with P-384 or P-521 only | Amber | Sunset end-2028 |
| TLS 1.3 offering x25519 or secp256r1 as the only groups | Red | Hybrid groups that contain X25519 remain Green |
| TLS 1.2 with ECDHE P-384 and AES-GCM suites | Amber | Named counterparties only; sunset end-2027 |
| TLS 1.2 with RSA key exchange, CBC suites, static DH or renegotiation | Red |  |
| TLS 1.1, TLS 1.0, any SSL version | Red |  |
| QUIC | As TLS 1.3 | Same group and suite rules |
| SSH key exchange mlkem768x25519-sha256 | Green | Profile SSH-ADM-2 |
| SSH key exchange sntrup761x25519-sha512 | Amber | Not a NIST-standardised component; until servers support ML-KEM |
| SSH key exchange ecdh-sha2-nistp384 | Amber | Sunset end-2028 |
| SSH key exchange curve25519-sha256, ecdh-sha2-nistp256, diffie-hellman group 14 | Red |  |
| SSH keys ecdsa-sha2-nistp384, rsa-sha2-512 at 3072 bits or more | Amber | In hardware tokens; sunset end-2030 |
| SSH keys ssh-ed25519, ecdsa-sha2-nistp256, ssh-rsa (SHA-1) | Red | Rotate existing keys by 30 Jun 2027 |
| IKEv2 with an additional ML-KEM key exchange | Green | Profile VPN-2 |
| IKEv2 with group 20 (P-384) only | Amber | Sunset end-2028 |
| IKEv2 groups 14, 19 or 31 | Red |  |
| WireGuard with pre-shared key | Amber | Profile VPN-1 |
| WireGuard without pre-shared key | Red | X25519-only handshake |
| TLS 1.3 early data (0-RTT) | Red | Disabled on every listener; replayable by design |
| Session resumption outliving the authenticating credential | Red | Ticket lifetime capped at the credential's remaining life; revocation invalidates tickets |
| Legacy or classical-fallback profile on a shared listener | Red | Fallbacks only on dedicated listeners for named peers |
| Private counterparty circuit with link encryption and session authentication | Amber | Profile PRIV-CIRCUIT-1; per counterparty |

## 8. Token and credential formats

A token's first bytes identify its format, so every token in flight can be counted by profile and every break located; verifiers choose keys and algorithms from an allow-list, never from the token.

| Format | Disposition | Profile | Note |
| --- | --- | --- | --- |
| Opaque reference token | Green | TOK-SYM-2 | Preferred for sessions and refresh tokens |
| PASETO v3.local | Green | TOK-SYM-3 | Same issuer and verifier; construction route |
| PASETO v4.local | Amber | TOK-SYM-1 | Existing tokens only (D1) |
| JWS ML-DSA-65 (RFC 9964) | Green | TOK-SIG-3 | Signature about 3.3 KB: check cookie and proxy header limits |
| Composite JWS ML-DSA-65 with ES384 | Amber | TOK-SIG-6 | Pilot only |
| PASETO v3.public | Amber | TOK-SIG-2 | Interim internal signed token; KV-01 target |
| JWS ES384 | Amber | TOK-SIG-4 | Edge and third-party interoperability |
| JWS PS384 (RSA-3072+) | Amber | TOK-SIG-5 | Peers that cannot verify ECDSA |
| PASETO v4.public (Ed25519) | Red | TOK-SIG-1 | KV-01 |
| JWS EdDSA, ES256, RS256, any RSA below 3072 bits | Red |  | Prohibited construction |
| JWS HS\* across services; `alg: none`; algorithm taken from the token | Red |  | Prohibited construction |
| PASETO v5 or v6 proposals | Not admitted |  | Watch list W2 |

**Mandatory claims for signed tokens.** Issuer, subject, audience, issued-at, expiry, token ID and key ID; actor chain for delegated tokens; clock skew tolerance at most 30 seconds. Access tokens on any Amber profile live 15 minutes or less. Tokens are bound to the presenting workload (PASETO implicit assertion or a confirmation claim) wherever the format allows, making them proof-of-possession rather than bearer tokens.

## 9. Libraries and vulnerability watch

The release gate and runtime admission enforce these minimums from 17 December 2026. Compliance is judged on fix evidence, not version strings: a distribution package that backports the fixes passes when the distribution's own advisory shows it.

| Library | Status | Minimum version | Note |
| --- | --- | --- | --- |
| OpenSSL 3.5 LTS | Green | 3.5.10 | ML-KEM, ML-DSA and SLH-DSA in the default provider; hybrid TLS groups |
| OpenSSL 4.0 | Green | 4.0.4 |  |
| OpenSSL 4.1 | Green | 4.1.1 |  |
| OpenSSL 3.0 and earlier | Red |  | Public support ended; no ML-KEM |
| Go standard library | Green | Version that ships ML-KEM and hybrid TLS by default (to confirm per service) | ML-DSA support to be confirmed per release |
| Python, Node.js, Java and Rust crypto libraries | To be confirmed | To be set by engineering leads | Each must reach the platform through the crypto port; record versions in the CBOM |
| liboqs | Amber | Current release | Not a validated module; pilot and test use only |

**Vulnerabilities fixed by the 1 December 2026 OpenSSL releases** ([advisory](https://openssl-library.org/news/secadv/20261201.txt), [OSV](https://osv.dev/vulnerability/CVE-2026-120667)):

| CVE | Issue | Affected | Action |
| --- | --- | --- | --- |
| CVE-2026-120667 | Heap overflow when re-encoding cached ASN.1 items larger than INT\_MAX (crafted certificate, CRL or CSR over 4 GiB) | 4.0 before 4.0.4; 4.1 before 4.1.1 | Upgrade; reject oversized DER input |
| CVE-2026-123780 | Unbounded memory growth in the ECH transcript buffer from repeated ClientHellos | 4.0, 4.1 | Upgrade |
| CVE-2026-120666 | AES-SIV associated data supplied after plaintext is left unauthenticated while the call reports success | 4.x default provider | Upgrade; supply associated data first (section 6) |
| CVE-2026-121481 | Integer overflow in the base64 encoder size calculation | 4.0.0 to 4.0.3, 4.1.0 | Upgrade |
| CVE-2026-35190 | Out-of-bounds read in TLS 1.3 key-share handling when the Suite B flag is set | Includes 3.5 before 3.5.10 | Upgrade; do not set the Suite B flag |

**Supported combinations.** Each language's supported runtime, crypto library and provider (including FIPS provider where required) is pinned as one combination; a service using an unlisted combination needs an exception. Bundled copies count: language wheels, packages and images often carry their own OpenSSL, and both the CBOM and runtime inventory must list each one.

## 10. Known vulnerabilities in the estate

Nine items need remediation: eight use prohibited constructions and run under time-limited migration exceptions, and one is an unpatched library. Target dates are the cessation dates for the SPEC-SEC-002 transitional provision; any suspected compromise overrides them.

| ID | Asset | Issue | Basis | Replacement | Exception and expiry | Target date |
| --- | --- | --- | --- | --- | --- | --- |
| KV-01 | Signed tokens on PASETO v4.public | Ed25519 signature: the risk is token forgery, not disclosure. Tokens are identifiable by their `v4.public.` prefix | A, Q | TOK-SIG-2 now; TOK-SIG-3 after the 2027 pilot | EX-KV01, 30 Jun 2027: lifetime 15 minutes or less, mandatory claims, key ID, workload binding, keys at HB | Dual acceptance 31 Jan 2027; issuers switched 28 Feb 2027 |
| KV-02 | Workload credentials on P-256, including the identity agent's own credential | Flagged curve | A, Q | WID-2 now; WID-3 when available | EX-KV02, 30 Jun 2027 (agent credential: until upstream support) | Service credentials reissued by 31 Jan 2027 |
| KV-03 | Security context signed with one HMAC-SHA-256 key shared by all services | Any compromised service can forge any other's context | K | CTX-2 (verify-only key-store operations) | EX-KV03, 31 Mar 2027 | 28 Feb 2027 |
| KV-04 | Event encryption using Fernet | 128-bit key, no key or algorithm identifier, no associated data | K | ENV-2; re-seal or expire retained data | EX-KV04, 30 Jun 2027 | New writes 28 Feb 2027; retained data 30 Jun 2027 |
| KV-05 | Keyless public-good artefact signing on P-256 as the production gate | Flagged curve as sole gate | A, Q | ART-SIG-1 (keyless may remain as an extra signature) | EX-KV05, 31 Mar 2027 | 31 Mar 2027 |
| KV-06 | Policy bundles signed with RS256 default | Below minimum for new keys; signature not over exact parsed bytes in current loader | C, K | POL-SIG-1 with exact-bytes verification | EX-KV06, 31 Mar 2027 | 31 Jan 2027 |
| KV-07 | Edge user tokens (JWT) | Signing algorithm not confirmed; Red if ES256, RS256 or EdDSA | A, Q | TOK-SIG-4 | Raise once confirmed | Confirm by 18 Dec 2026 |
| KV-08 | Mesh and edge offering X25519-only key exchange, early data or shared-listener fallbacks | No quantum resistance; replayable early data | A, Q, K | TLS-INT-2 and TLS-EXT-2 | EX-KV08, 30 Jun 2027 (early data: no exception; disable now) | Early data off 17 Dec 2026; edge 31 Mar 2027; mesh 30 Jun 2027 |
| KV-09 | OpenSSL builds without the December 2026 fixes | Section 9 CVEs | I | Patched or backported builds | None: High, 7-day service level | 17 Dec 2026 |

## 11. Open decisions and watch list

Eleven decisions are open (D8 to D10 are implementation considerations, not defects); six items are on watch and will change a disposition when their trigger occurs.

### Decisions

| ID | Decision | Recommended | By |
| --- | --- | --- | --- |
| D1 | PASETO v4.local | New issuance on TOK-SYM-2 or TOK-SYM-3; v4.local kept Amber for existing tokens | 31 Jan 2027 |
| D2 | Post-quantum signed-token profile | Pilot TOK-SIG-3 on internal tokens in 2027 after benchmarks | 31 Mar 2027 |
| D3 | Preferred hybrid group | SecP384r1MLKEM1024 first; X25519MLKEM768 accepted | 31 Jan 2027 |
| D4 | Scope of EX-WID-1 | All services, with WID-3 adoption tracked | 31 Jan 2027 |
| D5 | Context mechanism | CTX-2 now; move to CTX-3 where libraries allow, removing verify fan-out | 28 Feb 2027 |
| D6 | ChaCha20-Poly1305 policy | Keep Amber | 31 Mar 2027 |
| D7 | Key custody per cloud for post-quantum keys, and EVID timestamp authority | Decide per provider after vendor confirmation | 31 Mar 2027 |
| D8 | ENV and MAC usage and message-size parameters | Complete once implementations and workloads are known; open implementation consideration, not a defect | Before first production use |
| D9 | Independent construction assurance for PASETO profiles | Document review evidence or downgrade TOK-SYM-3 to Amber | 31 Mar 2027 |
| D10 | Hardware protection capability, latency and throughput | Evaluate per provider before production; adjust protection levels by profile if needed | Before first production use |
| D11 | Curve for APPR-SIG-1 approval keys | Decide whether P-256 is acceptable for this class only (hardware-held, user-verified, short validity) or whether authenticators must support P-384; record the basis either way | Before first production use of P21 |

### Watch list

| ID | Item | Trigger | Expected change |
| --- | --- | --- | --- |
| W1 | Detail behind NSA PP-26-4956 | Published attack or further guidance | P-384 classical profiles could move from Amber to Red |
| W2 | PASETO v5 and v6 | Ratification and maintained libraries | Possible TOK-SIG profile by the construction route |
| W3 | Composite signatures for JWS, X.509 and code signing | Publication as standards | TOK-SIG-6 and composite PKI to Green |
| W4 | ML-DSA workload credentials | Generally available server release | WID-3 deployable; EX-WID-1 closes |
| W5 | Post-quantum policy-bundle signing | Policy engine support | POL-SIG post-quantum profile; EX-POL-1 closes |
| W6 | Post-quantum authenticator signatures | Deployed WebAuthn or FIDO authenticators support a post-quantum signature algorithm | Post-quantum APPR-SIG profile; APPR-SIG-1 given a sunset |

## 12. Sources and release history

### Sources

- [NIST IR 8547, Transition to Post-Quantum Cryptography Standards (October 2026)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)
- [PostQuantum.com: NIST finalises its post-quantum transition plan](https://postquantum.com/security-pqc/nist-ir-8547-final/)
- [Konfirmity: NSA and CISA post-quantum advisory, December 2026](https://www.konfirmity.com/advisories/december-2026-post-quantum-cryptography-advisory)
- [Corgea: NSA post-quantum advisory, what security teams should do](https://corgea.com/blog/nsa-post-quantum-advisory-what-security-teams-should-do)
- [Sentra: NSA's post-quantum warning](https://sentra.io/blog/dspm/nsa-post-quantum-warning-what-it-means-for-your-data)
- [Richard Hicks: NSA immediate PQC transition and AD CS](https://directaccess.richardhicks.com/2026/12/04/nsa-immediate-pqc-transition-ad-cs/)
- [OpenSSL Security Advisory, 1 December 2026](https://openssl-library.org/news/secadv/20261201.txt)
- [oss-security announcement of the December 2026 OpenSSL releases](https://www.openwall.com/lists/oss-security/2026/12/01/7)
- [OSV: CVE-2026-120667](https://osv.dev/vulnerability/CVE-2026-120667)
- [NSA press release: immediate transition to post-quantum cryptography (December 2026)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [NIST IR 8547 final (CSRC page)](https://csrc.nist.gov/pubs/ir/8547/final)
- [RFC 9964: ML-DSA for JOSE and COSE](https://www.rfc-editor.org/rfc/rfc9964.html)
- [OpenSSL release timeline](https://openssl-library.org/news/timeline/)

Primary sources are cited for each input in section 2; secondary commentary is retained for context only and does not support any disposition on its own.

### Release history

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 11 Dec 2026 | First baseline release: named profiles for all classes including APPR-SIG; statuses reflect NSA PP-26-4956, NIST IR 8547 final and the December 2026 OpenSSL advisory; known vulnerabilities KV-01 to KV-09; decisions D1 to D11; watch items W1 to W6. Consolidates the pre-release drafts. |
