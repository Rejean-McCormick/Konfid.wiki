# Security Boundaries

## Enforcement, approval and audit are distinct decisions

IdPs authenticate humans; applications own sessions and business data; Konfid maps principals and grants. In production mode the kOA Governance Policy Runtime is the policy authority, while the application PEP enforces the decision on its own data. An `ALLOW` is not a new session or durable unrestricted grant; a policy failure must not fall back to the development engine.

Overwatch supplies risk signals only. Response selects minimal containment; Orgo coordinates human approval but Konfid checks approver identity, role, scope, digest and quorum independently. Persist approval and response commands before network delivery; use at-least-once delivery, idempotency, receipts and reconciliation. Local chained audit records commit with local state and export asynchronously to the authoritative Audit Broker. Backlog is an operational security signal.

The production transport/schema decision in Branch 08 remains open; the presence of adapters and tests does not certify deployment. See [Policy Runtime Bridge](Policy-Runtime-Bridge).

### Snapshot code landmarks (static review)

- `src/konfid/services/access.py` — `create_resource_class`, `create_grant`, `create_delegation`, `evaluate_access`
- `src/konfid/services/approval.py` — `upsert_policy`, `get_policy`, `create_request`, `approver_eligible`
- `src/konfid/services/response.py` — `propose`, `authorize_after_approval`, `dispatch`, `reconcile`
- `src/konfid/services/audit_export.py` — `export_pending`
- `src/konfid/adapters/policy.py` — `PolicyEngine`, `LocalPolicyEngine`, `KoaPolicyEngine`, `get_policy_engine`
- `tests/test_branch08_koa_policy_bridge.py` — `test_native_governance_policy_response_is_not_misread_as_an_access_allow`, `test_konfid_requires_short_lived_policy_allow_after_any_future_adapter`
- `tests/test_production_invariants.py` — `test_audit_chain_detects_tampering`, `test_mutation_and_local_audit_can_rollback_together`, `test_outbox_dead_letters_after_max_attempts`, `test_approver_role_must_cover_request_scope`

Owner documentation: `docs/ARCHITECTURE.md`, `docs/INTEGRATIONS.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Documented candidate API; no production assurance or proof of the unresolved policy-runtime bridge.

**Snapshot references:** `openapi.json`.


> **December 7, 2026 update:** Konfid 0.3.0 remains a production candidate. Branch 08 identifies an unresolved production transport/schema decision between Konfid and kOA policy runtime. See [Policy Runtime Bridge](Policy-Runtime-Bridge). Dated evidence below retains its original scope.

## October 27, 2026 — source-verified update

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**The 0.3.0 implementation is a production candidate, not a security-certified deployment; security claims must distinguish code controls from operational guarantees.**


Konfid's boundaries are designed to answer a concrete question: **what information actually needs to cross each control point?**

## 1. Identity boundary

Google, Microsoft Entra, or a sovereign IdP authenticates the person. Konfid does not receive the person's password.

What crosses:

```text
issuer
subject
assurance
freshness
explicitly required claims
```

What must not cross into Konfid:

```text
password
recovery credential
MFA secret
```

## 2. Application → Konfid boundary

Applications remain the owners of business data.

For an access decision, Konfid preferably receives:

```text
principal
action
resource_class
resource_ref
scope
context
```

It does not need the full document when this metadata is sufficient.

## 3. Policy boundary

The Policy Runtime receives the context required to decide, not an arbitrary copy of the business database.

Authentication never replaces authorization.

## 4. Overwatch boundary

Overwatch observes semantic events and produces risk information.

It does not have:

- a shell on every system;
- a universal super-token;
- authority to silently modify a policy;
- authority to directly trigger a global shutdown.

## 5. Konfid → Orgo boundary

Orgo receives the context required for the human workflow: incident, proposed action, scope, risk, digest/references.

Orgo does not automatically become a copy of the protected data that triggered the incident.

## 6. Approval boundary

Orgo collects a human decision, but Konfid revalidates:

- approver identity;
- right to approve;
- scope;
- request digest;
- freshness;
- quorum;
- requester/approver/operator separation;
- current policy.

## 7. Execution boundary

The agent receives a bounded command:

```text
operation
specific target
scope
decision ref
expiry
idempotency key
```

It does not receive general administrator access on behalf of Konfid.

## 8. Evidence boundary

Audit evidence is separated from operational state.

The observed component must not be able to modify, on its own, all of the following:

- the action;
- the decision;
- its receipt;
- the entire historical evidence trail.

## 9. Tenant boundary

Each principal, grant, resource, and decision is bound to a validated tenant/scope.

A client-provided `tenant_id` is not, by itself, proof of authority.

Cross-tenant tests are part of the mandatory invariants.

## 10. Telemetry / audit boundary

Analytical telemetry is not the authoritative audit trail.

- telemetry is used to detect;
- audit is used to prove;
- the two may have different stores, access controls, and retention periods.

This avoids creating a huge event lake that unnecessarily contains all sensitive activity.

## 11. Forensic boundary

Enriched collection is possible only in an explicitly governed mode:

```text
scope
reason
authority
duration
classification
purge
```

Forensics is not the default mode.

## 12. Failure boundary

Vital functions retain resources separate from analytical functions.

Priority:

```text
P0 revoke / deny / isolate
P1 authorization
P2 security event ingestion
P3 analytics / reporting
```

A P3 overload must not make P0 unavailable.
