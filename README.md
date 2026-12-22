# Projet DevOps

Application Flask du TP avec les routes `/`, `/health` et `/version`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest
docker compose up -d --build
curl -fsS http://localhost:8080/health
```

Le fichier `.env.example` est un exemple sans secret.
