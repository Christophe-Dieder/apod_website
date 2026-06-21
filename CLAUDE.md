# Conventions Git

## Commits
- Format : conventional commits (feat:, fix:, refactor:, chore:, docs:)
- Sujet : impératif, max 72 caractères
- Toujours me montrer le diff et proposer un message avant de committer

## Branches
- Nommage : feat/description-courte, fix/numero-issue-description
- Ne jamais committer directement sur main

## Pull Requests
- Section "Changes" avec des puces
- Lier le ticket Jira/Linear dans la description

---

# Contexte du projet

## Description
Site web PHP qui consomme l'API NASA Astronomy Picture of the Day (APOD).  
Il permet aux utilisateurs de consulter l'image astronomique du jour et, une fois connectés, de rechercher les images d'une date passée.

## Stack
- PHP (sans framework), MySQL via PDO
- Bootstrap 5 (CDN)
- API NASA APOD — `DEMO_KEY` par défaut (30 req/heure, limitée)
- Pas de système de build (pas de Composer, npm, etc.)

## Architecture
- Pas de MVC : chaque page PHP est autonome et inclut header/footer
- `index.php` → page d'accueil, image du jour via fetch JS → `get_apod.php`
- `profil.php` → page profil + formulaire de sélection de date (utilisateurs connectés uniquement)
- `get_apod.php` → proxy PHP vers l'API NASA, lit `$_SESSION['choix']` pour la date
- `submit_*.php` → handlers de formulaires, redirigent via `redirectToUrl()`
- `config/database_const.php` → constantes BDD (ne pas versionner les credentials réels)

## Base de données
- Table principale : `people` (id, name, email, score, password)
- D'autres tables existent — schéma complet non documenté dans le code
- Connexion PDO dans `database_connection.php`, constantes dans `config/database_const.php`
- Attention : les mots de passe sont stockés et comparés en clair (pas de hashing)

## Contraintes métier importantes
- Les dates APOD valides vont du **16 juin 1995** à aujourd'hui (validé dans `functions.php`)
- La clé API est `DEMO_KEY` → ne pas faire de tests en boucle pour éviter le rate limit
- Le dossier `uploads/` doit exister pour que le formulaire de contact fonctionne
- Seuls les fichiers jpg, jpeg, gif, png < 1 Mo sont acceptés en upload

## Points d'attention
- `variables.php` contient encore un tableau `$recipes` hérité d'un projet précédent (site de recettes) — ignoré dans le flux APOD
- `body.php` est un vestige du projet recettes, non utilisé dans le site APOD
- Les sessions sont gérées manuellement : `$_SESSION['LOGGED_USER']`, `$_SESSION['choix']`, `$_SESSION['LOGIN_ERROR_MESSAGE']`
