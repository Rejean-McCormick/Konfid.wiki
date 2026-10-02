# Frontières de sécurité

Les frontières de Konfid servent à répondre à une question concrète : **quelles informations ont réellement besoin de franchir chaque point de contrôle?**

## 1. Frontière d'identité

Google, Microsoft Entra ou un IdP souverain authentifient la personne. Konfid ne reçoit pas son mot de passe.

Ce qui traverse :

```text
issuer
subject
assurance
freshness
claims explicitement nécessaires
```

Ce qui ne doit pas traverser vers Konfid :

```text
mot de passe
credential de récupération
secret MFA
```

## 2. Frontière application → Konfid

Les applications restent propriétaires des données métier.

Pour une décision d'accès, Konfid reçoit de préférence :

```text
principal
action
resource_class
resource_ref
scope
context
```

Il n'a pas besoin du document complet lorsque ces métadonnées suffisent.

## 3. Frontière de politique

Le Policy Runtime reçoit le contexte nécessaire pour décider, pas une copie arbitraire de la base métier.

L'authentification ne remplace jamais l'autorisation.

## 4. Frontière Overwatch

Overwatch observe des événements sémantiques et produit du risque.

Il ne possède pas :

- un shell sur tous les systèmes;
- un super-token universel;
- l'autorité de modifier silencieusement une policy;
- l'autorité de déclencher directement un shutdown général.

## 5. Frontière Konfid → Orgo

Orgo reçoit le contexte nécessaire au workflow humain : incident, action proposée, scope, risque, digest/références.

Orgo ne devient pas automatiquement une copie des données protégées qui ont déclenché l'incident.

## 6. Frontière d'approbation

Orgo collecte une décision humaine, mais Konfid revalide :

- identité de l'approbateur;
- droit d'approuver;
- scope;
- request digest;
- fraîcheur;
- quorum;
- séparation requester/approver/operator;
- policy actuelle.

## 7. Frontière d'exécution

L'agent reçoit une commande bornée :

```text
operation
specific target
scope
decision ref
expiry
idempotency key
```

Il ne reçoit pas un accès administrateur général au nom de Konfid.

## 8. Frontière de preuve

La preuve d'audit est séparée de l'état opérationnel.

Le composant observé ne doit pas pouvoir modifier seul à la fois :

- l'action;
- la décision;
- son receipt;
- toute la preuve historique.

## 9. Frontière tenant

Chaque principal, grant, ressource et décision est lié à un tenant/scope validé.

Un `tenant_id` envoyé par le client n'est pas à lui seul une preuve d'autorité.

Les tests cross-tenant font partie des invariants obligatoires.

## 10. Frontière télémétrie / audit

La télémétrie analytique n'est pas l'audit faisant autorité.

- la télémétrie sert à détecter;
- l'audit sert à prouver;
- les deux peuvent avoir des stores, accès et rétentions différentes.

Cela évite de créer un immense event lake contenant inutilement toute l'activité sensible.

## 11. Frontière forensique

Une collecte enrichie est possible uniquement dans un mode explicitement gouverné :

```text
scope
raison
autorité
durée
classification
purge
```

Le forensic n'est pas le mode par défaut.

## 12. Frontière de défaillance

Les fonctions vitales conservent des ressources séparées des fonctions analytiques.

Priorité :

```text
P0 revoke / deny / isolate
P1 authorization
P2 security event ingestion
P3 analytics / reporting
```

Une surcharge P3 ne doit pas rendre P0 indisponible.
