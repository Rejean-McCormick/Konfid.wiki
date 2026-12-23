# Policy Runtime Bridge

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Konfid provides identity bindings, scoped authorization, risk detection and auditable containment/approval. Other domain systems retain their own data. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**December 7, 2026 snapshot review.** Konfid 0.3.0 remains a production candidate. Branch 08 identifies an unresolved production transport/schema decision between Konfid and kOA policy runtime.

## Observed contract mismatch
Konfid `KoaPolicyEngine` calls `POST /v1/evaluate` with `kind=access/control/response`. Positive access requires a timezone-aware `valid_until` strictly within 60 seconds, plus decision/policy/reasons/obligations. Invalid, stale or unavailable decisions are blocked; production does not fall back to development policy.

The kOA native `IFACE-GOV-POL-001` typed `evaluate_decision` accepts `PolicyEvaluationRequest` with registered classes and closed context, returning a `PolicyEvaluationResponse`/`DecisionReceipt`. These wire shapes are not interchangeable; an HTTP route or TTL cannot be assumed.

## Remaining production gates
The owners must choose transport, exact schema/version, identity/scope mapping, authoritative expiry, receipt/obligation handling and deny-on-error behavior. The product PEP enforces final effects. The local tests `tests/test_branch08_koa_policy_bridge.py` and `tests/test_tandem_koa_allow_ttl.py` cover fail-closed envelope and TTL behavior, not live inter-system policy decisions. No security certification or deployment authorization follows.

## Repository evidence

- `docs/BRANCH08_POLICY_BRIDGE.md`
- `src/konfid/adapters/policy.py`
- `README.md`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
