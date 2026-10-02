# Konfid Wiki

**Konfid est un plan de contrôle de sécurité transversal conçu pour rendre cohérents l’identité, l’autorisation, le risque, la réponse et la traçabilité entre plusieurs applications indépendantes, sans transformer un composant unique en super-administrateur universel.**

L’idée centrale est simple : la sécurité est plus forte lorsque l’authentification, l’autorisation, la détection, l’approbation, l’exécution et la preuve restent clairement séparées.

Ce wiki explique pourquoi cette architecture est sécurisée, comment les systèmes coopèrent, ce que Konfid peut observer et où se trouvent ses frontières de confiance.

## Vue d’ensemble de la sécurité

Konfid ne cherche pas à remplacer tous les mécanismes de sécurité autour de lui. Il les coordonne.

- **Les fournisseurs d’identité** comme Google, Microsoft Entra ou un fournisseur souverain authentifient les personnes.
- **kOA Identity & Trust** établit un principal stable et le niveau d’assurance de l’authentification.
- **Konfid** relie les identités aux comptes, évalue les accès par scope, détecte les risques et coordonne les réponses de sécurité.
- **Konnaxion, Orgo et les autres applications** restent propriétaires de leurs données et de leurs sessions locales.
- **Orgo** gère les workflows humains, les approbations, les escalades et le traitement des incidents.
- **Interaction Kernel** transporte des messages typés, authentifiés et idempotents entre les systèmes.
- **Les agents locaux privilégiés** n’exécutent qu’un ensemble limité d’opérations de confinement explicitement autorisées.
- **Audit Broker** conserve les preuves de sécurité indépendamment des systèmes qui les produisent.

```text
Fournisseur d'identité
Google / Entra / souverain
          │
          ▼
kOA Identity & Trust
          │
          ▼
     Principal stable
          │
   ┌──────┴───────┐
   ▼              ▼
Konnaxion        Orgo
   │              │
   └──────┬───────┘
          ▼
       KONFID
 ┌─────────────────────┐
 │ Directory           │
 │ Access              │
 │ Policy              │
 │ Overwatch           │
 │ Response            │
 │ Approval            │
 │ Evidence            │
 └──────────┬──────────┘
            │
    Exécution locale
            │
            ▼
       Audit Broker
```

## Pourquoi ce modèle est sécurisé

La sécurité de Konfid ne dépend pas d’une barrière unique. Elle vient de plusieurs mécanismes complémentaires.

### 1. Séparation nette des données et des autorités

Konfid n’a pas besoin de recopier les bases de données de chaque application dans une base centrale de sécurité.

Konnaxion reste responsable des données Konnaxion. Orgo reste responsable des données Orgo. Les autres systèmes conservent leurs propres dossiers. Konfid ne garde que ce dont il a besoin pour prendre des décisions de sécurité : identités stables, liaisons de comptes, rôles, scopes, références de politiques, signaux de sécurité, décisions et références de preuve.

Cette séparation réduit la quantité de données sensibles concentrées au même endroit et limite l’impact d’une compromission.

Une décision peut par exemple contenir :

```text
principal = P123
action    = employee.read
resource  = HR_RECORD
scope     = organisation-ABC
decision  = ALLOW
policy    = POL-17
```

sans contenir le dossier RH lui-même.

### 2. Authentification et autorisation restent distinctes

Être connecté ne signifie pas avoir le droit de tout faire.

Un fournisseur d’identité répond à la question :

> Qui vient de s’authentifier ?

Konfid et la couche de politiques répondent ensuite à :

> Que peut faire ce principal, sur quelle ressource, dans quel périmètre, et dans quelles conditions ?

Une connexion Google valide ne peut donc pas, à elle seule, accorder un accès administrateur, un droit d’export ou une autorité d’urgence.

### 3. L’email n’est pas une identité

Konfid ne suppose jamais que deux comptes appartiennent à la même personne uniquement parce qu’ils utilisent la même adresse courriel.

Les identités externes sont liées avec des identifiants stables comme :

```text
issuer + subject
```

Les adresses courriel restent des attributs vérifiés ou des points de contact. Une adresse de rôle comme `direction@organisation.example` est une affectation, pas une identité.

Cela évite les fusions silencieuses de comptes et rend les changements de rôle plus sûrs.

### 4. Moindre privilège et accès bornés par scope

Les permissions ne se résument pas à `admin` ou `user`.

Konfid peut évaluer un accès selon :

- le principal ;
- l’action ;
- la classe de ressource ;
- l’organisation ou le tenant ;
- le projet, l’équipe, l’unité ou un scope personnalisé ;
- les délégations ;
- le niveau d’assurance de l’authentification ;
- l’état de risque courant ;
- les obligations imposées par la politique.

Une personne peut ainsi avoir le droit de consulter un dossier tout en étant empêchée de l’exporter, ou avoir accès à une organisation sans avoir accès à une autre.

### 5. La détection ne devient jamais automatiquement un pouvoir destructif

Overwatch peut détecter une activité inhabituelle et produire un signal de risque, mais le détecteur ne peut pas arrêter directement un système.

```text
Activité
   ↓
Overwatch
   ↓
Signal de risque
   ↓
Décision de politique / réponse
   ↓
Exécution autorisée
```

Cette séparation protège contre un faux positif, un détecteur défectueux ou un composant d’analyse compromis.

### 6. Le confinement est proportionnel

Konfid privilégie la plus petite mesure capable de contenir le risque au lieu de provoquer immédiatement un arrêt global.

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

Cela limite à la fois les mouvements d’un attaquant et les dommages collatéraux d’une réponse excessive.

### 7. Les actions critiques exigent une autorité plus forte

Les actions à fort impact peuvent exiger une authentification forte récente, plusieurs approbateurs indépendants, une justification, une durée limitée et un receipt protégé contre l’altération.

Par exemple :

```text
2 approbateurs parmi N
requester != approver
authentification forte récente
raison explicite
scope exact
expiration
réévaluation finale de la politique
```

Orgo peut coordonner le workflow humain, mais Konfid vérifie de nouveau l’autorité juste avant l’exécution.

### 8. Aucun super-token universel

Konfid est volontairement séparé en responsabilités.

Overwatch peut observer et signaler un risque, mais ne possède pas un accès privilégié arbitraire à tous les systèmes. Le moteur de réponse peut demander une action de confinement, mais doit présenter la décision, le scope et les conditions nécessaires. Les agents privilégiés n’acceptent qu’une petite liste d’opérations prédéfinies.

La compromission d’un seul composant ne doit donc pas donner automatiquement tous les pouvoirs sur l’écosystème.

## Des activités sémantiques, légères et faciles à suivre

Konfid profite du fait que les systèmes décrivent des **actions qui ont un sens métier et sécurité**, plutôt que de produire uniquement des logs techniques opaques.

Exemple :

```text
actor       = P123
action      = employee.export
resource    = HR_RECORD_SET
scope       = organisation-ABC
outcome     = denied
policy      = POL-17
correlation = C-8821
```

C’est un **événement de sécurité sémantique** : il indique ce qui s’est passé en termes compréhensibles par le système de sécurité.

Cela apporte deux avantages.

D’abord, ces événements sont légers. Konfid n’a pas besoin de copier le document, le message, le dossier médical, le fichier de projet ou la ligne de base de données pour comprendre qu’une action importante a eu lieu.

Ensuite, les événements structurés sont faciles à corréler entre plusieurs systèmes. Konfid peut relier une authentification, une décision d’accès, une demande d’export, une approbation, une action de confinement et son receipt grâce à des identifiants stables et des correlation IDs.

Le but n’est pas de suivre tout ce qu’une personne lit ou tape. Le but est de conserver suffisamment de contexte structuré pour répondre à des questions comme :

- Qui a initié l’action ?
- Sous quelle identité et quel rôle ?
- Quelle classe de ressource et quel scope étaient concernés ?
- Quelle politique a pris la décision ?
- L’action a-t-elle été permise, refusée, challengeée ou contenue ?
- Quel humain a approuvé une exception ?
- L’action demandée a-t-elle réellement été exécutée ?

Les contenus sensibles restent chez leur propriétaire autant que possible.

## Une preuve indépendante des systèmes opérationnels

Un journal de sécurité n’est utile que si le composant observé ne peut pas réécrire silencieusement toute son histoire.

Konfid sépare donc l’état opérationnel de la preuve de sécurité.

Les événements critiques sont envoyés à Audit Broker avec seulement les informations nécessaires pour établir la responsabilité tout en limitant la divulgation.

La preuve peut notamment inclure :

- l’identité de l’acteur et du service ;
- l’action et la classe de cible ;
- la version de politique et de détecteur ;
- la décision et son reason code ;
- les timestamps ;
- les identifiants de corrélation et de causalité ;
- les références d’approbation ;
- les receipts d’exécution ;
- la version logicielle ;
- les hashes ou références de preuve.

Une enquête peut donc reconstruire ce qui s’est produit sans exiger une copie centrale de toutes les données applicatives.

## La résilience fait partie de la sécurité

Un système de sécurité qui disparaît dès qu’une dépendance tombe n’est pas suffisant.

Konfid suppose donc que certaines dépendances seront parfois indisponibles.

L’architecture utilise notamment :

- des retries bornés ;
- des circuit breakers ;
- des bulkheads ;
- des commandes idempotentes ;
- un transactional outbox ;
- des receipts d’exécution ;
- de la réconciliation ;
- des comportements fail-closed lorsque nécessaire ;
- une dégradation contrôlée des fonctions non critiques.

Une montée massive du trafic Overwatch ne doit par exemple pas consommer les ressources nécessaires à l’autorisation ou à la révocation d’un credential compromis.

## Apprendre des faux positifs sans affaiblir automatiquement la sécurité

Konfid peut améliorer ses détecteurs avec l’expérience, mais un système d’apprentissage ne modifie pas silencieusement les politiques de production.

```text
Faux positif / nouvelle preuve
          ↓
Version candidate du détecteur
          ↓
Replay historique
          ↓
Shadow mode
          ↓
Qualification indépendante
          ↓
Canary
          ↓
Déploiement contrôlé
```

La version du détecteur et la version de politique utilisées pour une décision sont enregistrées afin que la décision reste explicable et reproductible.

## Minimisation des données

Konfid doit conserver le minimum nécessaire aux décisions de sécurité et à la responsabilité.

Quand c’est possible, une preuve volumineuse ou très sensible est représentée par une référence protégée et un hash d’intégrité plutôt que copiée dans les événements.

```text
resource_ref   = sealed://evidence/9282
classification = restricted
hash           = ...
```

L’accès à cette preuve reste soumis à sa propre politique d’autorisation.

## Responsabilité humaine sans créer un goulot d’étranglement

Toutes les opérations ne nécessitent pas une approbation manuelle.

Les autorisations normales doivent rester rapides et déterministes. Certaines mesures de confinement peuvent être automatiques lorsque la politique le permet. L’humain intervient lorsque l’impact potentiel ou l’incertitude le justifie.

Exemples :

- lecture normale → décision automatique ;
- session suspecte → authentification renforcée ;
- credential compromis → révocation automatique ;
- isolation de service → automatique ou soumise à approbation selon la politique ;
- gel d’un tenant → plusieurs approbations indépendantes ;
- break-glass → authentification forte, scope limité, justification, expiration et audit obligatoire.

## Ce que Konfid ne cherche volontairement pas à devenir

Une frontière de sécurité se définit aussi par ce qu’un système refuse de posséder.

Konfid n’est pas :

- une base de mots de passe ;
- un remplacement de Google, Entra ou d’un autre IdP ;
- une copie universelle des données applicatives ;
- un compte administrateur universel ;
- une plateforme de surveillance sans limites ;
- un modèle d’apprentissage autorisé à réécrire seul les politiques ;
- le propriétaire des données métier de Konnaxion ou Orgo ;
- un mécanisme permettant de contourner l’autorisation locale des applications.

## Une architecture sécurisée, pas une promesse d’invulnérabilité

Aucune architecture n’est automatiquement sécurisée parce qu’elle applique de bons principes. Konfid dépend aussi d’une implémentation correcte, d’un déploiement durci, d’une bonne gestion des clés, de la maintenance des dépendances, de revues de configuration, de tests et d’une capacité réelle de réponse aux incidents.

L’architecture vise surtout à rendre les défaillances **bornées, visibles et récupérables**, plutôt qu’à laisser une erreur ou une compromission produire silencieusement une autorité illimitée.

C’est la propriété centrale de Konfid :

> **Aucun signal, aucune identité, aucune application, aucun workflow et aucun composant ne doit pouvoir, à lui seul, obtenir silencieusement une autorité illimitée sur l’écosystème.**

## Pages du wiki

- [Pourquoi Konfid est sécurisé](Why-Konfid-Is-Secure)
- [Frontières de sécurité](Security-Boundaries)
- [Activité sémantique et audit](Semantic-Activity-and-Audit)
