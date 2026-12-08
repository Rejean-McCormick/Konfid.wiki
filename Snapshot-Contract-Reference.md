# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Documented candidate API; no production assurance or proof of the unresolved policy-runtime bridge.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Security-Boundaries) · [Home](Home)

## `openapi.json`

SHA-256: `9a08a722a32c5d39d7440982eadfe93442b6b38e252a19d3bef4a342bdcd1bd7`

OpenAPI `3.1.0` — Konfid; version `0.3.0`. Routes below are declarations, not live checks.

| Method | Path | Operation / summary | Declared response codes |
|---|---|---|---|
| POST | `/v1/access/evaluate` | evaluate_access_v1_access_evaluate_post | 200, 422 |
| POST | `/v1/access/seal-authorizations` | authorize_seal_v1_access_seal_authorizations_post | 200, 422 |
| POST | `/v1/account/bindings` | create_account_binding_v1_account_bindings_post | 200, 422 |
| DELETE | `/v1/account/bindings/{binding_id}` | revoke_account_binding_v1_account_bindings__binding_id__delete | 200, 422 |
| POST | `/v1/admin/tenants/{tenant}/bootstrap` | bootstrap_v1_admin_tenants__tenant__bootstrap_post | 200, 422 |
| POST | `/v1/approval/policies` | create_approval_policy_v1_approval_policies_post | 200, 422 |
| GET | `/v1/approval/policies` | list_approval_policies_v1_approval_policies_get | 200, 422 |
| POST | `/v1/approvals/receipts` | submit_approval_v1_approvals_receipts_post | 200, 422 |
| GET | `/v1/approvals/{rid}` | get_approval_v1_approvals__rid__get | 200, 422 |
| GET | `/v1/audit` | list_audit_v1_audit_get | 200, 422 |
| GET | `/v1/audit/verify` | verify_audit_v1_audit_verify_get | 200, 422 |
| POST | `/v1/contacts` | create_contact_v1_contacts_post | 200, 422 |
| DELETE | `/v1/contacts/{contact_id}` | revoke_contact_v1_contacts__contact_id__delete | 200, 422 |
| POST | `/v1/delegations` | create_delegation_v1_delegations_post | 200, 422 |
| GET | `/v1/delegations` | list_delegations_v1_delegations_get | 200, 422 |
| DELETE | `/v1/delegations/{delegation_id}` | revoke_delegation_v1_delegations__delegation_id__delete | 200, 422 |
| POST | `/v1/detectors` | create_detector_v1_detectors_post | 200, 422 |
| GET | `/v1/detectors` | list_detectors_v1_detectors_get | 200, 422 |
| POST | `/v1/detectors/{definition_id}/qualification` | qualify_detector_v1_detectors__definition_id__qualification_post | 200, 422 |
| POST | `/v1/detectors/{definition_id}/state/{new_state}` | transition_detector_v1_detectors__definition_id__state__new_state__post | 200, 422 |
| POST | `/v1/grants` | create_grant_v1_grants_post | 200, 422 |
| GET | `/v1/grants` | list_grants_v1_grants_get | 200, 422 |
| DELETE | `/v1/grants/{gid}` | revoke_grant_v1_grants__gid__delete | 200, 422 |
| GET | `/v1/health` | health_v1_health_get | 200 |
| POST | `/v1/identity/bindings` | create_identity_binding_v1_identity_bindings_post | 200, 422 |
| DELETE | `/v1/identity/bindings/{binding_id}` | revoke_identity_binding_v1_identity_bindings__binding_id__delete | 200, 422 |
| POST | `/v1/identity/resolve` | resolve_identity_v1_identity_resolve_post | 200, 422 |
| GET | `/v1/outbox/dead-letter` | list_dead_letter_v1_outbox_dead_letter_get | 200, 422 |
| POST | `/v1/outbox/{event_id}/requeue` | requeue_dead_letter_v1_outbox__event_id__requeue_post | 200, 422 |
| POST | `/v1/principals` | create_principal_v1_principals_post | 200, 422 |
| GET | `/v1/principals/{pid}` | get_principal_v1_principals__pid__get | 200, 422 |
| PUT | `/v1/principals/{pid}/status` | update_principal_status_v1_principals__pid__status_put | 200, 422 |
| GET | `/v1/ready` | ready_v1_ready_get | 200 |
| POST | `/v1/resources` | create_resource_v1_resources_post | 200, 422 |
| GET | `/v1/responses` | list_responses_v1_responses_get | 200, 422 |
| POST | `/v1/responses/propose` | propose_response_v1_responses_propose_post | 200, 422 |
| GET | `/v1/responses/{aid}` | get_response_v1_responses__aid__get | 200, 422 |
| POST | `/v1/responses/{aid}/dispatch` | dispatch_response_v1_responses__aid__dispatch_post | 200, 422 |
| POST | `/v1/responses/{aid}/reconcile` | reconcile_response_v1_responses__aid__reconcile_post | 200, 422 |
| POST | `/v1/risk/signals` | create_risk_signal_v1_risk_signals_post | 200, 422 |
| GET | `/v1/risk/signals/{sid}` | get_risk_signal_v1_risk_signals__sid__get | 200, 422 |
| POST | `/v1/risk/signals/{sid}/feedback` | add_detection_feedback_v1_risk_signals__sid__feedback_post | 200, 422 |
| POST | `/v1/role-mailboxes` | create_role_mailbox_v1_role_mailboxes_post | 200, 422 |
| POST | `/v1/role-mailboxes/assignments` | create_role_mailbox_assignment_v1_role_mailboxes_assignments_post | 200, 422 |
| DELETE | `/v1/role-mailboxes/assignments/{assignment_id}` | revoke_role_mailbox_assignment_v1_role_mailboxes_assignments__assignment_id__delete | 200, 422 |
| POST | `/v1/security/events` | create_security_event_v1_security_events_post | 200, 422 |
| GET | `/v1/version` | version_v1_version_get | 200 |
