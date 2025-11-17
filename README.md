[README.md](https://github.com/user-attachments/files/23591144/README.md)
# LexOps — Legal & Organizational Performance Systems (Enhanced)

Ce projet contient une application web minimale pour LexOps avec :
- Interface publique (site marketing)
- Administration simple (édition de contenu + téléversement de logo)
- Dockerfile & docker-compose pour déploiement local/serveur
- GitHub Actions workflow pour construire et pousser une image Docker vers Docker Hub

## Objectif pour toi (sans connaissances de code)
Je fournis ici un paquet prêt à utiliser. Pour héberger le site en ligne (et le garder sous ton contrôle), voici trois solutions **non techniques** expliquées étape par étape :
1. **Render (recommandé pour simplicité)** — plateforme PaaS qui déploie directement depuis GitHub.
2. **Railway** — alternative simple à Render.
3. **Docker on a VPS / Provider** — pour un contrôle plus complet (un peu plus technique).

## Avant de commencer (très simple)
- Tu auras besoin d'un compte **GitHub** (gratuit)
- Un compte **Render** (gratuit pour petits projets) ou **Docker Hub** si tu veux utiliser Docker image
- Ton site sera contrôlé depuis GitHub (tu peux gérer contenu via l'admin /login)

---

## 1) Déployer sur Render (pas besoin de coder)
1. Crée un nouveau dépôt GitHub et **pousse** tous les fichiers de ce projet (tu peux utiliser l'interface web de GitHub : Upload files).
2. Crée un compte sur https://render.com et connecte ton compte GitHub.
3. Crée un **Web Service** > connecte le dépôt LexOps > Branche `main` > Type `Docker` (ou `Python` si tu préfères) .
4. Dans Settings > Environment, ajoute ces variables d'environnement :
   - `ADMIN_PASSWORD` : choisis un mot de passe (ex: `MonSuperMotDePasse`)
   - `FLASK_SECRET` : une chaîne secrète (ex: `change-this-secret`)
5. Déploie. Render détecte le Dockerfile et exécute le conteneur. À la fin, tu auras une URL publique (fourni par Render).
6. Ouvre l'URL, va sur `/login` et connecte-toi avec `ADMIN_PASSWORD` pour éditer le contenu et téléverser un logo.

## 2) Déployer sur Railway (très similaire à Render)
- Procède de façon analogue : crée dépôt GitHub, connecte Railway, crée un service, ajoute variables d'environnement, et déploie.

## 3) Déployer via Docker (option contrôle total)
- Si quelqu'un peut exécuter 2-3 commandes sur un serveur (ou tu peux suivre un guide pas-à-pas), tu peux utiliser `docker-compose` :
  1. Sur le serveur, installe Docker & Docker Compose.
  2. Clone le dépôt et place les variables d'environnement dans un fichier `.env` :
     ```env
     ADMIN_PASSWORD=TonMotDePasse
     FLASK_SECRET=UneChaineSecrète
     ```
  3. Lance : `docker compose up -d --build`
  4. Accède au site via `http://IP_DU_SERVEUR:5000`

## Gérer le site sans coder (guide pour toi)
- Ouvre `https://ton-site.url/login` et connecte-toi avec le mot de passe `ADMIN_PASSWORD` que tu as défini.
- L'admin te permet de modifier : titre, sous-titre, concept, objectif, services (en JSON simple). Tu peux aussi téléverser un logo.
- Pour modifier les textes complexes, copie-colle et remplace. Si tu veux ajouter/supprimer un service, le champ `Services (JSON)` est un tableau JSON ; si tu veux, je peux te fournir un petit éditeur JSON-friendly.

## CI (optionnel)
- Le workflow GitHub Actions construit une image Docker et la pousse sur Docker Hub. Pour l'utiliser :
  - Paramètres GitHub > Secrets > ajoute `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN` (ou mot de passe).
  - A chaque push sur `main`, GitHub Actions mettra à jour l'image sur Docker Hub.

---
## Besoin d'aide pas-à-pas
Si tu veux, je peux :
- T'expliquer pas à pas comment créer le dépôt GitHub et uploader les fichiers (en te donnant chaque bouton à cliquer). 
- Fournir un `Dockerfile` alternatif ou une intégration avec Netlify/Strapi.
- Générer un paquet prêt pour un fournisseur spécifique (ex: instructions précises Render).
