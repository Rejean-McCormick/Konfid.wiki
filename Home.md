# Konfid — Est-ce sécuritaire? Est-ce que les données sont protégées?

**Oui — par conception, Konfid suit les pratiques de sécurité modernes et ajoute surtout des frontières architecturales qui réduisent fortement l'exposition des données.**

La réponse courte est :

> **Konfid protège l'accès aux données sans devenir une copie centrale de ces données.**
>
> Les données métier sensibles restent autant que possible dans les systèmes qui les possèdent. Konfid reçoit surtout l'identité nécessaire, la classe de ressource, le scope, la décision et des références de preuve — pas le contenu complet.

Cette architecture suit un modèle **Zero Trust**, sépare l'authentification de l'autorisation, applique le moindre privilège, borne les permissions par scope, exige des contrôles supplémentaires pour les actions critiques et conserve une preuve indépendante des décisions importantes.

## La question la plus importante : où vont les données?

Prenons un dossier RH dans Konnaxion.

```text
Utilisateur
    │
    ▼
Konnaxion ──────────────── conserve le dossier RH
    │
    │ demande d'autorisation
    │
    │ principal=P123
    │ action=employee.read
    │ resource_class=HR.RECORD
    │ scope=organisation-ABC
    ▼
  Konfid
    │
    │ ALLOW / DENY / STEP_UP
    ▼
Konnaxion
    │
    ▼
lecture locale du dossier
```

**Le dossier RH lui-même n'a pas besoin de traverser Konfid.**

Konfid peut prendre une décision avec des métadonnées comme :

```text
principal = P123
action    = employee.read
resource  = HR.RECORD
scope     = organisation-ABC
decision  = ALLOW
policy    = access-hr/42
```

Le contenu protégé demeure chez son propriétaire.

## Ce que Konfid conserve réellement

Konfid doit tout de même conserver certaines informations pour fonctionner correctement. Certaines peuvent elles-mêmes être considérées comme des données personnelles :

- identifiant technique du principal;
- liaisons entre comptes autorisées;
- rôles, grants, scopes et délégations;
- niveau d'assurance d'authentification;
- décisions de sécurité;
- signaux de risque;
- références d'incident et d'approbation;
- métadonnées et références d'audit nécessaires à l'accountability.

La différence est importante : **Konfid minimise les données qu'il centralise et évite d'absorber le contenu métier lorsqu'une référence ou une classification suffit.**

## Ce qui ne devrait pas traverser Konfid par défaut

Konfid est conçu pour ne pas transporter ou stocker inutilement :

- le contenu complet des dossiers RH;
- le corps complet des courriels;
- des documents de projet;
- les dossiers médicaux;
- les messages privés;
- les fichiers clients;
- les mots de passe utilisateurs;
- les tokens bearer dans les logs;
- les secrets applicatifs;
- des frappes clavier ou de la surveillance générale de contenu.

Lorsqu'une preuve sensible doit absolument être conservée, Konfid peut utiliser une **référence protégée + un digest d'intégrité** plutôt que recopier la preuve dans les événements de sécurité.

```text
resource_ref   = sealed://evidence/9282
digest         = sha256:...
classification = restricted
```

## Plusieurs points de contrôle empêchent une fuite de se propager

La sécurité ne dépend pas d'un seul pare-feu ou d'un seul administrateur.

```text
Authentification
Google / Entra / IdP
        │
        ▼
Identity & Trust
        │
        ▼
Principal stable
        │
        ▼
      Konfid
  autorisation / scope
        │
        ▼
Application propriétaire
  validation locale finale
        │
        ▼
      donnée
```

Et pour une action de sécurité :

```text
activité inhabituelle
        │
        ▼
Overwatch
  produit un signal
        │
        ▼
Policy / Response
  décide ce qui est permis
        │
        ▼
Approbation humaine si nécessaire
        │
        ▼
Agent local borné
        │
        ▼
Receipt + audit indépendant
```

Ainsi, aucun composant n'obtient automatiquement tous les pouvoirs.

## Standards et pratiques actuelles

Konfid est conçu pour s'aligner sur les principes et contrôles reconnus aujourd'hui, notamment :

- **NIST SP 800-207 — Zero Trust Architecture** : aucune confiance implicite basée seulement sur le réseau ou la possession d'un système;
- **NIST Cybersecurity Framework 2.0** : gouvernance, identification, protection, détection, réponse et récupération;
- **IETF RFC 9700 / BCP 240** : pratiques de sécurité actuelles pour OAuth 2.0;
- **OpenID Connect** pour l'identité fédérée;
- **OWASP ASVS 5.0** pour la vérification de sécurité applicative;
- **CIS Controls v8.1** pour les contrôles de cybersécurité opérationnels;
- principes de **least privilege**, **defense in depth**, séparation des responsabilités, expiration, révocation, idempotence et audit.

Cela ne signifie pas qu'un dépôt de code est automatiquement « certifié NIST, OWASP, CIS ou ISO ». Une conformité ou une certification formelle dépend du déploiement réel, de la configuration, des opérations et souvent d'un audit indépendant. Konfid est conçu pour fournir les mécanismes et les preuves nécessaires à cette assurance.

## Pourquoi Google Login n'affaiblit pas ce modèle

Google ou Microsoft peuvent authentifier un utilisateur, mais ils ne décident pas de ses droits Konfid.

```text
Google
  "ce compte vient de s'authentifier"
        │
        ▼
Konfid
  "ce principal peut-il faire CETTE action
   sur CETTE ressource dans CE scope?"
```

L'email n'est pas utilisé comme identité canonique. La fédération repose sur une identité stable comme `issuer + subject`.

Une connexion valide ne suffit donc pas pour :

- devenir administrateur;
- exporter une masse de données;
- modifier une politique;
- approuver sa propre action critique;
- déclencher un shutdown.

## Protection contre les actions excessives

Overwatch ne peut pas déclencher directement un arrêt destructif.

```text
OBSERVE
  ↓
STEP_UP_AUTH
  ↓
RATE_LIMIT
  ↓
REVOKE_SESSION
  ↓
SUSPEND_GRANT
  ↓
SUSPEND_ACCOUNT
  ↓
ISOLATE_SERVICE
  ↓
FREEZE_TENANT
  ↓
EMERGENCY_SHUTDOWN
```

La politique choisit la plus petite réponse raisonnablement suffisante.

Pour les opérations critiques, Konfid peut exiger :

- authentification forte récente;
- plusieurs approbateurs distincts;
- demandeur différent de l'approbateur;
- justification obligatoire;
- scope exact;
- expiration;
- réévaluation juste avant l'exécution;
- receipt d'exécution;
- audit indépendant.

## Et si un système est compromis?

L'architecture cherche à limiter le **blast radius**.

Un Konnaxion compromis ne devrait pas devenir automatiquement administrateur Konfid. Un Orgo compromis ne devrait pas pouvoir fabriquer seul un quorum valide. Un détecteur Overwatch compromis ne devrait pas posséder de credential lui permettant d'isoler arbitrairement une infrastructure. Un agent d'exécution ne devrait accepter qu'une allowlist d'opérations typées.

La règle centrale est :

> **Aucun composant ne doit pouvoir authentifier, autoriser, approuver, exécuter et effacer la preuve d'une action critique à lui seul.**

## Donc, est-ce sécuritaire?

**L'architecture cible de Konfid est conçue pour être sécuritaire selon les pratiques modernes, avec defense in depth, Zero Trust, moindre privilège, séparation des pouvoirs, audit et minimisation des données.**

Et surtout, la protection ne repose pas seulement sur du chiffrement ou un login solide : **les données sensibles sont volontairement empêchées de traverser certaines frontières lorsqu'elles ne sont pas nécessaires à la décision.**

La sécurité finale d'un déploiement reste toutefois dépendante de la configuration réelle, des clés, de l'infrastructure, des intégrations, des tests de charge et de sécurité, ainsi que des procédures opérationnelles.

## Lire ensuite

- [Comment les données restent protégées](Data-Protection)
- [Pourquoi Konfid est sécurisé](Why-Konfid-Is-Secure)
- [Frontières de sécurité](Security-Boundaries)
- [Standards et assurance](Standards-and-Assurance)
- [Activité sémantique et audit](Semantic-Activity-and-Audit)
