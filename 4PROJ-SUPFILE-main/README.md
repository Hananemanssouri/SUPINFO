# SUPFile

Projet 4PROJ SUPINFO - Application de stockage cloud.

## C'est quoi ?

Une app web pour stocker ses fichiers en ligne, comme Google Drive. Chaque utilisateur a 30 Go d'espace.

## Comment lancer ?



1. Configurer le backend

cp backend/.env.example backend/.env

2. Lancer avec Docker

docker compose up --build

3. Ouvrir http://localhost:3000

## Stack technique

- Frontend : React + Vite + Tailwind
- Backend : Node.js + Express + Sequelize
- BDD : MySQL
- Conteneurisation : Docker

## Fonctionnalités

- Créer un compte / se connecter (+ Google et GitHub)
- Uploader des fichiers
- Créer des dossiers
- Renommer, déplacer, supprimer
- Prévisualiser (images, PDF, vidéos, texte)
- Partager par lien
- Recherche
- Corbeille

## Auteur

Hanane MANSSOURI - SUPINFO 2025