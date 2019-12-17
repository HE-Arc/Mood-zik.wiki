# Objectifs
## Principaux
* Interface utilisateur responsive et user-friendly
* Base de données complète
* Gestion des profils(création/modification du profil)
* Création de posts
* Fil d'actualité
* Tri du fil

## Secondaires
* Administration
   * Modération de posts
   * Gestion des utilisateurs
* Création de compte avec Google
* Système d'appréciations (like/dislike)

# Fonctionnalités
* Création d'un compte/connexion-déconnexion
* Visualiser les posts sur la page principale
* Trier les posts par tendance, nouveauté, etc...
* Ecouter les extraits sur chaque post
* Créer un post (utilisateur connecté uniquement)
* Visualisation du profil d'un utilisateur (avec stats)

# Respect des objectifs
## Objectifs réalisés
* Visualisation des posts par utilisateur
* Base de données OK
* Création de comptes/connexions-déconnexions
* Ecoute d'extraits de musiques via Spotify

## Objectifs atteints partiellement
* Recherche de musiques dynamique directement via Spotify
   * Pas possible -> musiques directement dans la base de données
* Gestion de comptes 
   * Nous aurions voulu réaliser un système d'administration afin de permettre à un admin d'ajouter des musiques directement depuis l'interface
## Objectifs non-atteints
* Site responsive
* Système d'appréciation + tri du fil d'actualité en fonction

# Points à améliorer
### Design
* Le rendre responsive
* Design actuel assez peu élaboré -> modifier en fonction des idées vues lors du WorkShop sur le web design
### Fonctionnalités
* Possibilité pour un utilisateur d'avoir plusieurs playlists
* Modifications des profils
* Profils plus complets (Icone utilisateur, description, etc...)
* Possibilité de voir les playlists des autres utilisateurs
### Code
* Accès au bases de données (pas terrible) -> utiliser Eloquent
* Moins de code métier dans les contrôleurs 
### Bugs
**Problème**
* Lors de l'ajout d'un post, le champ de sélection de la musique doit contenir une musique étant dans la base de donnée sinon crash
**Solution** (de dernière minute)
* Le bouton d'ajout est bloqué si le champ ne correspond pas à une musique.
* Blocage du bouton fait en JS avec un event listener sur le champ réajissant au focus du champ (il est possible de devoir jouer avec le focus du champ afin de pouvoir ajouter un post)