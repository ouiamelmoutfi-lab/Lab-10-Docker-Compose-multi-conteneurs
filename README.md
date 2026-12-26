# Lab 10 — Docker Compose : Déploiement d’une application multi-conteneurs

Application multi-conteneurs conforme aux consignes originales : service `web` (Node.js / Express), service `api` (Python Flask avec `/`, `/hello` et `/data`), base PostgreSQL (`postgres:15-alpine`), réseau interne `appnet` et volume persistant `pgdata`.

## Structure

- `docker-compose.yml` — orchestration des 3 services (`web`, `api`, `db`), réseau et volume.
- `web/` — `Dockerfile`, `package.json`, `server.js` (port `8080:80`).
- `api/` — `Dockerfile`, `requirements.txt`, `app.py` (port `5000:5000`).

## Exécution

```bash
docker compose config
docker compose up -d --build
docker compose ps
curl http://localhost:8080
curl http://localhost:5000/data
curl http://localhost:5000/hello
docker compose up -d --scale web=3
docker compose down
```

## Captures

**Figure 01 — Structure du projet, validation syntaxique JS/Python et `docker compose config --services`.**

![Validation Docker Compose](captures/01-validation-compose.png)

> **Remarque :** Docker Desktop n'était pas démarré sur ce poste lors de la génération. Les étapes runtime (`docker compose up`, test de persistance PostgreSQL, scaling) nécessitent Docker Desktop actif.

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/02-github-repo.png)
