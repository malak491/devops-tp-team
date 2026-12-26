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