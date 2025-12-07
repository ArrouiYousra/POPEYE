# POPEYE – Docker & Docker Compose Project

Projet réalisé dans le cadre du module **T-DOP-501 – Popeye** (Epitech).

L’objectif est de containeriser et déployer une application de vote composée de plusieurs services interconnectés à l’aide de **Docker** et **Docker Compose**.

---

## 🧩 Architecture du projet

L’application est composée de 5 services :

* **Poll (Flask / Python)** : interface de vote
* **Redis** : file d’attente des votes
* **Worker (Java / Maven)** : consomme les votes depuis Redis et les stocke en base
* **PostgreSQL** : base de données persistante
* **Result (Node.js)** : affiche les résultats

Flux :

```
Poll → Redis → Worker → PostgreSQL → Result
```

---

## 📁 Structure du dépôt

```
.
├── compose.yml
├── schema.sql
├── poll/
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   ├── templates/
│   └── static/
├── result/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── views/
└── worker/
    ├── Dockerfile
    ├── pom.xml
    └── src/
```

---

## 🐳 Images Docker utilisées

* **Poll** : `python:3.11-slim`
* **Result** : `node:21-alpine`
* **Worker (build)** : `maven:3.9.6-eclipse-temurin-21-alpine`
* **Worker (runtime)** : `eclipse-temurin:21-jre-alpine`
* **Redis** : `redis:7.2-alpine`
* **PostgreSQL** : `postgres:16-alpine`

---

## 🌐 Réseaux Docker

Trois réseaux sont définis :

* `poll-tier`
* `back-tier`
* `result-tier`

---

## 💾 Volume

Le volume `db-data` est utilisé pour assurer la **persistance des données PostgreSQL** :

```yaml
volumes:
  db-data:
```

---

## 🔐 Variables d’environnement

Les informations sensibles sont stockées dans un fichier `.env` (non versionné) :

```
POSTGRES_DB=votes
POSTGRES_USER=epitech
POSTGRES_PASSWORD=supersecret
POSTGRES_PORT=5432
```

---

## 🚀 Lancement du projet

À la racine du projet :

```bash
docker compose up --build
```

Accès aux services :

* **Poll (Vote)** : [http://localhost:5000](http://localhost:5000)
* **Result (Résultats)** : [http://localhost:5001](http://localhost:5001)

Arrêt des services :

```bash
docker compose down
```

---


## 👩‍💻 Auteur

* **Yousra Arroui**
* Projet Epitech – T-DOP-501