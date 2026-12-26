# Post-mortem : panne simulée du 26/12/2026

## Résumé
L'application a été arrêtée volontairement (`docker compose stop app`). Prometheus a détecté la panne (`up` = 0), puis le service a été rétabli (`up` = 1).

## Chronologie (heure locale)
| Événement | PC de Malak | PC de Doha |
|-----------|-------------|------------|
| Arrêt de l'application | ..:.. | ..:.. |
| Prometheus affiche `up` = 0 | vers 12:55 | ..:.. |
| Redémarrage de l'application | ..:.. | 13:06:38 |
| Vérification après redémarrage (`up` = 1) | vers 12:56 | 13:08:24 |

## Retour arrière
La version `v1.0.0` (SHA `90b548cf77e81cefaee99b834033f164ab5f1910`) a été redéployée avec Terraform. `/health` a répondu `{"status":"ok"}`.

## Rôle A

## Rôle B

## Rôle C

## Rôle D