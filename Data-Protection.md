# Comment les données restent protégées

La propriété la plus importante de Konfid n'est pas seulement de contrôler **qui peut accéder à une donnée**. C'est aussi de réduire le nombre d'endroits où cette donnée doit exister.

## Principe : protéger sans absorber

Konfid fonctionne comme un **plan de contrôle**, pas comme un data lake.

Lorsqu'une application demande une autorisation, Konfid a généralement besoin de connaître :

- qui agit;
- quelle action est demandée;
- quelle classe de ressource est visée;
- dans quel tenant/scope;
- quel niveau d'assurance possède la session;
- quelles politiques s'appliquent;
- quel état de risque est connu.

Il n'a généralement **pas besoin du contenu protégé lui-même**.

## Exemple : lecture d'un dossier personnel

```text
Donnée personnelle
       │
       │ reste dans Konnaxion
       ▼
┌─────────────────┐
│    Konnaxion    │
│ dossier complet │
└────────┬────────┘
         │
         │ métadonnées de décision seulement
         ▼
┌─────────────────┐
│     Konfid      │
│ principal       │
│ action          │
│ resource class  │
│ scope           │
│ context         │
└────────┬────────┘
         │
         │ ALLOW / DENY / STEP_UP
         ▼
┌─────────────────┐
│    Konnaxion    │
│ applique local  │
└─────────────────┘
```

Cette séparation signifie qu'une compromission du Control Plane n'implique pas automatiquement une copie de tous les dossiers métier.

## Matrice : ce qui traverse et ce qui ne traverse pas

| Frontière | Ce qui peut traverser | Ce qui ne devrait pas traverser par défaut |
|---|---|---|
| Application → Konfid | principal, action, classe de ressource, scope, contexte | document complet, dossier complet, corps de message |
| IdP → application / Identity & Trust | subject stable, claims nécessaires, assurance | mot de passe utilisateur vers Konfid |
| Konfid → Policy Runtime | contexte d'autorisation minimal | contenu métier arbitraire |
| Konfid → Orgo | incident, action proposée, scope, résumé/digest | base applicative complète |
| Overwatch → Response | RiskSignal, reasons, références | accès root, credential d'enforcement |
| Konfid → Agent | commande typée, target, scope, expiry, decision ref | shell libre, secret global universel |
| Application → Audit | événement sémantique, refs, digest | payload complet sauf nécessité explicite |

## Les métadonnées restent protégées

Même les métadonnées minimales peuvent être sensibles. Konfid les traite donc comme des données protégées :

- scopes d'accès;
- rôles;
- historique de décisions;
- risk signals;
- identité du principal;
- approbations;
- références d'incident.

Elles sont elles-mêmes soumises à :

- isolation par tenant;
- contrôle d'accès;
- rétention définie;
- audit des lectures sensibles;
- chiffrement approprié au déploiement;
- minimisation;
- suppression/pseudonymisation lorsque possible et autorisé.

## Les preuves sensibles restent séparées

Une preuve forensique peut être trop sensible ou trop volumineuse pour circuler dans les événements.

Konfid utilise alors le pattern **Claim Check** :

```text
Evidence Store
  [preuve sensible]
        │
        ├── URI protégée
        └── digest d'intégrité
              │
              ▼
        événement Konfid
```

L'événement peut prouver qu'une preuve existait et n'a pas été modifiée sans recopier son contenu partout.

## Pas de surveillance générale

Overwatch est destiné à reconnaître des comportements importants pour la sécurité, par exemple :

- export massif inhabituel;
- élévation de privilège;
- accès anormalement large;
- séquence d'opérations risquée;
- utilisation d'un compte suspendu;
- modification de politique critique.

Son but n'est pas de capturer tout ce qu'un utilisateur écrit, lit ou consulte.

## Data minimization par architecture

La minimisation ne repose pas uniquement sur une règle documentaire. Elle est intégrée aux contrats eux-mêmes :

```text
AuthorizationRequest
  actor
  action
  resource_class
  resource_ref
  scope
  context
```

Si une policy peut prendre une décision avec cette information, il n'existe aucune raison architecturale de transporter le document complet.

## Dernière ligne de défense : le propriétaire de la donnée

Même si Konfid répond `ALLOW`, le système qui possède la donnée applique encore sa propre validation locale.

```text
final_access = Konfid ALLOW
               AND local application policy ALLOW
```

Cette règle réduit le risque qu'une erreur centrale ouvre directement toutes les données d'une application.

## Résumé

**Konfid protège les données en contrôlant l'accès, mais aussi en refusant de devenir leur lieu de transit ou de stockage lorsqu'il n'en a pas besoin.**

Ce modèle réduit :

- la duplication de données sensibles;
- le nombre de systèmes contenant le contenu brut;
- l'impact d'une compromission;
- les risques de logs trop bavards;
- les transferts inutiles entre services;
- la surface de conformité et de rétention.
