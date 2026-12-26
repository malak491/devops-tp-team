# devops-tp-team

## Équipe et rôles
- Malak (@malak491) : application et Git (A), Docker (B)
- Doha (@dohaalaoui04) : intégration continue (C), Terraform et déploiement (D)

## Commandes Python (Windows)
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
pytest
python app.py
```

## Commandes Docker
```powershell
docker compose up --build -d
docker compose ps
docker compose down
docker pull ghcr.io/malak491/devops-tp-team:latest
docker run --rm -p 5000:5000 ghcr.io/malak491/devops-tp-team:latest
```
- Application : http://localhost:5000/health
- Prometheus (avec Docker Compose) : http://localhost:9090
## Pipeline CI/CD

![CI](https://github.com/malak491/devops-tp-team/actions/workflows/ci.yml/badge.svg)

```
quality  --+
           +--> docker  --+
security --+              +--> deploy (main seulement)
terraform ----------------+
```

| Job | Rôle |
|---|---|
| quality | Lint (ruff), tests (pytest), analyse du code (bandit) et des dépendances (pip-audit) |
| security | Recherche de secrets (Gitleaks) et de vulnérabilités (Trivy) |
| docker | Construit et scanne l'image, puis la publie sur GHCR depuis main |
| terraform | Vérifie le format, la validité et la configuration de l'infrastructure |
| deploy | Déploie l'image avec Terraform, teste /health, puis détruit l'environnement |

## Infrastructure Terraform

Depuis le dossier `infra/` (Docker doit être démarré) :

```bash
terraform init
terraform workspace select default
terraform apply -var image=ghcr.io/malak491/devops-tp-team:latest
curl http://localhost:8080/health
terraform destroy -var image=ghcr.io/malak491/devops-tp-team:latest
```

Environnement de production, avec son propre état :

```bash
terraform workspace new production
terraform apply -var image=ghcr.io/malak491/devops-tp-team:latest -var environment=production -var external_port=8081
curl http://localhost:8081/health
terraform destroy -var image=ghcr.io/malak491/devops-tp-team:latest -var environment=production -var external_port=8081
terraform workspace select default
```

## Difficultés rencontrées

- Trivy dépassait le délai en analysant `.venv` : ajout de `--skip-dirs` et `--timeout`.
- Dépendances vulnérables : mise à jour de Flask, Werkzeug et gunicorn.
- Ruff bloquait sur l'ordre des imports et sur `import os` inutilisé.
