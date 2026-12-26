# Lab 10 — Docker Compose : Déploiement d'une application multi-conteneurs

Réalisation complète et réelle du Lab 10 avec **Docker Desktop (`29.9.2`) & Docker Compose**, suivant pas à pas les consignes originales de l'enseignant et la présentation structurée du modèle `TP10_Podman_Compose`.

> **Note sur le port hôte :** Le port `8080` étant déjà occupé par un processus Java local sur le poste, le service `web` a été publié sur le port `8089` (`"8089:80"`), tandis que l'API Flask est restée sur `5000` (`"5000:5000"`).

## Préparation des services

**Figure 01 — Vérification des outils.** Docker et Docker Compose sont disponibles.

![Prérequis Docker Compose](captures/01-prerequis.png)

**Figure 02 — `web/Dockerfile`.** Image `node:18-alpine` exposant le port `80`.

![Dockerfile web](captures/02-web-dockerfile.png)

**Figure 03 — `web/package.json`.** Dépendance Express du serveur Web.

![package.json web](captures/03-web-package.png)

**Figure 04 — `web/server.js`.** Renvoie `Hello from the Web container!`.

![server.js web](captures/04-web-server.png)

**Figure 05 — `api/Dockerfile`.** Image `python:3.11-slim` exposant le port `5000`.

![Dockerfile api](captures/05-api-dockerfile.png)

**Figure 06 — `api/requirements.txt`.** Dépendances Flask et `psycopg2-binary`.

![requirements.txt api](captures/06-api-requirements.png)

**Figure 07 — `api/app.py`.** Expose `/` et `/data` (requête PostgreSQL `SELECT version();`).

![app.py api](captures/07-api-source.png)

## Configuration Compose

**Figure 08 — `docker-compose.yml`.** Services `web`, `api` et `db` (`postgres:15-alpine`) reliés par `appnet`, volume nommé `pgdata`.

![docker-compose.yml](captures/08-compose.png)

**Figure 09 — Validation de la configuration.** `docker compose config` interprète services, réseau et volume.

![Validation config](captures/09-config.png)

**Figure 10 — Construction et démarrage (`docker compose up -d --build`).**

![Construction et démarrage](captures/10-construction.png)

**Figure 11 — Page Web dans le navigateur (`http://localhost:8089/`).**

![Web dans le navigateur](captures/11-web.png)

**Figure 12 — API Flask dans le navigateur (`http://localhost:5000/`).**

![API dans le navigateur](captures/12-api.png)

**Figure 13 — Version PostgreSQL dans le navigateur (`http://localhost:5000/data`).**

![Route /data](captures/13-data.png)

## Cycle de vie

**Figure 14 — Mode détaché (`docker compose up -d`).**

![Mode détaché](captures/14-detache.png)

**Figure 15 — État des services (`docker compose ps`).**

![État des services](captures/15-services.png)

**Figure 16 — Logs des services (`docker compose logs --tail 10`).**

![Logs](captures/16-logs.png)

**Figure 17 — Arrêt des services (`docker compose stop`).**

![Arrêt](captures/17-arret.png)

**Figure 18 — Redémarrage des services (`docker compose start`).**

![Redémarrage](captures/18-start.png)

**Figure 19 — Suppression de l'environnement (`docker compose down`).** Le volume nommé `pgdata` est conservé.

![Suppression](captures/19-down.png)

**Figure 20 — Recréation des services (`docker compose up -d`).**

![Recréation](captures/20-recreation.png)

## Communication interne et variables

**Figure 21 — Appel interne DNS depuis `web` vers `http://api:5000/data`.**

![DNS interne](captures/21-dns.png)

**Figure 22 — Variables d'environnement des services `api` et `web`.**

![Variables](captures/22-variable.png)

**Figure 23 — Modification du mot de passe PostgreSQL de démonstration (`ALTER USER`).**

![Modification mot de passe](captures/23-password.png)

**Figure 24 — Mise à jour des variables dans `docker-compose.yml`.**

![Compose mis à jour](captures/24-env-modifie.png)

**Figure 25 — Recréation du service `db`.**

![Recréation db](captures/25-recreate-db.png)

**Figure 26 — Recréation du service `api`.**

![Recréation api](captures/26-recreate-api.png)

**Figure 27 — Vérification de `/data` après changement de mot de passe.**

![Vérification /data](captures/27-data-apres.png)

## Persistance des données

**Figure 28 — Création de la table `test`.**

![Création table](captures/28-table.png)

**Figure 29 — Insertion de la ligne `'Docker'`.**

![Insertion](captures/29-insertion.png)

**Figure 30 — Arrêt et suppression des conteneurs (`docker compose down`).** Le volume `pgdata` persiste.

![Down avec volume](captures/30-down-volume.png)

**Figure 31 — Relance de l'environnement (`docker compose up -d`).**

![Relance](captures/31-relance.png)

**Figure 32 — Lecture des données persistantes (`SELECT * FROM test;`).** La ligne `Docker` est toujours présente.

![Persistance vérifiée](captures/32-persistance.png)

## Modification d'un service

**Figure 33 — Ajout de la route `/hello` dans `api/app.py`.**

![API modifiée](captures/33-api-modifie.png)

**Figure 34 — Reconstruction ciblée (`docker compose build api`).**

![Build api](captures/34-build-api.png)

**Figure 35 — Mise à jour du service (`docker compose up -d api`).**

![Up api](captures/35-up-api.png)

**Figure 36 — Nouvelle route `/hello` dans le navigateur.**

![Route /hello](captures/36-hello.png)

**Figure 37 — Reconstruction Web sans cache (`docker compose build --no-cache web`).**

![Web sans cache](captures/37-no-cache.png)

## Mise à l'échelle

**Figure 38 — Configuration des ports éphémères pour les réplicas (`"80"`).**

![Ports scale](captures/38-ports-scale.png)

**Figure 39 — Mise à l'échelle (`docker compose up -d --scale web=3`).**

![Scale web=3](captures/39-scale.png)

**Figure 40 — Liste des 3 réplicas `web`.**

![Liste réplicas](captures/40-replicas.png)

**Figure 41 — Réponses HTTP des 3 instances.**

![Réponses réplicas](captures/41-reponses.png)

**Figure 42 — Arrêt final (`docker compose down`).** Le volume `pgdata` reste disponible.

![Arrêt final](captures/42-fin.png)

## Capture GitHub réelle

**Figure 43 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 10](captures/43-github-repo.png)
