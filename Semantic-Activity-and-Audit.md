# Activité sémantique, minimisation et audit

Konfid suit les **actions importantes pour la sécurité** plutôt que de recopier systématiquement le contenu des applications.

## Événement sémantique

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

Cet événement explique ce qui s'est passé sans inclure le dossier RH lui-même.

## Pourquoi c'est important pour la vie privée

Les logs techniques traditionnels peuvent accidentellement contenir :

- payloads complets;
- query strings sensibles;
- tokens;
- objets sérialisés;
- messages;
- données de formulaires.

Konfid préfère un schéma explicite qui n'autorise que les champs nécessaires à la sécurité.

Cela réduit la probabilité que le système d'audit devienne une seconde copie des données sensibles.

## Ce qui doit être auditable

Exemples :

- liaison ou révocation d'identité;
- changement de rôle/grant;
- délégation;
- décision sur une opération protégée;
- export;
- action privilégiée;
- policy change;
- detector change;
- break-glass;
- approbation;
- confinement;
- receipt final.

## Ce qui ne doit pas être copié par défaut

- contenu complet d'un document;
- corps de courriel;
- dossier médical;
- mot de passe;
- token bearer;
- secrets;
- frappes clavier;
- données sans finalité de sécurité.

## Claim Check pour les preuves sensibles

Lorsque le contenu est nécessaire à une enquête, il peut rester dans un store protégé :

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

Le journal peut ainsi établir la provenance et l'intégrité sans recopier la preuve.

## Corrélation sans centralisation du contenu

```text
Login              C-8821
Access request      C-8821
Policy decision     C-8821
Approval            C-8821
Response command    C-8821
Receipt             C-8821
```

Le même `correlation_id` permet de reconstruire l'histoire d'une action sans transporter le même contenu sensible d'un système à l'autre.

## Audit ≠ surveillance

L'objectif est :

> **pouvoir expliquer et prouver les décisions sensibles avec la collecte minimale nécessaire.**

Ce n'est pas :

> enregistrer tout le comportement d'un utilisateur parce que c'est techniquement possible.

## Audit ≠ télémétrie

La télémétrie de détection peut être volumineuse, agrégée et à rétention courte.

La preuve d'audit est plus petite, contrôlée et conçue pour l'accountability.

Cette séparation protège à la fois la performance et la confidentialité.
