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
* Message d'erreur 
** Exemple : lorsque l'utilisateur ne sélectionne pas la bonne musique, il est redirigé sur même page mais pas de message d'erreur
** Exemple: lorsque l'utilisateur ajoute un post déjà dans sa playlist, il est redirigé sur sa playlist (sans reajout du post), mais pas de message pour l'utilsateur
### Fonctionnalités
* Possibilité pour un utilisateur d'avoir plusieurs playlists
* Modifications des profils
* Profils plus complets (Icone utilisateur, description, etc...)
* Possibilité de voir les playlists des autres utilisateurs
### Code
* Accès au bases de données (pas terrible) -> utiliser Eloquent
* Moins de code métier dans les contrôleurs 
### Bugs
* Tous les bugs connus ont pu être réglés