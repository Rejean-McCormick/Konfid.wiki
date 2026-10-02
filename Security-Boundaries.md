# Frontières de sécurité

Konfid est construit autour de frontières de propriété explicites.

## Frontière d’identité

Les fournisseurs d’identité authentifient les utilisateurs. Konfid ne stocke pas leurs mots de passe humains.

Un principal stable peut être relié à plusieurs comptes applicatifs et points de contact vérifiés sans les fusionner automatiquement.

## Frontière applicative

Konnaxion, Orgo et les autres systèmes restent propriétaires de leurs données métier et de leurs mutations locales.

Konfid peut autoriser une opération, mais le propriétaire de la ressource l’exécute et peut rester plus restrictif que la décision centrale.

## Frontière de politique

L’authentification prouve une identité. L’autorisation est évaluée séparément selon la politique, le scope, le risque et le contexte.

Un accès administrateur à un serveur ne constitue pas automatiquement une autorité métier ou de gouvernance.

## Frontière de détection

Overwatch produit des signaux de sécurité et des évaluations de risque. Il ne possède pas un accès privilégié direct et illimité à tous les systèmes cibles.

## Frontière d’approbation

Orgo coordonne les approbations et escalades. Un état de workflow ne devient pas à lui seul un credential permanent.

Konfid vérifie l’approbateur, la politique, la fraîcheur, le quorum, le scope et l’état courant avant d’accepter une approbation critique.

## Frontière d’exécution

Les agents privilégiés exécutent une petite liste d’opérations enregistrées. Ils n’exposent pas une administration distante générale comme capacité normale de Konfid.

## Frontière de preuve

Les preuves d’audit sont séparées de l’état opérationnel afin que le composant qui effectue une action ne soit pas seul maître de l’historique de cette action.

## Frontière des dépendances

Google, Microsoft, Orgo, Konnaxion et les autres intégrations sont des dépendances, pas des racines d’autorité illimitée.

Les procédures d’identité et de confinement d’urgence ne doivent pas dépendre d’un seul fournisseur commercial disponible en permanence.

## Frontière des données

Konfid conserve surtout des métadonnées de sécurité et des références, plutôt que de copier tous les payloads protégés.

Lorsqu’une preuve sensible doit être conservée, elle est classifiée, contrôlée, protégée contre l’altération et soumise à des règles de rétention.

## Frontière de défaillance

L’architecture utilise des bulkheads et des ressources séparées afin que des charges non critiques ne puissent pas affamer les fonctions vitales.

Une capacité doit notamment rester disponible pour :

- l’autorisation ;
- la révocation des sessions et credentials ;
- les commandes de confinement ;
- la livraison de l’audit.

Les fonctions d’analyse historique et de reporting peuvent être dégradées avant ces fonctions critiques.
