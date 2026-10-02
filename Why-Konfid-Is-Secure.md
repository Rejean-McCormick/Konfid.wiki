# Pourquoi Konfid est sécurisé

## La réponse simple

**Parce que la sécurité n'est pas confiée à un seul composant et parce que les données sensibles ne sont pas centralisées inutilement.**

Konfid combine :

- Zero Trust;
- moindre privilège;
- permissions par scope;
- authentification forte;
- séparation des responsabilités;
- containment progressif;
- approbations multi-humaines pour les opérations critiques;
- commandes privilégiées bornées;
- audit indépendant;
- minimisation des données;
- fonctionnement fail-closed pour les chemins critiques.

## 1. Konfid ne devient pas un coffre contenant toutes les données

Konfid est un plan de contrôle. Les applications restent propriétaires de leurs données.

```text
Konnaxion : dossier métier
        │
        └─> Konfid : "P123 demande READ sur HR.RECORD dans ABC"

Orgo : case / workflow
        │
        └─> Konfid : "P450 a approuvé APR-33"
```

Cette architecture évite de concentrer inutilement le contenu brut dans un nouveau système central.

## 2. Être connecté ne donne pas automatiquement des droits

L'authentification répond à : **qui es-tu?**

L'autorisation répond ensuite à : **que peux-tu faire, sur quoi, ici et maintenant?**

Une connexion Google valide n'accorde donc pas à elle seule un droit d'export, de changement de policy ou de shutdown.

## 3. L'email n'est pas utilisé comme identité de sécurité

Konfid préfère un identifiant stable comme :

```text
issuer + subject
```

Un changement d'adresse, une adresse partagée ou une role mailbox ne transforme pas silencieusement une identité en une autre.

## 4. Les permissions sont bornées

Les permissions peuvent dépendre de :

- principal;
- action;
- resource class;
- tenant;
- organisation;
- projet;
- rôle;
- délégation;
- assurance de la session;
- risque courant;
- volume demandé;
- durée.

Un droit `READ` n'implique pas automatiquement `EXPORT`, et l'accès à une organisation n'implique pas celui à une autre.

## 5. L'application propriétaire garde un contrôle local

Une décision centrale `ALLOW` n'est pas nécessairement la fin du contrôle.

```text
accès final = Konfid autorise
              ET application locale autorise
```

Cette double validation limite le blast radius d'une erreur ou d'une compromission centrale.

## 6. Overwatch ne possède pas de bouton root

Overwatch produit des `RiskSignal`.

Il ne possède pas directement l'autorité pour exécuter une opération destructive.

```text
signal
  ↓
policy
  ↓
response decision
  ↓
approval si nécessaire
  ↓
enforcement borné
```

Un faux positif ne devient donc pas automatiquement un shutdown.

## 7. Le containment est progressif

```text
observe
→ step-up authentication
→ rate limit
→ revoke session
→ suspend grant
→ suspend account
→ isolate service
→ freeze tenant
→ emergency shutdown
```

Konfid privilégie la réponse la plus petite capable de contenir le risque.

## 8. Les actions critiques ont plusieurs verrous

Selon la policy, une opération peut exiger :

- passkey/MFA récent;
- plusieurs approbateurs;
- humains distincts;
- requester ≠ approver;
- justification;
- expiration;
- scope exact;
- revalidation juste avant exécution;
- receipt final;
- audit.

## 9. Les agents privilégiés sont limités

Un agent n'expose pas un shell arbitraire comme capacité normale.

Il accepte une petite allowlist d'opérations comme :

- révoquer une session;
- suspendre un grant;
- isoler un service;
- appliquer un état de sécurité connu.

Chaque commande est liée à une target, un scope, une décision et une expiration.

## 10. La preuve est séparée de l'action

Le système qui exécute une action ne devrait pas être seul maître de l'historique de cette action.

Les événements critiques sont donc transmis à une autorité d'audit distincte avec les informations nécessaires pour reconstruire la décision sans recopier tout le contenu métier.

## 11. La résilience est traitée comme une propriété de sécurité

Konfid prévoit :

- idempotence;
- transactional outbox;
- leases/fencing pour les workers;
- retries bornés;
- dead-letter;
- circuit breakers;
- bulkheads;
- receipts;
- reconciliation;
- modes dégradés explicites.

Une surcharge analytique ne doit pas supprimer la capacité de refuser ou révoquer un accès critique.

## Invariant central

> **Aucun composant ne doit pouvoir authentifier, autoriser, approuver, exécuter et effacer la preuve d'une action critique à lui seul.**

C'est cette séparation — combinée à la minimisation des données — qui constitue la principale défense architecturale de Konfid.
