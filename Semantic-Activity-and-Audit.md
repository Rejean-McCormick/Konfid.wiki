# Activité sémantique et audit

Konfid est conçu pour comprendre des **actions pertinentes pour la sécurité**, et non pour accumuler des copies indiscriminées du contenu des applications.

## Événements sémantiques

Les systèmes connectés décrivent leurs actions avec des champs structurés dont le sens est stable.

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

C’est beaucoup plus utile à un moteur de sécurité qu’une simple ligne de log opaque, car les concepts importants sont explicites.

## Pourquoi ces événements restent légers

Konfid n’a généralement pas besoin du dossier RH, du message, du document de projet ou du payload protégé pour savoir qu’un export, un changement de permission, une approbation ou une opération privilégiée a eu lieu.

Les activités importantes peuvent donc être suivies en continu avec des métadonnées compactes.

Les preuves volumineuses ou très sensibles peuvent rester hors du flux et être représentées par une référence protégée ainsi qu’une preuve d’intégrité.

```text
resource_ref=sealed://evidence/9282
hash=...
classification=restricted
```

## Corrélation entre systèmes

Un identifiant de corrélation peut suivre une opération d’un système à l’autre :

```text
Demande utilisateur
   ↓ C-8821
Demande d'accès Konnaxion
   ↓ C-8821
Décision Konfid
   ↓ C-8821
Approbation Orgo
   ↓ C-8821
Commande d'exécution
   ↓ C-8821
Receipt final
```

Cela facilite fortement l’investigation et le diagnostic opérationnel.

## Ce qui doit toujours être auditable

Konfid doit notamment conserver des preuves pour :

- les transitions d’authentification importantes ;
- les décisions d’accès sur les opérations protégées ;
- les changements de rôles et grants ;
- les délégations ;
- les exports ;
- les actions privilégiées ;
- les changements de politique ;
- les overrides et usages break-glass ;
- les mesures de confinement ;
- les décisions d’approbation ;
- les receipts d’exécution.

## Ce qui ne devrait pas être collecté par défaut

Konfid ne devrait pas collecter automatiquement :

- le contenu complet de chaque document consulté ;
- toutes les frappes clavier ;
- le corps complet des messages uniquement à des fins de monitoring ;
- des activités personnelles sans lien avec la finalité de sécurité ;
- des données qui peuvent être remplacées par une référence bornée ou une classification.

L’objectif est une responsabilité vérifiable avec une collecte minimale.

## Détection et audit ne sont pas la même chose

La télémétrie utilisée pour la détection comportementale peut avoir des règles de rétention et d’accès différentes de la preuve d’audit faisant autorité.

Konfid distingue donc :

- **la télémétrie de sécurité**, qui sert aux baselines, aux anomalies et à l’analyse opérationnelle ;
- **la preuve d’audit**, qui sert à établir la responsabilité, à enquêter et à prouver les décisions ou actions critiques.

Cette séparation empêche l’audit de devenir un event lake illimité tout en conservant assez d’information pour comprendre les comportements importants.
