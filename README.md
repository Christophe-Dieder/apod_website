# APOD Website

Site web PHP utilisant l'API [Astronomy Picture of the Day (APOD)](https://apod.nasa.gov/apod/astropix.html) de la NASA.

## Fonctionnalités

- **Accueil** : affiche automatiquement l'image astronomique du jour
- **Profil** : les utilisateurs connectés peuvent consulter l'image d'une date au choix (entre le 16 juin 1995 et aujourd'hui)
- **Authentification** : connexion / déconnexion via sessions PHP
- **Contact** : formulaire avec upload de captures d'écran (jpg, jpeg, gif, png — max 1 Mo)

## Stack technique

- PHP (sans framework)
- MySQL via PDO
- Bootstrap 5 (CDN)
- API NASA APOD — clé `DEMO_KEY` par défaut (30 req/heure)

## Prérequis

- PHP 8+
- MySQL
- Serveur web (Apache, Nginx ou serveur PHP intégré)

## Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/Christoph-eur/apod_website.git
   cd apod_website
   ```

2. Configurer la connexion base de données dans `config/database_const.php` :
   ```php
   const DB_DSN      = "mysql:host=localhost;dbname=votre_bdd";
   const DB_USERNAME = "votre_user";
   const DB_PASSWORD = "votre_mot_de_passe";
   ```

3. Créer le dossier `uploads/` (nécessaire pour le formulaire de contact) :
   ```bash
   mkdir uploads
   ```

4. (Optionnel) Remplacer `DEMO_KEY` par une vraie clé API NASA dans `get_apod.php` pour lever la limite de taux.

## Structure du projet

```
apod_website/
├── config/
│   └── database_const.php     # Constantes de connexion BDD
├── index.php                  # Page d'accueil — image du jour
├── profil.php                 # Profil utilisateur + recherche par date
├── contact.php                # Formulaire de contact
├── login.php                  # Formulaire de connexion (inclus dans profil.php)
├── logout.php                 # Déconnexion et redirection
├── get_apod.php               # Proxy vers l'API NASA APOD
├── submit_login.php           # Traitement de la connexion
├── submit_contact.php         # Traitement du formulaire de contact
├── submit_choix_image.php     # Traitement du choix de date
├── database_connection.php    # Connexion PDO
├── variables.php              # Chargement des utilisateurs depuis la BDD
├── functions.php              # Fonctions utilitaires (validation dates, redirect…)
├── header.php                 # Navigation Bootstrap
└── footer.php                 # Pied de page
```

## Crédits

Images et données astronomiques fournies par [NASA APOD](https://apod.nasa.gov/).  
© 2025 [Christophe Dieder](https://christophedieder.framer.website/)
