# Pourquoi Konfid est sécurisé

Konfid est conçu comme un **plan de contrôle de sécurité**, pas comme une base universelle ni comme un administrateur universel.

Son modèle repose sur la séparation des responsabilités, la minimisation des données, l’autorisation bornée par scope, le confinement proportionnel, la preuve indépendante et des frontières de confiance explicites.

## Séparation des pouvoirs

Konfid sépare volontairement six fonctions qui deviennent dangereuses lorsqu’elles sont confondues :

1. **Authentification** — établit qui s’est authentifié.
2. **Autorisation** — détermine ce que ce principal peut faire.
3. **Détection** — identifie un comportement anormal ou risqué.
4. **Approbation** — permet à des humains autorisés d’accepter une action exceptionnelle.
5. **Exécution** — applique une opération bornée sur le système cible.
6. **Preuve** — conserve ce qui s’est réellement produit.

Un détecteur ne devient donc pas automatiquement administrateur. Un approbateur ne reçoit pas directement des credentials d’infrastructure. Une session ne donne pas toutes les permissions. Une application ne peut pas être seule maîtresse de l’historique qui permettra ensuite de l’auditer.

Cette séparation réduit le blast radius si un sous-système est compromis.

## Les données restent chez leur propriétaire

Konfid n’a pas besoin d’une copie complète des bases Konnaxion, Orgo ou des autres applications.

Les applications exposent plutôt des faits utiles à la sécurité et des événements sémantiques. Konfid travaille principalement avec des identités, classes de ressources, scopes, décisions, signaux de risque, références de preuve et receipts.

```text
Données Konnaxion ── restent dans Konnaxion
Données Orgo      ── restent dans Orgo
Autres données    ── restent chez leur propriétaire

                 Métadonnées de sécurité
                          │
                          ▼
                        Konfid
```

Cela évite de créer un second dépôt extrêmement sensible contenant toutes les données métier de l’écosystème.

## Une identité forte sans dupliquer les mots de passe

Konfid ne maintient pas un deuxième système de mots de passe humains.

Les utilisateurs peuvent s’authentifier via Google, Microsoft Entra ou un fournisseur souverain. kOA Identity & Trust normalise ensuite cette identité externe vers un principal stable.

Les identités sont liées avec des identifiants stables comme `issuer + subject`, jamais en fusionnant silencieusement deux comptes parce qu’ils partagent une adresse courriel.

Une même personne peut ainsi avoir plusieurs comptes applicatifs et plusieurs adresses de rôle sans qu’ils deviennent indifférenciés.

## Autorisation fine

Chaque accès important est évalué dans son contexte.

```text
principal
+ action
+ ressource
+ scope
+ niveau d'assurance
+ délégation
+ état de risque
+ politique
= décision
```

Konfid peut donc exprimer des règles comme :

- consulter sans pouvoir exporter ;
- gérer les dossiers de l’organisation A mais pas ceux de B ;
- approuver uniquement pendant la durée d’un rôle précis ;
- exiger une authentification forte récente pour certaines modifications ;
- suspendre temporairement une capacité sans désactiver tout le compte.

## Réponse proportionnelle

Une anomalie n’entraîne pas automatiquement un shutdown.

Konfid dispose de réponses progressivement plus fortes et cherche la plus petite mesure qui satisfait la politique active.

```text
observe
→ challenge
→ rate limit
→ revoke session
→ suspend grant
→ suspend account
→ isolate service
→ freeze tenant
→ emergency shutdown
```

Cela protège à la fois contre les attaques et contre une réaction excessive à un faux positif.

## Approbation humaine lorsque l’impact le justifie

Les opérations critiques peuvent demander plusieurs humains indépendants.

Une politique peut imposer :

- plusieurs approbateurs distincts ;
- la séparation du demandeur, de l’approbateur et de l’opérateur ;
- une authentification forte récente ;
- une justification explicite ;
- un scope exact ;
- une expiration ;
- une réévaluation finale de l’autorisation avant exécution.

Orgo gère le workflow, mais Konfid reste responsable de vérifier que l’approbation satisfait réellement la politique de sécurité.

## Une traçabilité sémantique et légère

Konfid peut suivre les activités importantes efficacement parce que les systèmes participants échangent de l’information structurée qui possède déjà une signification métier.

```text
actor=P123
action=employee.export
resource_class=HR_RECORD_SET
scope=organisation-ABC
outcome=ALLOW
policy=POL-17
correlation=C-8821
```

Ces événements sont suffisamment petits pour être traités en continu tout en conservant le contexte nécessaire.

Ils permettent aussi de corréler une même opération entre plusieurs systèmes : demande initiale, décision, approbation humaine, commande d’exécution et receipt final.

Le but reste la responsabilité et la sécurité, pas la collecte généralisée de contenu.

## Preuve d’audit indépendante

Les événements importants sont append-oriented et transmis à une autorité d’audit distincte.

Le système conserve juste assez de contexte pour établir qui a agi, quelle opération a été tentée, quelle politique a été appliquée, quelle décision a été prise et ce qui a effectivement été exécuté.

Il devient ainsi beaucoup plus difficile pour une application compromise d’effectuer une action non autorisée puis d’effacer seule toute trace de cette action.

## Exécution privilégiée bornée

Les composants d’enforcement local ne donnent pas à Konfid un shell arbitraire.

Ils implémentent une petite allowlist d’actions comme la révocation d’une session, la suspension d’une capacité ou l’isolation d’un service. Les commandes incluent une cible précise, une référence de politique, une expiration, des informations d’idempotence et une corrélation.

Le système cible retourne ensuite un receipt décrivant le résultat.

Ce modèle est plus sûr que de distribuer de larges credentials administratifs.

## Résilience

Les opérations critiques utilisent des mécanismes comme l’idempotence, le transactional outbox, des retries bornés, des receipts, la réconciliation, les bulkheads et les circuit breakers.

Une surcharge de télémétrie ne doit pas consommer la capacité nécessaire aux autorisations ou aux révocations. Un retry réseau ne doit pas exécuter deux fois une commande destructive. Une panne temporaire d’Orgo ne doit pas supprimer la possibilité de révoquer un credential compromis.

## Évolution contrôlée

Les détecteurs et politiques sont versionnés.

Les faux positifs peuvent améliorer les détecteurs, mais aucun modèle d’apprentissage ne peut affaiblir silencieusement la politique. Les changements candidats sont rejoués sur l’historique, exécutés en shadow mode, qualifiés indépendamment, déployés en canary puis promus de manière contrôlée.

## Invariant central

L’invariant le plus important est :

> **Aucun composant ne doit pouvoir authentifier, autoriser, approuver, exécuter et effacer la preuve d’une action critique à lui seul.**

Cela ne rend pas toute compromission impossible. Cela rend beaucoup plus difficile sa transformation en autorité illimitée et silencieuse.
