# Standards et assurance de sécurité

## Réponse courte

Konfid est conçu pour s'aligner sur les **standards et pratiques de sécurité actuels** applicables à une architecture d'identité, d'autorisation et de contrôle distribuée.

Les principales références sont :

- **NIST SP 800-207 — Zero Trust Architecture**;
- **NIST Cybersecurity Framework 2.0**;
- **IETF RFC 9700 / BCP 240 — Best Current Practice for OAuth 2.0 Security**;
- **OpenID Connect** pour l'identité fédérée;
- **OWASP ASVS 5.0** pour la vérification de sécurité applicative;
- **CIS Critical Security Controls v8.1**;
- pratiques modernes de least privilege, defense in depth, séparation des responsabilités, expiration, rotation, révocation, idempotence, audit et supply-chain security.

## Important : alignement n'est pas certification

Un logiciel ne devient pas automatiquement « certifié NIST », « certifié OWASP » ou « conforme CIS » simplement parce que son architecture applique leurs principes.

L'assurance complète dépend aussi :

- du déploiement réel;
- de la configuration TLS/PKI/KMS;
- de la gestion des secrets;
- des policies réellement activées;
- des contrôles réseau;
- des opérations et procédures;
- des tests de charge et de panne;
- de la réponse aux incidents;
- d'un audit indépendant lorsque requis.

Konfid est conçu pour faciliter cette assurance et produire les preuves nécessaires, mais ne transforme pas une configuration non vérifiée en certification.

## Correspondance avec les principes modernes

### Zero Trust

Aucune confiance implicite n'est accordée uniquement parce qu'un appel provient du réseau interne ou d'un service connu.

Chaque action importante repose sur :

- identité du service appelant;
- identité de l'acteur humain si applicable;
- action;
- ressource;
- scope;
- contexte;
- policy;
- état de risque.

### OAuth/OIDC modernes

L'identité fédérée est séparée de l'autorisation applicative. Les identifiants stables comme `issuer + subject` sont préférés à l'email.

Les tokens utilisateurs ne sont pas réutilisés comme credentials génériques service-to-service.

### Least privilege

Les accès sont bornés par rôle, action, ressource, scope, durée et contexte.

Les opérations privilégiées sont typées et allowlistées plutôt que d'exposer une administration distante générale.

### Defense in depth

Une action critique peut rencontrer plusieurs contrôles successifs :

```text
IdP
 ↓
Identity & Trust
 ↓
workload identity
 ↓
Konfid policy
 ↓
application local policy
 ↓
approval / step-up
 ↓
privileged agent allowlist
 ↓
receipt
 ↓
audit indépendant
```

### Accountability

Les décisions critiques produisent des reason codes, références de policy, correlation IDs, receipts et événements d'audit minimisés.

### Resilience

Konfid conçoit explicitement pour :

- retries;
- doublons;
- délais réseau;
- panne d'Orgo;
- surcharge de télémétrie;
- perte temporaire d'un upstream;
- reconciliation;
- déploiement canary;
- rollback.

## Références publiques

- NIST SP 800-207 — https://doi.org/10.6028/NIST.SP.800-207
- NIST CSF 2.0 — https://doi.org/10.6028/NIST.CSWP.29
- IETF RFC 9700 — https://www.rfc-editor.org/rfc/rfc9700.html
- OWASP ASVS — https://owasp.org/www-project-application-security-verification-standard/
- CIS Controls v8.1 — https://www.cisecurity.org/controls

## Ce qu'il faut demander avant un déploiement sensible

Pour répondre professionnellement à « est-ce sécurisé? », il faut pouvoir montrer :

1. quels contrôles sont implémentés;
2. quels tests sont automatisés;
3. quelles dépendances sont qualifiées;
4. quels secrets/keys sont utilisés en production;
5. comment les tenants sont isolés;
6. comment les données sont minimisées;
7. comment les actions privilégiées sont autorisées;
8. comment l'audit est protégé;
9. comment les backups/restores sont testés;
10. quel pentest ou audit indépendant a été effectué.

La bonne affirmation est donc :

> **Konfid est conçu selon les standards et pratiques actuels, avec une architecture qui réduit l'exposition des données par construction. La sécurité d'un déploiement donné doit ensuite être vérifiée par ses contrôles opérationnels et ses tests.**
