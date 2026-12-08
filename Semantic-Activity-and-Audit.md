# Semantic Activity, Minimization, and Audit

Konfid tracks **security-relevant actions** rather than systematically copying application content.

## Semantic event

```text
actor=P123
service=konnaxion
action=employee.export
resource_class=HR_RECORD_SET
scope=organisation-ABC
decision=DENY
policy=POL-17
correlation=C-8821
```

This event explains what happened without including the HR record itself.

## Why this matters for privacy

Traditional technical logs may accidentally contain:

- full payloads;
- sensitive query strings;
- tokens;
- serialized objects;
- messages;
- form data.

Konfid prefers an explicit schema that permits only the fields required for security.

This reduces the likelihood that the audit system becomes a second copy of sensitive data.

## What must be auditable

Examples:

- identity binding or revocation;
- role/grant change;
- delegation;
- decision on a protected operation;
- export;
- privileged action;
- policy change;
- detector change;
- break-glass;
- approval;
- containment;
- final receipt.

## What must not be copied by default

- full document content;
- email body;
- medical record;
- password;
- bearer token;
- secrets;
- keystrokes;
- data with no security purpose.

## Claim Check for sensitive evidence

When content is required for an investigation, it can remain in a protected store:

```text
Evidence Store
  evidence/9282
       │
       ├─ access policy
       ├─ retention
       └─ digest
             │
             ▼
Audit Event
  evidence_ref=...
  digest=...
```

The log can therefore establish provenance and integrity without copying the evidence.

## Correlation without centralizing content

```text
Login              C-8821
Access request      C-8821
Policy decision     C-8821
Approval            C-8821
Response command    C-8821
Receipt             C-8821
```

The same `correlation_id` makes it possible to reconstruct the history of an action without moving the same sensitive content from one system to another.

## Audit ≠ surveillance

The objective is:

> **to explain and prove sensitive decisions using the minimum collection necessary.**

It is not:

> recording all user behavior simply because it is technically possible.

## Audit ≠ telemetry

Detection telemetry may be high-volume, aggregated, and retained for a short period.

Audit evidence is smaller, controlled, and designed for accountability.

This separation protects both performance and privacy.

## Référence propriétaire — snapshot du 7 décembre 2026

Authorization contract; audit is not a grant of permission.

### Contrat pour Katalyst

`POST /v1/access/seal-authorizations` reçoit le corps fermé décrit dans OpenAPI (`../openapi.json`). Voir l’exemple de requête (`../examples/seal-authorization.json`). La politique reçoit l’organisation et le projet, l’artefact, la révision, l’engagement et le manifeste. Une autorisation avec obligations non prises en charge est bloquée.

Pour une autorisation, le JWT EdDSA porte le type et le profil `konfid.seal-authorization/1`. Vérifier la clé approuvée pour le `kid`, l’émetteur, l’audience (le service Katalyst), l’expiration, le principal, l’action, l’environnement, le tenant et l’opération. Recalculer `request_digest` sur le corps normalisé, avec `manifest_digest: null` si le champ est omis. Utiliser un JSON compact UTF-8, aux clés triées, sans échappement ASCII des caractères Unicode. Préfixer le SHA-256 hexadécimal par `sha256:`. Les champs `decision_id` et `policy` lient la décision et sa politique.

Katalyst conserve l’identifiant d’opération et applique l’effet une seule fois. Konfid revalide l’identité et la politique avant de récupérer une preuve existante. Une demande modifiée pour une opération ayant reçu une preuve provoque un conflit. Après expiration, vérifier l’issue locale avant de demander une nouvelle confirmation. Les refus ne contiennent aucune preuve.

L’audit enregistre la décision et l’empreinte de la demande. La table d’idempotence conserve les preuves, y compris après échéance pour détecter la réutilisation d’un identifiant. Restreindre l’accès à cette table et à ses sauvegardes. Définir sa rétention avant généralisation.

### Qualification

Le premier pilote externe reste à exécuter avec l’IdP, kOA, les clés et le consommateur retenus. Il doit exercer un vrai retrait de droit projet, une séparation des tenants, un changement de clé et une réponse perdue. La capture Stockage et le profil IK restent distincts.

Source du dépôt : `docs/SEAL_AUTHORIZATION.fr.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
