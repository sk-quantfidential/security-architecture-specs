# Security Architecture Patterns

**SEC-PAT-001 · v1.0.0** · Dec 11, 2026 · @Kingo

## Document control and rules

These patterns show engineers how to meet SPEC-SEC-001, SPEC-SEC-002 and SPEC-SEC-003 without naming an algorithm in application code; cryptographic choices arrive from REG-CRY-001 as signed configuration.

| Field | Value |
| --- | --- |
| Document ID | SEC-PAT-001 |
| Version | 1.0.0 |
| Implements | SPEC-SEC-001 v1.0.0; SPEC-SEC-002 v1.0.0; SPEC-SEC-003 v1.0.0 |
| Supports | REG-CRY-001 v1.x |
| Owner | Head of Platform Engineering, with Security Architecture review |
| Code lives in | Platform chassis SDK |
| Release triggers | Register releases that add a class or change an interface; platform or tooling changes; incident lessons; at least quarterly review |

**Versioning.** Semantic versions, independent of the specifications. **Major** changes an SDK interface or removes a pattern; **minor** adds a pattern or option; **patch** corrects text or examples.

**Four rules every pattern follows.**

1. **Purposes, not algorithms.** Application code names a purpose; configuration maps it to an immutable profile ID; the profile ID travels on the wire.
2. **Self-describing outputs, allow-listed inputs.** Outputs carry profile and key IDs; verifiers accept only what the allow-list for that purpose and issuer contains, and verify the exact bytes they then parse.
3. **Authority from its origin.** A service may forward or narrow another principal's authority, never assert or widen it; authority is verified back to its original issuer.
4. **Planned change overlaps; compromise cuts.** Planned rotation and migration overlap old and new and can roll back (P4). Compromise stops trust at once and never rolls back (P17).

Examples are in Python and TypeScript and are illustrative; the chassis SDK is the reference implementation. Names such as `crypto`, `registry`, `audit` and `authz` are SDK objects.

**How each pattern is laid out.** Every pattern uses the same six headings. *Problem*: what goes wrong without it. *Security property*: what the pattern achieves, stated so it can be tested. *Implementation*: the approach, illustrative code and implementation rules. *Assumptions*: what must hold in the deployed environment for the property to hold. *Limitations*: what the pattern does not achieve. *Conformance*: the tests in the table at the end that check the assumptions.

## Pattern index

Twenty-one patterns; P1, P4 and P17 underpin all the others.

| Pattern | Use when | Profile classes |
| --- | --- | --- |
| P1 Crypto port | Any application cryptographic operation | All except protocol stacks |
| P2 Envelope encryption | Storing or sending confidential data | ENV |
| P3 Signed tokens | Issuing or verifying tokens | TOK-SIG, TOK-SYM |
| P4 Planned rotation and migration | Scheduled key or profile change | All |
| P5 Secure bootstrap and continuing compliance | Every service start and runtime | WID, POL-SIG |
| P6 Security context propagation | Passing caller context between services | CTX |
| P7 Delegation and resource-level access | A service acting for a user; tenant and resource checks | TOK-SIG, CTX |
| P8 Signed policy and configuration | Loading policy, crypto configuration or register releases | POL-SIG |
| P9 Transport configuration | TLS, mesh, SSH, VPN, drivers, counterparty circuits | TLS-EXT, TLS-INT, SSH-ADM, VPN, PRIV-CIRCUIT |
| P10 Event envelope and idempotent consumer | Publishing or consuming events | ENV, MSG-SIG |
| P11 Streaming sessions | WebSocket or server-sent events | TOK-SIG, TOK-SYM |
| P12 Inventory, release gate and runtime admission | Every build and every running workload | All |
| P13 Exceptions | Any Amber, Red-migration or External residual use | All |
| P14 Break-glass | Emergency privileged access | SSH-ADM |
| P15 Local development | Developer machines | All |
| P16 Advisory impact and migration | An authority advisory or disposition change | All |
| P17 Emergency revocation and containment | Suspected or confirmed compromise | All |
| P18 Outbound machine credentials and request signing | Calling external providers | REQ-SIG |
| P19 Audit buffering and integrity | Emitting security and business evidence | MSG-SIG, EVID |
| P20 Recovery fencing and long-term evidence | Failover, restore, records needing long-term verification | EVID |
| P21 Verifiable approvals | High-consequence operations under maker-checker, at L3 | APPR-SIG, TOK-SIG |

## P1 Crypto port

**Problem.** Algorithms named in code cannot be changed quickly or counted, and loosely specified crypto APIs fail open.

**Security property.** Every cryptographic operation in a service uses the profile that signed configuration assigns to a declared purpose. A verification or decryption either returns exactly the bytes that were authenticated or fails with one generic error.

**Implementation.** One port per service with a precise contract: purpose in, profile from signed configuration, exact-bytes verification, one generic error, runtime status checks. Protocol stacks are out of scope (P9).

**Configuration** (rendered and signed by the register pipeline, verified by P8; services never edit it):

```yaml
register_version: 2.0.0
service: example-service
purposes:                      # only these purposes are usable by this service
  ctx.propagate:    { issue: CTX-2, accept: [CTX-2] }
  events.payments:  { issue: ENV-2, accept: [ENV-2] }
  tokens.internal:  { issue: TOK-SIG-2, accept: [TOK-SIG-2, TOK-SIG-1] }
exceptions:
  EX-KV01: { profile: TOK-SIG-1, mode: accept_only, expires: 2027-06-30 }
  EX-TOK-1: { profile: TOK-SIG-2, mode: issue_and_accept, expires: 2027-12-10 }
limits: { max_input_bytes: 1048576 }
```

**Interface** (Python):

```python
class CryptoPort(Protocol):
    def seal(self, purpose: str, plaintext: bytes, binding: Binding) -> bytes: ...
    def open(self, purpose: str, sealed: bytes, binding: Binding) -> bytes: ...
    def sign(self, purpose: str, payload: bytes) -> Signed: ...        # Signed = payload + profile + kid + sig
    def verify(self, purpose: str, signed: Signed, issuer: str) -> bytes: ...  # returns the exact verified bytes
    def mac(self, purpose: str, payload: bytes) -> Tagged: ...
    def verify_mac(self, purpose: str, tagged: Tagged, issuer: str) -> bytes: ...

class CryptoError(Exception):
    """The only error callers see. Detail goes to telemetry, never to the caller."""
```

**Contract.**

1. **Purpose authorisation.** A purpose not in this service's configuration raises `CryptoError` and an alarm.
2. **Exact bytes.** `verify` and `verify_mac` return the bytes that were verified; callers parse only those bytes, never a separately held copy.
3. **Canonical input.** Structured data is canonicalised by the SDK before signing; inputs above `max_input_bytes` are refused before any work.
4. **Allow-lists.** A received profile and key ID must be in `accept` for that purpose and registered to the claimed issuer. MAC verification uses a verify-only key-store operation; the service never holds a key that could also create tags.
5. **Runtime status.** On every configuration refresh the port re-checks dispositions, key states and exception expiry. An expired exception stops the use it covered immediately; a revoked key is refused at once (P17).
6. **Errors.** One generic `CryptoError`; no partial plaintext; no distinction between a bad key, a bad tag and a malformed input visible to callers.
7. **Telemetry.** Every call emits purpose, profile, key ID and outcome. If telemetry is unavailable the port buffers within bounds and keeps protecting data; overflow follows P19.
8. **Boundary.** The port wraps approved libraries and key-store APIs; it never re-implements primitives and does not replace TLS, SSH or database-driver cryptography.

**Never.** Import a cryptographic library outside the SDK; pass an algorithm name; branch on algorithm in application code; catch `CryptoError` and continue as if verified. P12 enforces these statically.

**Assumptions.** Application code has no other route to cryptographic libraries or key material (P12 enforces this statically). Configuration is loaded only through P8. The key store enforces verify-only rights for MAC keys. Approved libraries implement their primitives correctly.

**Limitations.** TLS, SSH and database-driver cryptography are outside the port (P9). The port does not constrain a compromised process: it can still request any operation its declared purposes allow.

**Conformance.** Service: purpose not in the declaration, direct crypto import; malformed envelope (one generic error); expired exception in a running service.

## P2 Envelope encryption

**Problem.** Ciphertext without identifiers cannot be migrated; ciphertext bound only to a table or column can be swapped between rows or tenants; nonce reuse after restore breaks AEAD.

**Security property.** A sealed value decrypts only in the tenant, record, field and version it was sealed for, and no data key is used beyond its usage budget.

**Implementation.** A strictly framed, authenticated header; associated data that binds the exact record; nonce and usage budgets owned by the key store.

**Wire format.**

```text
| 1-byte format version | 2-byte header length (max 512) | header (canonical JSON) | ciphertext and tag |
header = {"p": "<profile>", "kid": "<data-key id>", "n": "<nonce, base64url>"}
```

**Binding.** The caller passes a `Binding` naming tenant, resource type, resource ID, field and record version. The port serialises it canonically and appends the framed header; together they form the associated data. Moving a value to another row, tenant, field or version makes decryption fail.

```python
@dataclass(frozen=True)
class Binding:
    tenant: str; resource_type: str; resource_id: str; field: str; version: int

def seal(self, purpose: str, plaintext: bytes, b: Binding) -> bytes:
    self._authorise(purpose)
    prof = self.config.issue_profile(purpose)
    # Reserve usage first: never allocates beyond the key's budget; unused reservations are discarded
    key = self.keys.reserve_encryption(purpose=purpose, tenant=b.tenant,
                                       bytes_required=len(plaintext))
    nonce = self.random.nonce(prof.nonce_bytes)           # approved random generator
    hdr = canonical_json({"p": prof.id, "kid": key.kid, "n": b64url(nonce)})
    framed = bytes([1]) + len(hdr).to_bytes(2, "big") + hdr
    return framed + self.backend(prof).aead_encrypt(key, nonce, plaintext, canonical(b) + framed)

def open(self, purpose: str, sealed: bytes, b: Binding) -> bytes:
    self._authorise(purpose)
    try:
        if sealed[0] != 1: raise ValueError
        n = int.from_bytes(sealed[1:3], "big")
        if n > 512 or len(sealed) < 3 + n + 16: raise ValueError
        framed, ct = sealed[:3 + n], sealed[3 + n:]
        hdr = strict_json(framed[3:], keys={"p", "kid", "n"})
        prof = self.config.accepted_profile(purpose, hdr["p"])
        key = self.keys.data_key(purpose, hdr["kid"], tenant=b.tenant)
        return self.backend(prof).aead_decrypt(key, b64url_dec(hdr["n"]), ct, canonical(b) + framed)
    except Exception:
        self.telemetry.failure(purpose, "open")
        raise CryptoError()                                 # one error, no detail
```

**Implementation rules.**

- Budgets come from the ENV profile; the key store rotates data keys before the budget, across all replicas.
- Random nonces avoid dependence on restored or coordinated counter state; residual collision risk is managed by the profile's usage limits. How reservations are implemented (central counter, per-replica quota, provider mechanism) is an implementation choice, provided no key is used beyond its budget.
- Data keys are per tenant (and per resource set where useful); unwrap rights go only to named workload identities.
- Rollback of a whole record to an older valid version is not prevented by encryption: the record version in the binding plus the authoritative version in the store (SPEC-SEC-003 section 9) prevent it.
- Data sealed under a Red profile is opened only by the migration job that re-seals it.

**Assumptions.** The key store's usage reservation is atomic across all replicas. The data store holds an authoritative record version (SPEC-SEC-003 section 9). Unwrap rights are granted only to named workload identities. The random source is sound.

**Limitations.** Encryption alone does not stop a whole record being rolled back to an older valid version; the authoritative version check does. Usage and message-size parameters are completed when implementations and workloads are known (REG-CRY-001 D8).

**Conformance.** Service: ciphertext moved to another record, tenant, field or version; encryption request that would exceed the key's budget. Platform: nonce state after restore.

## P3 Signed tokens

**Problem.** Tokens are forged when algorithms come from the token, substituted when audience or subject is unchecked, replayed when they are pure bearer tokens, and stranded when a format is withdrawn (today: PASETO v4.public, KV-01).

**Security property.** A service accepts a token only if a registered issuer produced it under an allowed profile, for this audience, within its lifetime, and, where the purpose requires binding, it is presented by the workload it was bound to.

**Implementation.** Per-purpose allow-lists of formats and keys, mandatory claims, binding to the presenting workload, and a planned migration procedure.

**Choosing a token type.**

- Same service issues and verifies: a TOK-SYM profile (opaque reference or sealed token). Nothing to forge with a public key.
- Other services verify: a TOK-SIG profile, short-lived, audience-restricted and bound to the presenting workload.
- User sessions and refresh tokens: opaque references held server-side.

**Mandatory claims.** Issuer, subject, audience (one service), issued-at, expiry (15 minutes or less on Amber profiles), token ID, key ID; for delegated tokens, the actor chain (P7). Clock skew tolerance at most 30 seconds.

```typescript
export async function verifyToken(purpose: string, token: string,
    expect: { iss: string; aud: string; presenter: string }): Promise<Claims> {
  const format = tokenFormat(token);                       // from the token's fixed prefix or header
  const kid = tokenKeyId(token);
  const key = registry.verificationKey(purpose, expect.iss, kid);   // allow-list only
  if (!key || !key.formats.includes(format) || (key.state !== "active" && key.state !== "retiring"))
    throw new TokenRejected();
  const claims = await crypto.verifyToken(key, token, { implicit: expect.presenter });  // exact bytes
  if (claims.iss !== expect.iss || claims.aud !== expect.aud) throw new TokenRejected();  // this audience only
  if (key.requiresBinding && claims.cnf !== expect.presenter) throw new TokenRejected();  // missing binding fails
  assertTimes(claims, { maxTtlSeconds: key.maxTtl, skewSeconds: 30 });
  telemetry.op(purpose, key.profile, kid, "verify", { format });
  return claims;
}
```

**Bearer or possession.** Tokens are bound to the presenting workload (PASETO implicit assertion, or a confirmation claim matched to the mTLS peer) wherever the format allows. Where the purpose requires binding, a token with missing binding information is rejected. A purpose that permits unbound tokens accepts bearer tokens only with a lifetime of 5 minutes or less and an audience of one service. A token issued for one audience is never treated as execution authority by another.

**Planned migration** (KV-01 and every later format change) follows P4: accept the new format everywhere, confirm through telemetry, switch issuers, wait out the longest token lifetime, retire the old key. For KV-01: purpose `tokens.internal` issues TOK-SIG-2 and accepts TOK-SIG-1 under EX-KV01 until 30 June 2027 at the latest; dashboard `crypto.op{format="v4.public"}` by issuer and verifier.

**Compromise** of a token-signing key never uses this procedure; it uses P17, and outstanding tokens are rejected immediately.

**Assumptions.** Clocks are within 30 seconds. Issuers' signing keys are held in the key store. The peer identity used for binding comes from an attested workload credential (P5) over mutual TLS (P9). Revocation reaches verifiers as P17 describes.

**Limitations.** Where a purpose permits unbound bearer tokens, anyone who captures one can replay it within its 5-minute life. Independent construction assurance for PASETO profiles remains to be documented (REG-CRY-001 D9).

**Conformance.** Service: token for another audience, or missing required binding; wrong tenant, resource, issuer, audience or stale context.

## P4 Planned rotation and migration

**Problem.** Flag-day rotations cause outages, and outages create pressure to skip them.

**Security property.** Planned key and algorithm changes complete without an outage: no verifier or decryptor receives an output it cannot process, and only the active key produces new outputs.

**Implementation.** One state machine for planned changes, where a new algorithm is just a new key under a new profile. This pattern is for planned change only; compromise uses P17.

**Key states** (held in the register, pushed in signed configuration):

1. `pending`: generated in the key store and admitted; not distributed.
2. `accept`: verifiers and decryptors accept it; nobody issues with it.
3. `active`: the one key used for new outputs for that purpose; still accepted.
4. `retiring`: accepted for verification or decryption only, for the overlap period.
5. `retired`: rejected everywhere; kept only to decrypt archives where the retention rule requires.
6. `destroyed`: zeroised; destruction recorded.

A compromised key leaves this machine at any state and goes straight to `revoked` under P17.

**Overlap periods.**

| Purpose kind | Gate before `active` | Minimum time in `retiring` |
| --- | --- | --- |
| Tokens and contexts | Every verifier reports the key | Longest token lifetime plus 5 minutes |
| Envelope data keys | Every reader reports the key | Until data is re-wrapped or its retention ends |
| Workload credentials | Trust bundle carries both | Credential lifetime |
| CA hierarchy, including algorithm change | Dual trust bundle everywhere | Longest certificate lifetime under the old CA |

**Rollback.** Only to the previous `active` key while it is still `retiring`, and only if it is not suspected of compromise.

**Renewal points** follow the SPEC-SEC-001 section 6.1 table (for example, workload credentials renew at 50% of lifetime; long-lived certificates 30 days before expiry). Transitions are automated and audited.

**Assumptions.** Verifiers and readers report the keys they hold, so telemetry can gate each transition. Token and credential lifetimes are enforced, so the overlap periods are long enough.

**Limitations.** Not for compromise, which uses P17. Rollback is possible only while the previous key is still retiring.

**Conformance.** No dedicated test in this release; the P16 drills exercise it. A rotation test (new key activated only after every verifier reports it, with no failed requests) is proposed for the next minor release.

## P5 Secure bootstrap and continuing compliance

**Problem.** A service can start with no trustworthy way to check its own configuration, or drift out of compliance after a clean start.

**Security property.** A service serves traffic only with an attested identity and with configuration whose signature, version and profiles it has verified, and it stops serving when it can no longer re-establish either.

**Implementation.** Two trust anchors that do not depend on each other, a fixed start sequence, and the same checks repeated while the service runs.

**Trust anchors.**

| Anchor | Used to verify | Delivered by | Recovery |
| --- | --- | --- | --- |
| Workload attestation (platform identity of the node and workload) | That this workload may receive its identity | The orchestrator and workload-identity agent | Re-attestation after the agent's trust bundle is rotated by ceremony |
| Configuration-signing root (POL-SIG public keys) | Crypto configuration, policy bundles and register releases | Baked into the signed image, and cross-checked against the attested trust bundle | New root delivered in a new signed image; dual roots during rollover |

Identity never depends on configuration that identity is needed to fetch: the image carries the configuration-signing root, so the service can verify configuration delivered over any channel.

**Start sequence.** The process exits on any failure; the orchestrator restarts it and alerts after three failures.

1. Obtain the workload credential (attested); refuse it if its profile is not permitted for WID.
2. Fetch crypto configuration and policy; verify both against the image's signing root over the exact bytes (P8); refuse any version lower than the last accepted one recorded in durable storage.
3. Check every declared purpose resolves to a permitted profile and every needed key is admitted.
4. Authenticate to the secrets engine with the workload credential; fetch runtime credentials.
5. Emit `crypto.inventory` (purposes, profiles, key IDs, library versions) and pass readiness.

**Continuing compliance.** Every configuration refresh, and at least every 5 minutes, the service repeats steps 2 and 3, applies tightening at once, and stops any use whose exception has expired. If credentials cannot be renewed by 75% of their lifetime, the service alarms; at expiry it stops serving.

**Assumptions.** The orchestrator and workload-identity agent attest correctly. The signed image carries the correct configuration-signing root. The durable record of the last accepted version is itself protected against rollback.

**Limitations.** Recovery after compromise of a root of trust (attestation or configuration signing) needs a separately designed trust-recovery procedure. Anti-rollback is only as strong as the integrity of the persistent state it compares against.

**Conformance.** Service: altered policy bytes under a valid signature; older bundle after restart. Platform: unverified artefact or unsupported dependency at runtime.

## P6 Security context propagation

**Problem.** A context signed by the forwarding service proves which service sent it, not that the user really holds the roles inside it; and a MAC key a verifier can use to verify, it can usually use to sign.

**Security property.** A downstream service grants no more authority than the user's verifiable token, or a P7 delegated token, carries; the forwarder can narrow scope but not widen it; and a captured context cannot be used for another request.

**Implementation.** The context carries the user's original verifiable token (or a P7 exchanged token) for authority, plus a forwarder signature, bound to this request, for origin.

```python
# Sender
def propagate(ctx: SecurityContext, me: str, audience: str, req: Request) -> dict[str, str]:
    envelope = {
        "authority": ctx.original_token,                   # issued by the identity or token service
        "narrowed_scope": ctx.scope,                       # subset of the token's scope, or omitted
        "iss": me, "aud": audience, "iat": now(), "exp": now() + 60, "jti": new_id(),
        "req": request_digest(req.method, req.resource, req.body),
    }
    signed = crypto.sign("ctx.propagate", canonical_json(envelope))   # CTX profile; MAC via key store
    return {"X-Sec-Ctx": signed.encode()}

# Receiver, after the mTLS handshake
def accept(headers: dict, peer: str, me: str, req: Request) -> SecurityContext:
    body = crypto.verify("ctx.propagate", Signed.decode(headers["X-Sec-Ctx"]), issuer=peer)
    env = strict_json(body)                                # parse only the verified bytes
    if env["iss"] != peer or env["aud"] != me or env["exp"] < now():
        raise ContextRejected()
    if env["req"] != request_digest(req.method, req.resource, req.body):
        raise ContextRejected()                            # bound to this request
    claims = verify_token("tokens.user", env["authority"], expect=AUTHORITY_EXPECTATIONS)
    scope = narrow(claims["scope"], env.get("narrowed_scope"))   # intersection only
    return SecurityContext(subject=claims["sub"], tenant=claims["tenant"], scope=scope,
                           forwarder=peer, request_id=env["jti"])
```

**Implementation rules.**

- Forwarded identity establishes provenance; delegated authority establishes permission to act. The forwarded user token is used for attribution, and as authority only where its audience is this service; otherwise the caller obtains a delegated token (P7). The forwarder's signature contributes origin and request binding, never roles.
- With a MAC profile (CTX-2), each issuer's key stays in the key store; the issuer may `mac`, its named callees may only `verify`. With CTX-3 (signatures), verifiers need only public keys.
- Request binding makes a captured context useless for any other request. For non-idempotent consequential operations, also check the `jti` against a shared, atomic replay store, or rely on the operation's idempotency key (SPEC-SEC-003 section 7).
- Expiry 60 seconds or less; no context accepted over a connection that is not mutually authenticated.

**Assumptions.** Every hop is mutually authenticated. MAC keys stay in the key store, with verify-only rights for callees. A shared, atomic replay store or an idempotency key exists for non-idempotent consequential operations.

**Limitations.** Remote MAC verification adds latency and an availability dependency; evaluate it against expected workloads, or use a signature profile (CTX-3). Without a replay store or idempotency key, a context can be replayed for the same request within its 60-second life.

**Conformance.** Service: workload fabricates or widens delegated privileges; wrong tenant, resource, issuer, audience or stale context; context replayed for a different request. Platform: same context replayed across replicas for a non-idempotent operation.

## P7 Delegation and resource-level access

**Problem.** A downstream service must know who asked (the user) and who is acting (the service), check both, and check that the resource belongs to the right tenant.

**Security property.** A delegated token is never wider than the subject token, names every actor, and is accepted only by its one audience; resource ownership and tenant are checked against the owning service's own records.

**Implementation.** The acting service exchanges the user's token at the platform token service (OAuth 2.0 token exchange, RFC 8693) for a delegated token that can only be narrower; the owning service then checks resource ownership itself.

```python
def call_as_user(user_token: str, downstream: str, operation: str, resource_id: str, body: dict):
    delegated = token_service.exchange(
        subject_token=user_token,
        actor=workload_identity.id(),           # proven by mTLS to the token service
        audience=downstream,
        scope=operation,                         # must be within the user's scope
        resource=resource_id,                    # optional: restricts to one resource
        purpose="tokens.delegated")
    return http.post(downstream, json=body, headers={"Authorization": f"Bearer {delegated}"})

# Downstream, in the service that owns the resource
claims = verify_token("tokens.delegated", token, expect={"iss": TOKEN_SERVICE, "aud": ME, "presenter": peer})
if claims["act"]["sub"] != peer:
    raise Forbidden()                            # actor must be the mTLS peer
resource = repository.get(resource_id)
if resource.tenant != claims["tenant"] or (claims.get("resource") and claims["resource"] != resource_id):
    raise Forbidden()                            # resource-level and tenant check
authz.enforce(subject=claims["sub"], actor=claims["act"], action=operation, resource=resource)
```

**Implementation rules.**

- The token service checks that this actor may act for this user and scope; it never issues wider scope than the subject token holds.
- Delegated tokens have one audience and live 5 minutes or less; the actor chain records every hop, and policy may cap its length.
- Resource ownership and tenant are checked in the owning service against its own records, never inferred from the caller.
- Business authority for high-consequence operations (limits, approvals, mandates) is checked separately at execution, as SPEC-SEC-003 section 7 requires.

**Assumptions.** The token service is the only issuer of delegated tokens and holds the rules on which actors may act for which users. Owning services hold authoritative ownership and tenant records.

**Limitations.** The pattern does not check business authority (limits, approvals, mandates); SPEC-SEC-003 section 7 requires that separately at execution.

**Conformance.** Service: workload fabricates or widens delegated privileges; wrong tenant, resource, issuer, audience or stale context.

## P8 Signed policy and configuration

**Problem.** A loader that verifies a signature and then parses a different copy of the bytes, or accepts an older signed version after a restart, lets an attacker substitute or roll back policy.

**Security property.** A service acts only on policy, configuration and register releases whose exact bytes were signed for it, never on a version older than one it has accepted, and on a loosening release only after its delay.

**Implementation.** One loader for policy bundles, crypto configuration and register releases: verify the exact bytes, check a signed manifest, activate atomically, and record the accepted version durably.

**Signed manifest fields.** Artefact type, audience (service or environment), version (monotonic), issued-at, expiry, SHA-384 digest of each file, signer key ID.

```python
def load_signed(kind: str, blob: bytes, sig: Signed) -> Artefact:
    verified = crypto.verify(f"{kind}.signing", sig.with_payload(blob), issuer=SIGNING_ROOT[kind])
    manifest, files = unpack(verified)                     # parse only the verified bytes
    if manifest.type != kind or ME not in manifest.audience:
        raise Rejected()
    if manifest.expires < now():
        raise Rejected()
    if manifest.version <= state.last_accepted(kind):      # durable, survives restart
        raise Rejected()                                    # no rollback
    if kind == "register" and not (manifest.ordinary_approvals_ok() or manifest.emergency_restriction_only()):
        raise Rejected()                                    # SPEC-SEC-001 section 6.3
    artefact = build(files)                                 # fully validated before activation
    with state.transaction():
        activate(artefact); state.record_accepted(kind, manifest.version)
    return artefact

def authorise(ctx: SecurityContext, action: str, resource: Resource) -> None:
    decision = pdp.evaluate({"subject": ctx.subject, "actor": ctx.actor, "tenant": ctx.tenant,
                             "action": action, "resource": resource.attributes()})
    audit.decision(ctx, action, resource, decision, policy_version=pdp.version)
    if not decision.allow:
        raise Forbidden()
```

**Implementation rules.**

- Default deny. Domain invariants are still enforced in domain code.
- Decision cache at most 5 minutes, keyed on subject, actor, tenant, action and resource attributes; flushed at once on any revocation or entitlement change event.
- If no valid bundle can be loaded, the last accepted one is used for at most 15 minutes, then every decision is deny.
- Policy has its own tests in the pipeline; a failing test blocks signing. Loosening register releases carry a not-before time 24 hours after signing, and the loader does not activate them earlier unless the manifest carries a declared-incident flag signed by the CISO.

**Assumptions.** The verification root comes from the signed image (P5). Accepted versions are recorded in durable storage that is itself protected against rollback. Clocks are accurate enough to enforce not-before and expiry times.

**Limitations.** Recovery after compromise of the configuration-signing root needs a separately designed trust-recovery procedure. Anti-rollback depends on the integrity of the persistent state against which versions are compared.

**Conformance.** Service: altered policy bytes under a valid signature; older bundle after restart. Platform: emergency signer publishes anything other than the four restrictive operations.

## P9 Transport configuration

**Problem.** Hand-typed TLS settings drift from policy; a legacy fallback added to a shared listener weakens every client; early data and long-lived resumption let requests be replayed or survive revocation.

**Security property.** Every endpoint negotiates only the profiles its class permits, cannot be downgraded through a shared listener, accepts no early data, and does not resume a session beyond its credential's life.

**Implementation.** Endpoints declare a profile class; a renderer produces native configuration for each component from REG-CRY-001, with fixed safe settings the profile cannot override.

```yaml
# endpoint manifest, written by the service team: no algorithm names
endpoints:
  - { name: orders-api, boundary: east-west, transport: TLS-INT }
  - { name: client-gateway, boundary: north-south, transport: TLS-EXT }
  - name: broker-x-legacy                   # dedicated listener, never shared
    boundary: north-south
    transport: TLS-EXT
    peers: [ "broker-x" ]
    exception: EX-TLS-BROKERX
  - { name: exchange-y-circuit, boundary: counterparty, transport: PRIV-CIRCUIT }
```

```python
FIXED = {"early_data": False, "renegotiation": False, "compression": False}

def render(ep: Endpoint, reg: Register, target: str) -> str:
    prof = reg.profile_for(ep.transport, exception=ep.exception)   # Red refused; Amber needs live exception
    if ep.exception and not ep.peers:
        raise RenderError("fallback profiles need a dedicated listener with named peers")
    return TEMPLATES[target].render(
        **FIXED,
        min_version=prof.min_version, groups=prof.groups, ciphers=prof.ciphers,
        ticket_lifetime=min(prof.ticket_lifetime, reg.credential_lifetime("WID")),
        client_auth=(ep.boundary == "east-west"),
        allowed_peers=ep.peers or None)
```

**Implementation rules.**

- Templates exist for the mesh or proxy, application TLS libraries, database drivers, the SSH daemon and VPN gateways; platform engineering owns them.
- Resumption tickets never outlive the credential; key or credential revocation rotates ticket keys.
- Connection telemetry records negotiated version and group, so classical-only key exchange can be measured.
- A conformance probe per environment connects offering only Red groups, attempts early data, and tries a fallback profile on a shared listener; all three must fail.
- PRIV-CIRCUIT endpoints record which of confidentiality, peer authentication and integrity the circuit actually provides; private connectivity alone gives isolation, and missing properties are recorded against the integration.

**Assumptions.** Every component's configuration comes from the renderer's templates. Components honour the settings rendered for them. The conformance probe runs in each environment.

**Limitations.** Private connectivity provides isolation only; properties a PRIV-CIRCUIT circuit lacks are recorded against the integration, not supplied by this pattern. A component without a template is outside the pattern until one exists.

**Conformance.** Service: fallback profile offered on a shared listener; early-data request. The per-environment probe in the implementation rules.

## P10 Event envelope and idempotent consumer

**Problem.** A signature that does not cover the routing key or a durable event ID lets events be re-routed or replayed as new; a shared topic key says nothing about who produced an event; broker redelivery causes duplicate effects.

**Security property.** A consumer applies only events that an authorised producer signed for that tenant and route, and the same event identity produces at most one committed internal effect within the transactional boundary and the deduplication retention period.

**Implementation.** A signed, immutable envelope carrying identity, routing and causation; per-producer origin authentication; consumers that deduplicate on event ID before any effect.

**Envelope** (signed by the producer on its MSG-SIG profile; payload sealed with P2):

```text
event_id, event_type, topic, partition_key, tenant, producer, causation_id, correlation_id,
producer_sequence, created_at, schema_version, sealed_payload
```

```python
# Producer: the event ID is created once and kept stable across retries (stored with the outbox record)
def publish(outbox_row) -> None:
    env = outbox_row.envelope                                   # includes event_id, tenant, routing
    env["sealed_payload"] = b64url(crypto.seal(f"events.{env['topic']}", outbox_row.body,
                                   Binding(env["tenant"], "event", env["event_id"], "payload", 1)))
    signed = crypto.sign("events.origin", canonical_json(env))
    broker.send(env["topic"], key=env["partition_key"], value=signed.encode())

# Consumer
def handle(msg) -> None:
    try:
        signed = Signed.decode(msg.value)
        env = strict_json(crypto.verify("events.origin", signed, issuer=signed.claimed_issuer()))
        if env["producer"] != signed.claimed_issuer() or env["topic"] != msg.topic \
                or env["partition_key"] != msg.key:
            raise Rejected()                                      # re-routed or relabelled
        authz.require_producer(env["producer"], env["tenant"], env["topic"], env["event_type"])
        authz.require_consumer(workload_identity.id(), env["tenant"], env["topic"], env["event_type"])
    except Exception:
        return quarantine(msg, reason="verification")
    with store.transaction():                                     # one transaction for inbox and effect
        if not store.try_insert_inbox(env["event_id"]):            # unique constraint on event identity
            return                                                # already processed: no effect
        body = json.loads(crypto.open(f"events.{msg.topic}", b64url_dec(env["sealed_payload"]),
                                      Binding(env["tenant"], "event", env["event_id"], "payload", 1)))
        apply_internal_effect(env, body)                          # a failure rolls back the inbox insert too
```

**Implementation rules.**

- Origin is proved only by the producer's signature (or a verify-only key-store MAC); the topic encryption key is for confidentiality and proves nothing about who wrote the event.
- Deduplication records are kept at least as long as the broker's retention plus replay window.
- Quarantined events raise an alert and are never processed silently later.
- External, irreversible effects are not made exactly-once by this pattern; projects add durable effect tracking and reconciliation (SPEC-SEC-003 section 9). Ordering rules are domain decisions.

**Assumptions.** The inbox insert and the internal effect commit in one transaction. Deduplication records are kept at least as long as the broker's retention plus replay window. Producer signing keys are held under the producer's MSG-SIG profile.

**Limitations.** The pattern does not provide exactly-once delivery, or exactly-once effects in external systems. Producer outbox semantics, ordering, aggregate versions and external side effects depend on the project's state model and are assessed by the project.

**Conformance.** Service: duplicate event, changed routing key, unauthorised producer; same event delivered to two consumer replicas concurrently. Platform: broker redelivery.

## P11 Streaming sessions

**Problem.** WebSocket and server-sent-event connections outlive tokens, permissions and revocations; re-authentication can silently switch principal or tenant.

**Security property.** A streaming session never outlives its token, never changes principal or tenant, and delivers only messages its principal is currently permitted to receive.

**Implementation.** Authenticate at upgrade, cap the session at the token's life, subscribe to revocation and entitlement events, and re-authorise every subscription when anything changes.

```python
async def on_upgrade(ws, token: str, peer: str):
    claims = verify_token("tokens.session", token, expect={"iss": IDP, "aud": ME, "presenter": peer})
    s = sessions.open(ws, principal=claims["sub"], tenant=claims["tenant"], expires=claims["exp"])
    events.subscribe(s.principal, on_change=lambda e: reauthorise_all(s, e))   # revocation, entitlement change

async def on_message(s, msg: dict):
    if s.expired():
        return await s.close("expired")
    if msg["type"] == "reauth":
        c = verify_token("tokens.session", msg["token"], expect=s.expect)
        if c["sub"] != s.principal or c["tenant"] != s.tenant:
            return await s.close("principal_changed")       # never switch identity in place
        s.renew(c["exp"]); return await reauthorise_all(s, None)
    authz.enforce(s.context(), f"stream:{msg['type']}", resource=msg.get("channel"))
    await handlers[msg["type"]](s, msg)

async def reauthorise_all(s, event):
    if event and event.kind == "revoked":
        return await s.close("revoked")                    # within the 1-minute clock
    for sub in list(s.subscriptions):
        if not authz.can(s.context(), "stream:subscribe", resource=sub.channel):
            s.unsubscribe(sub)
```

**Implementation rules.** Re-authentication request at 80% of session life; close at expiry; outbound messages filtered by current permissions; every open, re-authentication, unsubscription and close is audited.

**Assumptions.** Revocation and entitlement-change events reach the host holding the session (P17). Token lifetimes are enforced as P3 describes.

**Limitations.** Messages already delivered before an entitlement change or revocation event arrives cannot be recalled.

**Conformance.** Platform: revoked identity on an established session.

## P12 Inventory, release gate and runtime admission

**Problem.** Cryptography arrives through transitive and bundled dependencies, and a workload that was compliant at release can stop being compliant while it runs.

**Security property.** No artefact is signed, admitted or kept running with an unapproved library or runtime combination, an unremediated vulnerability, a direct crypto import or an undeclared purpose.

**Implementation.** A build-time gate before signing, the same checks at deployment admission, and continuous runtime inventory that flags and then evicts drift.

```python
def crypto_gate(sbom, cbom, decl, source_tree, reg, exceptions, vuln_db) -> list[str]:
    v = []
    for lib in sbom.crypto_libraries(include_transitive=True, include_bundled=True):
        combo = reg.supported_combination(lib.ecosystem, lib.name)
        if combo is None or not combo.approved:                 # admission criteria
            v.append(f"unsupported crypto library {lib.purl}")
        if vuln_db.unfixed(lib, severity_at_least="high", distro=lib.distro):   # remediation, checked separately   # backport-aware
            v.append(f"{lib.purl} lacks fixes for {vuln_db.ids(lib)}")
    for use in cbom.purposes():
        if use.purpose not in decl.crypto_purposes:
            v.append(f"purpose {use.purpose} not declared (SPEC-SEC-003 PS-15)")
        disp = reg.disposition(use.profile)
        if disp == "red" and use.mode == "issue":
            v.append(f"issuing on Red profile {use.profile}")
        elif disp in ("red", "amber") and not exceptions.covers(use, at=now()):
            v.append(f"{use.profile} without live exception")
    v += [f"direct crypto at {h.location}" for h in static_scan(source_tree, "no-direct-crypto")]
    v += [f"exception {e.id} expired" for e in exceptions.for_service(decl.project) if e.expired()]
    return v                                               # any entry blocks signing
```

**Implementation rules.**

- Admission and remediation are separate checks: a distribution backport can satisfy a vulnerability remediation requirement without making an unapproved library or runtime combination admissible. Version checks use fixed-in evidence per distribution, never bare version comparison.
- Deployment admission re-runs the checks against the signed artefact's attached SBOM and CBOM.
- A runtime inventory agent reports libraries actually loaded and crypto-port telemetry reports profiles actually used; drift raises an alert, and after the SPEC-SEC-002 section 8 service level the workload is evicted.
- Static rules flag direct crypto imports, algorithm-name literals in application code, algorithm read from tokens, and hard-coded secrets.

**Assumptions.** Each artefact's SBOM and CBOM are complete. Fixed-in evidence is available for each distribution. The runtime inventory agent runs on every node and reports the libraries actually loaded.

**Limitations.** Cryptography that is statically linked or bundled without appearing in the SBOM is caught only when runtime inventory or telemetry reports it. Eviction follows the SPEC-SEC-002 section 8 service level, not immediately.

**Conformance.** Service: purpose not in the declaration; direct crypto import. Platform: unverified artefact or unsupported dependency at runtime.

## P13 Exceptions

**Problem.** Exceptions checked only by nightly builds let a running service keep using a profile after its exception lapses.

**Security property.** No use covered by an exception continues for longer than one configuration refresh interval (at most 5 minutes) after the exception expires.

**Implementation.** Exceptions are signed register data, carried in each service's crypto configuration, and enforced by the port on every refresh as well as by the gate.

```yaml
# register/exceptions/EX-KV01.yaml (approved by pull request under maker-checker)
id: EX-KV01
kind: migration                       # migration | class-wide | standing | emergency
profile: TOK-SIG-1
mode: accept_only                     # Red profiles can never be issue mode
assets: [ "svc/orders-api", "svc/positions-api" ]
compensating_controls: [ "ttl<=900s", "mandatory-claims", "kid", "presenter-binding", "keys:HB" ]
monitoring: "crypto.op{profile=TOK-SIG-1} by issuer and verifier"
risk_owner: "<named owner>"
approved_by: [ "<Cryptography Owner>" ]
expires: 2027-06-30
not_for_compromised_material: true
```

**Runtime enforcement.** On each configuration refresh (at least every 5 minutes) the port drops any exception past expiry and stops the use it covered: an `accept_only` exception stops acceptance, an issuing exception stops issuance and the purpose falls back to its next permitted profile or fails closed. Each expiry emits an alert to the owner.

**Implementation rules.**

- A migration exception for a Red profile is always `accept_only`.
- Granting or extending an exception is a loosening register release (two signers, delay).
- Expiring within 30 days: reported to owners and the Cryptography Owner daily.
- Closing requires telemetry showing zero use for the covered assets.

**Assumptions.** Services refresh configuration at least every 5 minutes (P5). Exceptions reach services only as signed register data (P8).

**Limitations.** A service that cannot refresh keeps its last accepted configuration only within P8's staleness limit, after which it denies.

**Conformance.** Service: expired exception in a running service.

## P14 Break-glass

**Problem.** Emergency access that can be activated by the wrong person, reused, or used while unrecorded is the commonest insider path.

**Security property.** Emergency access is usable only by the approved requester, for the approved scope and window, once, and only while recording is live.

**Implementation.** An immutable approved request bound to one requester, one scope and one window; atomic single-use activation; recording live before credentials are issued.

```python
def activate(request_id: str, requester: SecurityContext) -> Credentials:
    with store.transaction():
        req = break_glass.get_for_update(request_id)          # immutable once approved
        if req.requester != requester.subject:
            raise Forbidden()                                  # only the named requester
        if req.state != "approved" or req.approval_expires < now():
            raise Forbidden()                                  # single use, unexpired
        if req.requester in req.approvers or len(set(req.approvers)) < req.required_approvals:
            raise Forbidden()                                  # distinct approvers; 2 for key scopes
        session = recording_gateway.open(requester, req.scope) # must be recording first
        if not session.recording_confirmed():
            raise Forbidden()
        creds = secrets_engine.issue_dynamic(role=req.scope.role, ttl=req.duration, bind_to=session.id)
        req.state = "active"; req.activated_at = now()
    audit.record("break_glass.activated", requester, req, expires=now() + req.duration)
    recording_gateway.on_failure(session.id, lambda: secrets_engine.revoke(creds))
    return creds
```

**Implementation rules.** Duration at most 4 hours; credentials expire on their own; revoking the requester's identity or the approval ends the session within 1 minute; review within 2 business days. Scopes touching key stores, HSMs or CAs need dual control and never permit key export.

**Assumptions.** The request store supports atomic single-use activation. Session-recorder health is observable before credentials are issued. Identity revocation reaches the session within 1 minute.

**Limitations.** Activation has external side effects; partial activation or failed persistence needs clean-up or expiry.

**Conformance.** Service: break-glass activation by the wrong actor, with expired approval, or with recording down. Platform: session recorder outage during break-glass.

## P15 Local development

**Problem.** Bypass flags added for convenience reach production, and a shared local agent socket lets one local process impersonate another.

**Security property.** Nothing in local development can weaken controls in a deployable artefact, and one local workload cannot obtain another's identity.

**Implementation.** A reduced local control plane with a separate development trust domain, the same crypto configuration rendered from the same register release, and no switches that weaken controls.

```yaml
# compose.dev.yaml (excerpt)
services:
  identity-server: { image: "${WID_SERVER_IMAGE}", volumes: [ "./dev/identity:/conf" ] }
  identity-agent:
    image: "${WID_AGENT_IMAGE}"
    volumes: [ "agent-socket:/run/agent" ]
    environment: { WORKLOAD_ATTESTOR: "container-labels" }   # each container attested separately
  secrets: { image: "${SECRETS_IMAGE}", command: [ "server", "-dev" ] }
  orders-api:
    build: .
    labels: { workload: "orders-api" }
    environment: { PLATFORM_PROFILE: developer, TRUST_DOMAIN: dev.local }
    volumes: [ "agent-socket:/run/agent:ro", "./dev/crypto:/conf:ro" ]
```

**Implementation rules.**

- The agent attests each workload by its own labels, so a container cannot obtain another's identity through the shared socket; the socket is mounted read-only and only into workloads that need it.
- The development trust domain, its roots and dev-mode secrets never appear in deployable artefacts; P12 fails any image containing them.
- Test fixtures (including Red-profile artefacts for negative tests) live only in test code paths that are excluded from deployable builds.
- There is no environment variable, flag or build tag that disables authentication, authorisation, P8 verification or the crypto port.

**Assumptions.** The local agent attests each workload by its own labels. P12 scans every deployable image for the development trust domain, its roots and dev-mode secrets.

**Limitations.** The local environment is not a security boundary against the developer's own machine; it protects deployable artefacts, not the workstation.

**Conformance.** No dedicated test in this release; the P12 build gate covers development roots in images. A test (development trust domain or dev-mode secret in a deployable image; one local workload requesting another's identity) is proposed for the next minor release.

## P16 Advisory impact and migration

**Problem.** When an advisory lands, teams lose time finding every use, including transitive, dormant and retained assets, and supplier dependencies.

**Security property.** Within the SPEC-SEC-002 service levels, the platform lists every recorded use of an affected profile, library or key and states where its view is incomplete; a downgraded profile stops issuing everywhere at once.

**Implementation.** A graph query over the register, declarations, telemetry, backups and suppliers that reports what it found and what it could not see; then the migration path for profile downgrades.

```sql
-- Transitive closure from any asset matching the advisory
WITH RECURSIVE hit AS (
  SELECT asset_id FROM crypto_assets
   WHERE profile_id = ANY(:profiles) OR algorithm = ANY(:algorithms)
      OR (library_purl = :purl AND NOT fix_evidence(:advisory, library_purl, library_version, distro))
  UNION
  SELECT d.dependant_id FROM asset_dependencies d JOIN hit h ON d.asset_id = h.asset_id
)
SELECT a.asset_id, a.class, a.owner, a.state,              -- includes dormant, retained, backups
       p.project, p.assurance_level, s.supplier
  FROM hit JOIN crypto_assets a USING (asset_id)
  LEFT JOIN project_declarations p ON p.asset_id = a.asset_id
  LEFT JOIN supplier_links s ON s.asset_id = a.asset_id
UNION
SELECT t.service, 'observed-use', svc.owner, 'live', svc.project, svc.assurance_level, NULL
  FROM crypto_ops_90d t JOIN services svc ON svc.name = t.service
 WHERE t.profile = ANY(:profiles);
-- Coverage report: services without telemetry, assets without dependency links, suppliers without attestation
```

**Migration path** (profile downgraded, no compromise):

1. Cryptography Owner publishes a REG-CRY-001 release disabling the profile (emergency path) or setting its cessation date (ordinary approval).
2. Issuance on the profile stops at once in every port; acceptance continues only where a migration exception lists the purpose.
3. Purposes with a next profile already in `accept` switch issuance automatically (P4); the query lists the rest for engineering.
4. P9 re-renders transport configuration; P12 blocks releases that still issue on the profile.
5. Telemetry confirms zero use; exceptions close.

**Drills.** At least twice a year in staging: migration for one profile and containment (P17) for one CA path, one token key, one context key and one data key; projects holding custody or signing keys add a drill per key type (SPEC-SEC-003). Each drill reports the query's coverage and the time against SPEC-SEC-002 service levels.

**Assumptions.** The register, project declarations, runtime telemetry, backup catalogues and supplier records are current and linked to one another.

**Limitations.** Uses outside those sources (an unregistered supplier, an uncatalogued archive) cannot be found; the query reports them only as coverage gaps.

**Conformance.** Platform: simulated advisory. The drills above.

## P17 Emergency revocation and containment

**Problem.** Treating a compromise like a rotation leaves the compromised key accepted through an overlap and allows rollback to it.

**Security property.** Once revoked, a key or identity is refused by every reachable decision point within 60 seconds, its sessions close within the SPEC-SEC-001 section 6.1 clocks, and it has no accept period or rollback path.

**Implementation.** A containment path with no overlap and no rollback, driven by a tightening register release and a revocation broadcast.

1. **Declare.** The incident lead opens a containment incident naming the key, credential or profile.
2. **Revoke.** An emergency-path release sets the key to `revoked` (one signer, immediate). A revocation event is broadcast in parallel; reachable decision points add the identity or key to their deny-list within 60 seconds; disconnected ones remain bound by credential expiry and configuration-staleness limits.
3. **Cut sessions.** Connections authenticated by the revoked identity are drained within 5 minutes; sessions and streaming subscriptions using it close within 1 minute; resumption ticket keys rotate; decision caches flush.
4. **Re-issue.** A new key is generated and moved straight to `active` once verifiers report it; there is no accept period for the old key.
5. **Historical records.** Records signed before the compromise are verified only through P20 timestamps and evidence renewal; anything signed after the earliest possible compromise time is treated as unverified until re-established.
6. **Isolated recovery.** Any operation that must still touch the compromised material (for example, decrypting archives) runs under an emergency exception in an isolated environment, at most 7 days.

```python
def contain(key_id: str, incident: str, earliest_compromise: datetime) -> None:
    register.emergency_release(revoke_keys=[key_id], reason=incident)       # one of the four permitted ops
    bus.publish("revocation", {"key": key_id, "incident": incident})       # deny-lists, sessions, caches
    for dep in impact.dependants(key_id):
        rotation.emergency(dep, incident)                                    # no overlap with the old key
    evidence.mark_unverified_after(key_id, earliest_compromise)
```

**Assumptions.** The revocation broadcast reaches every reachable decision point. Disconnected decision points honour credential expiry and configuration-staleness limits. The emergency signer can publish only the four restrictive operations (P8).

**Limitations.** Disconnected enforcement points rely on credential expiry and staleness limits; stronger guarantees under partition need lease or freshness mechanisms. Recovery after compromise of a root of trust needs a separately designed trust-recovery procedure.

**Conformance.** Platform: emergency revocation of a compromised key end to end; revoked identity on an established session; emergency signer publishes anything other than the four restrictive operations.

## P18 Outbound machine credentials and request signing

**Problem.** Calls to exchanges, banks and custodians use long-lived API secrets and unsigned requests that can be replayed or altered.

**Security property.** A provider credential is usable only by its owning workload, through the port, for its own permission set; where the provider supports signing, requests cannot be altered, or replayed outside the provider's window.

**Implementation.** Scoped credentials held in the key store, used only through the port, with signed canonical requests where the provider supports them.

```python
def call_provider(p: Provider, method: str, path: str, body: bytes) -> Response:
    ts, nonce = now_iso(), new_nonce()
    canonical = canonical_request(method, path, p.signed_headers, body, ts, nonce)   # provider's rules
    sig = crypto.sign(f"provider.{p.name}", canonical)   # REQ-SIG profile; key never leaves the key store
    return http.request(method, p.base + path, body=body, mtls=p.client_identity,
                        headers=p.signature_headers(sig, ts, nonce))
```

**Implementation rules.** One credential per provider, environment and permission set (read, trade, transfer separated where supported); rotation within the SPEC-SEC-002 lifetimes; mutual TLS where offered; provider-defined schemes recorded as REQ-SIG-1 per integration in the project declaration; responses verified where the provider signs them; timestamps and nonces within the provider's replay window.

**Assumptions.** The provider supports scoped credentials and, where used, request signing; where it does not, the gap is recorded per integration in the project declaration.

**Limitations.** Protection is bounded by the provider's own scheme: a provider without scoped credentials or request signing leaves a residual that the project records and accepts.

**Conformance.** No dedicated test in this release. A test (credential used outside its permission set; signed request altered or replayed outside the provider's window) is proposed for the next minor release.

## P19 Audit buffering and integrity

**Problem.** Evidence lost during an outage, reordered or edited afterwards cannot support an investigation.

**Security property.** An operation that requires mandatory audit evidence does not proceed unless that evidence is durably recorded, and missing or modified records from an uncompromised source are detectable.

**Implementation.** Per-source sequencing, hash chaining and batch signing at source, bounded durable buffering, and a block-not-drop rule.

```python
def emit(event: dict) -> None:
    rec = {**event, "source": ME, "seq": seq.next(), "time": trusted_clock.now(),
           "prev": chain.head()}
    rec["hash"] = sha384(canonical_json(rec))
    if not buffer.append(rec):                    # bounded, durable local buffer
        guard.refuse_state_changes("audit buffer full")
        alert("audit buffer full")
        raise AuditUnavailable()                  # the caller sees the failure
    chain.advance(rec["hash"])

def flush() -> None:
    batch = buffer.take(max_records=1000)
    signed = crypto.sign("audit.batch", canonical_json({"source": ME, "records": [r["hash"] for r in batch]}))
    audit_store.write(batch, signed)              # store administered separately
    buffer.commit(batch)
```

**Implementation rules.** Operations requiring mandatory audit evidence do not proceed when that evidence cannot be durably recorded. Where practical, an internal state change and its audit record share one transactional boundary; for irreversible external operations the project decides whether pre-execution journalling, an outbox or another mechanism is needed. The audit store detects sequence gaps; clock drift beyond 1 second alarms; buffer size is set from measured peak volume.

**Assumptions.** The audit store is independent of the sources it records. Clocks are within 1 second. The buffer is sized from measured peak volume.

**Limitations.** The pattern does not establish the completeness of events generated by a compromised source, and hash chaining does not independently detect truncation of a compromised source's most recent records. For irreversible external operations, the project chooses the journalling mechanism.

**Conformance.** Service: audit buffer full during a state-changing operation. Platform: audit plane failure.

## P20 Recovery fencing and long-term evidence

**Problem.** After failover or restore, an old primary can keep writing (split brain), restored state can replay old decisions, and signatures on long-lived records weaken as algorithms age.

**Security property.** After failover or restore, an obsolete writer cannot modify any resource that enforces the current epoch; restored state drives no consequential operation before reconciliation passes; and named long-lived records stay verifiable after their signing profile weakens.

**Implementation.** Fencing tokens on every authoritative write, restore gates, and timestamped evidence renewed before its profile weakens.

```python
def write_authoritative(store, record, epoch: int):
    # The resource receiving the write checks the epoch, atomically with the write
    with store.transaction():
        store.require_active_epoch(epoch)        # fails if a newer epoch is active at this resource
        store.write(record)

def promote(resource, new_epoch: int):
    resource.activate_epoch(new_epoch)           # established at the resource before the new service resumes

def timestamp_record(record_hash: bytes) -> Evidence:
    token = tsa.timestamp(record_hash, purpose="evidence.timestamp")   # EVID profile
    anchor.publish(record_hash, token)                                   # independent anchoring
    return Evidence(record_hash, [token])

def renew(evidence: Evidence) -> Evidence:
    token = tsa.timestamp(sha384(evidence.serialise()), purpose="evidence.timestamp")
    return evidence.append(token)                # under a newer profile, before the current one weakens
```

The epoch check and write are atomic relative to changes of the active epoch. Promotion establishes the new epoch at the authoritative resource before the replacement service resumes execution.

**Implementation rules.** After any restore, consequential operations stay paused until reconciliation passes (SPEC-SEC-003 section 12). Evidence is renewed at least every 2 years on Amber EVID profiles and on any downgrade of the profile in use. Projects name which records need long-term evidence.

**Assumptions.** Each authoritative resource checks the epoch atomically with the write. Promotion establishes the new epoch at the resource before the replacement resumes. Timestamps come from an authority under an EVID profile.

**Limitations.** Fencing does not establish exclusive execution authority over resources outside the fencing mechanism; external providers may not support fencing, and project architectures account for this.

**Conformance.** Platform: write with an obsolete epoch after promotion; poisoned backup restored.

## P21 Verifiable approvals

**Problem.** Maker-checker enforced by the service that performs an operation is only as strong as that service. If the service or its database is compromised, an approval can be fabricated, replayed onto a different instruction, or skipped, and the record will still look approved.

**Security property.** A high-consequence operation proceeds only with an approval that a distinct, currently authorised person signed for exactly that instruction, within its validity, as checked by a verifier that does not trust the performing service. Where the authoritative store itself checks the verifier's grant, an operation without one is refused; where it does not, the operation is detected at reconciliation.

**Implementation.** The approver signs a canonical approval statement with a key held in their own authenticator. A verifier, deployed as a separate workload with its own approver registry, checks the signature, the approver's authority and the binding to the instruction, then issues a short-lived, single-use grant. The performing service presents the grant with the operation and records it with the effect.

**Approval statement** (canonicalised by the SDK; signed under purpose `approval.sign`, profile class APPR-SIG):

```plain
approval_id, operation_id, instruction_hash, material_fields,
requester, approver, approver_key_id, issued_at, expires_at, policy_version
```

```python
# Approver's client: the private key never leaves the authenticator
statement = sdk.approval_statement(instruction, approver=me, ttl=timedelta(hours=24))
signature = authenticator.sign(statement, purpose="approval.sign")   # user verification each time

# Approval verifier: separate workload and registry; never part of the performing service
def grant(instruction, approval):
    stmt = Statement.parse(crypto.verify(purpose="approval.sign", key_id=approval.key_id,
                                         data=approval.statement, sig=approval.signature))
    entry = registry.approver(stmt.approver, at=stmt.issued_at)     # key active, not revoked
    if (entry is None or entry.key_id != approval.key_id
            or not entry.may_approve(stmt.operation_id)
            or stmt.approver == stmt.requester or stmt.approver in instruction.subjects
            or stmt.instruction_hash != sdk.hash(instruction.material_fields)
            or clock.now() >= stmt.expires_at):
        raise Denied("approval")
    return tokens.issue(purpose="approval.grant", audience=instruction.resource,
                        claims={"approval_id": stmt.approval_id,
                                "instruction_hash": stmt.instruction_hash},
                        ttl=timedelta(minutes=5))

# Performing service
def execute(instruction, approval):
    g = verifier.grant(instruction, approval)
    with store.transaction() as tx:
        tx.consume_grant(g)        # unique on approval_id; checked by the store where it can
        apply(instruction, tx)
        audit.emit(op=instruction.operation_id, grant=g, tx=tx)
```

**Implementation rules.**

- The approval key is held in an authenticator that requires user verification for every signature, is registered to one natural person, and is never exported.
- The approver registry (who may approve which operations, with which key) is not data of any performing service, and it is not policy-bundle data: a policy change cannot add an approver. Changes to it are themselves high-consequence operations approved under this pattern. The verifier is a separate workload; a policy decision point may call it but does not replace it.
- The approver's client renders the material fields from the statement it signs, not from a summary supplied by the performing service.
- Any material amendment changes the instruction hash and so invalidates the approval. Grants are single-use and recorded in the same transaction as the effect.
- Leaver and role-change events revoke the approver's key and registry entry through the ordinary revocation path.
- Reconciliation compares the verifier's grant log with the audit record of executed high-consequence operations at a stated interval; any execution without a matching grant is an incident.

**Assumptions.** The approver's authenticator and client are not compromised and display the material fields faithfully. The verifier and its registry run under a workload identity and store separate from every performing service. Clocks are within 30 seconds. The reconciliation job reads audit evidence protected under P19.

**Limitations.** Collusion between requester and approver is not prevented, and neither is an approver who signs without reading. Compromise of both the verifier and the performing service defeats the pattern. Where the store cannot check grants, a compromised performing service can still act without one; this is detected at reconciliation, not prevented. A compromised client can show one instruction and sign another unless the authenticator itself displays the material fields; where it cannot, that residual is recorded by the project.

**Conformance.** Service: approval by the requester or the subject; approval reused on an amended instruction; expired approval; second use of a grant. Platform: high-consequence change written without a verifier grant (simulated compromise of the performing service).

## Limitations not specific to one pattern

Limitations that belong to one pattern are stated under that pattern. Those below concern register parameters or apply to every pattern. They are open implementation considerations, not defects; a limitation is not thereby an accepted production risk, and projects assess each where it applies.

| Patterns | Consideration |
| --- | --- |
| Register ENV and MAC profiles | Usage and message-size parameters are completed when implementations and workloads are known (REG-CRY-001 D8). |
| Register PASETO profiles | Independent construction assurance remains to be documented (D9). |
| Register protection levels | Provider capability, latency and throughput are evaluated before production (D10). |
| General | Anti-rollback depends on the integrity of the persistent state against which versions are compared. |

Each pattern states its security property, assumptions and limitations; the conformance tests below check those assumptions in the deployed environment. Where a pattern has no dedicated test yet, it says so.

## Conformance tests and changelog

Conformance runs in two suites: service tests on every build gate releases; platform tests in staging gate register and control-plane changes and are reported quarterly.

| Suite | Test | Passes when |
| --- | --- | --- |
| Service | Workload fabricates or widens delegated privileges | Rejected |
| Service | Wrong tenant, resource, issuer, audience or stale context | Rejected |
| Service | Context replayed for a different request | Rejected |
| Service | Altered policy bytes under a valid signature; older bundle after restart | Rejected |
| Service | Ciphertext moved to another record, tenant, field or version; malformed envelope | Decryption fails with one generic error |
| Service | Duplicate event, changed routing key, unauthorised producer | No effect; quarantined where invalid |
| Service | Expired exception in a running service | Use stops at next refresh |
| Service | Fallback profile offered on a shared listener; early-data request | Refused |
| Service | Break-glass activation by the wrong actor, with expired approval, or with recording down | Refused |
| Service | Purpose not in the declaration; direct crypto import | Build fails |
| Platform | Same context replayed across replicas for a non-idempotent operation | Rejected |
| Platform | Revoked identity on an established session | Session closed within the 6.1 clock |
| Platform | Nonce state after restore; broker redelivery | No nonce reuse; no duplicate effect |
| Platform | Emergency revocation of a compromised key end to end | Within SPEC-SEC-001 section 6.1 clocks |
| Platform | Session recorder outage during break-glass | Access revoked |
| Platform | Unverified artefact or unsupported dependency at runtime | Flagged, then evicted |
| Platform | Poisoned backup restored | Restore gate blocks consequential operations |
| Platform | Audit plane failure | State changes refused once the buffer fills; no events lost |
| Platform | Simulated advisory | Transitive, dormant and supplier dependencies located; coverage gaps reported |
| Service | Same event delivered to two consumer replicas concurrently | Exactly one committed internal effect |
| Service | Audit buffer full during a state-changing operation | Operation fails with AuditUnavailable; no state change |
| Service | Encryption request that would exceed the key's budget | Reservation refused or a new key used; budget never exceeded |
| Service | Token for another audience, or missing required binding | Rejected |
| Platform | Write with an obsolete epoch after promotion | Rejected by the resource |
| Platform | Emergency signer publishes anything other than the four restrictive operations | Rejected by every loader |
| Service | Approval by the requester or subject; approval reused on an amended instruction; expired approval; second use of a grant | Rejected |
| Platform | High-consequence change written without a verifier grant (simulated compromise of the performing service) | Refused by the store, or flagged at reconciliation within its stated interval |

### Changelog

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 11 Dec 2026 | First baseline release: patterns P1 to P21 in the six-heading layout, with conformance tests. Consolidates the pre-release drafts used to validate the set against the PSAS-TRAD-001 pilot. |
