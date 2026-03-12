# TP Docker Compose — Application multi-services

Projet multi-conteneurs : frontend, backend API, MongoDB et interface d’administration. Le backend se connecte à MongoDB pour stocker et exposer les messages via l’API ; le frontend affiche l’historique et permet d’en envoyer de nouveaux.

---

## Sommaire

1. [Base du TP : ce qui a été fait](#1-base-du-tp--ce-qui-a-été-fait)
2. [Bonus : MongoDB et Mongo Express](#2-bonus--mongodb-et-mongo-express)
3. [Démarrer le projet](#3-démarrer-le-projet)
4. [Tester l’application](#4-tester-lapplication)
5. [Commandes utiles](#5-commandes-utiles)
6. [Résultats attendus (captures d’écran)](#6-resultats-attendus)

---

## 1. Base du TP : ce qui a été fait

### 1.1 Structure du projet

Création du dossier et des dossiers de services :

```bash
mkdir tp-docker-compose
cd tp-docker-compose

mkdir backend
mkdir frontend

nano docker-compose.yml
```

Structure finale :

```
tp-docker-compose/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
│
├── frontend/
│   ├── index.html
│   └── Dockerfile
│
└── docker-compose.yml
```

### 1.2 Backend (API)

**`backend/server.js`** — Au départ, réalisation d'une API Express avec une route :

- `GET /api/message` → renvoie un message fixe `"Hello from backend"`.

**`backend/package.json`** — Dépendance Express.

### 1.3 Dockeriser le Backend

**`backend/Dockerfile`** :

- Image de base `node:18`
- `WORKDIR /app`, copie de `package.json`, `npm install`, copie du code
- Port 3000 exposé, commande `node server.js`

### 1.4 Frontend

**`frontend/index.html`** — Page qui appelle l’API et affiche le message.

- Au départ : `fetch("http://backend:3000/api/message")` — `backend` est le **nom du service** dans Docker Compose, utilisable entre conteneurs.
- On utilise **`http://localhost:3000`** pour les appels depuis le navigateur.

### 1.5 Dockeriser le Frontend

**`frontend/Dockerfile`** :

- Image `nginx:alpine`
- Copie de `index.html` dans `/usr/share/nginx/html/`
- Port 80 exposé

*Le code de la partie frontend du index.html ainsi qu'une partie de l'API a été réalisé par I.A, cependant, le choix des technos / comment tout connecter à été réfléchi par mes soins*

### 1.6 Docker Compose (base)

**`docker-compose.yml`** :

- **backend** : build `./backend`, port `3000:3000`
- **frontend** : build `./frontend`, port `8080:80`, `depends_on: backend`

Lancement : `docker compose up --build`. Puis ouvrir **http://localhost:8080** pour voir le frontend et le message du backend.

---

## 2. Bonus : MongoDB et Mongo Express

Pour la partie **bonus** du TP (ajout d’une base de données), les éléments suivants ont été ajoutés.

### 2.1 Troisième service : base de données MongoDB

- **Service `mongodb`** : image `mongo:7`, port `27017`, volume `mongodb_data` pour persister les données.
- Le **backend** se connecte à MongoDB via la variable d’environnement `MONGODB_URI: mongodb://mongodb:27017/app` et `depends_on: mongodb`.

### 2.2 Backend connecté à la base

Le backend :

- **Se connecte** à MongoDB au démarrage.
- **Récupère des données** : collection `messages` (champs `text`, `createdAt`).
- **Expose via l’API** :
  - `GET /api/message` → renvoie les 10 derniers messages (ordre anti-chronologique).
  - `POST /api/message` avec body `{ "text": "..." }` → enregistre un message en base.

CORS a été configuré pour autoriser les requêtes depuis le frontend (localhost:8080).

### 2.3 Mongo Express (interface d’administration)

- **Service `mongo-express`** : interface web pour gérer MongoDB.
- **URL** : http://localhost:8081  
- **Identifiants** : **admin** / **admin**

Se trouve la base `app`, la collection `messages`, et vérifier les documents stockés, chaque document = un message.

### 2.4 Frontend : historique et envoi de messages

- **Historique** : le frontend appelle `GET /api/message` et affiche la liste des messages (texte + date).
- **Formulaire** : un champ texte + bouton « Envoyer » envoie un `POST /api/message` pour stocker un message en base, puis recharge l’historique.

---

## 3. Démarrer le projet

À la racine du projet (`tp-docker-compose/`) :

```bash
docker compose up --build
```

Docker va :

- construire les images (backend, frontend),
- créer les conteneurs (mongodb, mongo-express, backend, frontend),
- lancer tous les services.

Le projet doit pouvoir être lancé avec **`docker compose up --build`** comme demandé dans les livrables.

---

## 4. Tester l’application

| URL | Description |
|-----|-------------|
| **http://localhost:8080** | Frontend : liste des messages + formulaire pour en envoyer |
| **http://localhost:3000/api/message** | API : GET pour l’historique, POST pour ajouter un message |
| **http://localhost:8081** | Mongo Express : admin MongoDB (login **admin** / **admin**) |

Exemple d’envoi de requête d’un message via `curl` :

```bash
curl -X POST http://localhost:3000/api/message \
  -H "Content-Type: application/json" \
  -d '{"text": "Mon message"}'
```

---

<a id="5-commandes-utiles"></a>
## 5. Commandes utilisées

| Commande | Description |
|----------|-------------|
| `docker ps` | Voir les conteneurs en cours d’exécution |
| `docker compose logs` | Voir les logs de tous les services |
| `docker compose logs -f backend` | Suivre les logs du backend |
| `docker compose down` | Arrêter et supprimer les conteneurs |
| `docker compose down -v` | Arrêter et supprimer conteneurs + volumes (données MongoDB supprimées) |

---

<a id="6-resultats-attendus"></a>
## 6. Résultats attendus (captures d’écran)

Voici à quoi doit ressembler l’application une fois lancée.

### Frontend (http://localhost:8080)

Page principale : liste des messages et formulaire pour en envoyer un nouveau.

![Résultat frontend](result-front.png)

### API (http://localhost:3000/api/message)

Réponse de l’API en GET : liste des messages au format JSON.

![Résultat API](result-api.png)

### Mongo Express (http://localhost:8081)

Interface d’administration MongoDB : base `app`, collection `messages` (identifiants : **admin** / **admin**).

![Résultat Mongo Express](result-mongodbexpress.png)

---