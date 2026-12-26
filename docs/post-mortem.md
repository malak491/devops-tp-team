# Post-mortem : panne simulée du 26/12/2026

## Résumé
L'application a été arrêtée volontairement (`docker compose stop app`). Prometheus a détecté la panne (`up` = 0), puis le service a été rétabli (`up` = 1).

## Chronologie (heure locale)
| Événement | PC de Malak | PC de Doha |
|-----------|-------------|------------|
| Arrêt de l'application | ..:.. | 13:04:25 |
| Prometheus affiche `up` = 0 | vers 12:55 | vers 13:06 |
| Redémarrage de l'application | ..:.. | 13:06:38 |
| Vérification après redémarrage (`up` = 1) | vers 12:56 | 13:08:24 |

## Retour arrière
La version `v1.0.0` (SHA `90b548cf77e81cefaee99b834033f164ab5f1910`) a été redéployée avec Terraform. `/health` a répondu `{"status":"ok"}`.

## Rôle A
J'ai annoncé la réparation. Les branches `main` et `develop` sont protégées : chaque changement passe par une pull request, avec une approbation et les vérifications `quality` et `security`. Cela évite qu'un code non relu ou cassé arrive en production. La CI teste chaque changement, la livraison continue prépare une version prête à déployer, et le déploiement continu la déploie automatiquement.

## Rôle B
J'ai annoncé la panne et observé `up` passer à 0 puis revenir à 1 dans Prometheus. L'image Docker est multi-stage pour rester légère et s'exécute avec un utilisateur non root pour limiter les risques. Le tag SHA identifie exactement la version déployée, ce qui permet le retour arrière. Amélioration possible : ajouter une règle d'alerte pour être prévenu automatiquement d'une panne.

## Rôle C
Pendant la panne simulée, j'ai observé la requête `up` dans Prometheus. Après l'arrêt du conteneur app, elle est passée à 0, puis elle est revenue à 1 après le redémarrage. Les heures correspondent au moment de la vérification, pas à l'instant exact du changement.

## Rôle D
Pour le retour arrière, j'ai récupéré le SHA du commit de la version v1.0.0, puis j'ai déployé avec Terraform l'image portant ce SHA. L'application a répondu sur `/health`, puis j'ai détruit l'environnement. Le SHA désigne une version précise, contrairement à `latest` qui change à chaque publication.