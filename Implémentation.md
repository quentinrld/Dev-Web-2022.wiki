# Qualité du code

Nous avons essayé de garder une structure classique pour l'organisation d'un site web comme le nôtre. 

Les différentes fonctionnalités sont généralement codés dans des fichiers différents afin de voir plus clair dans le projet et de ne pas avoir un fichier avec beaucoup de lignes de code.

# Bilan global de la réalisation

## Historique des fonctionnalités

### 21 mars

Première version du backend

### 28 mars

Première version du frontend

### 3 avril

Organisation du squelette du backend

### 14 avril

Ajout des premières routes dans l'api

### 8 mai

Deuxième version du frontend

### 20 mai

Première fonctionnalité du site en place (du frontend par l'api vers la db)

### 21 mai

Ajout des routes '/users' de l'api

### 22 mai

Finalisation des routes '/users' et '/activities' de l'api

### 24 mai

Ajout d'une première version d'un système de création de compte et de login

### 26 mai

Mise en forme basique des pages

## Historique de conception

Nous avions au début voulu avoir le même package.json pour à la fois l'api et le frontend. Après réflexion nous avons plutôt opté pour séparer les package pour le frontend et le backend respectivement.

## Bugs résiduels / dette technique

- l'accès aux donnés de son compte lorsqu'on est connecter : difficulté a récupérer uniquement les donnés de l'utilisateur loguer
- modification directement sur le site : même problème que de savoir qui modifie ses donnés
- toutes les routes ne sont pas utilisés même si déjà en place dans l'api
- il n'y pas de système de session par utilisateur mis en place pour notamment garder en mémoire sur le navigateur les données de connexion

# Bilan des implémentations individuelles d'US

## Bilan [Roeland Quentin]

[Lien vers la description de l'US implémentée](https://github.com/quentinrld/Dev-Web-2022/issues/14)

Lors de l'implémentation de cette US qui consiste à récupérer les donnés essentielles des membres considérés comme administrateur dans l'ASBL, c'est à dire qu'ils sont au moins profs dans un domaine ou qu'ils organisent certaine activités, dans la base de donnés de celle-ci. J'ai tout d'abord du trouver un moyen de récupérer ces donnés dans la DB grâce à un SELECT. Quand, dans ma base de donné je récupérais ce que je voulais j'ai implémenter dans mon backend pour récupérer en JSON. De ce JSON j'ai créer un tableau qui boucle sur tout les éléments sélectionné pour avoir un tableau complet. Dans les données récupérer il y a les adresses mail des responsables qui sont écrites de façon a ce que lors du clic sur celle-ci, l'application mail s'ouvre directement.   
Enfin, j'ai commencer à implémenter un moyen de faire une recherche dans cette liste, malheureusement je ne suis pas arriver au terme de l'implémentation.

## Bilan [Geonet Antoine]

[Lien vers la description de l'US implémentée](https://github.com/quentinrld/Dev-Web-2022/issues/13)

Cette US consiste à afficher toutes les activités proposées par l'asbl. 

Il a donc fallu d'abord créer la table dans la base de données. Il y a 4 colonnes: actID(id unique par activité), actname(le nom de l'activité), actDesc(une description de l'activité) et placeID(l'id unique du lieu de l'activité).

Ensuite il a fallu faire la route de l'api pour pouvoir accéder à ces données. Le paramétrage de cette route est semblable aux autres routes de l'api.

Une fois la route faite il a fallu l'afficher dans le site en appelant la route qui reçoit en réponse un objet JSON avec toutes les activités. L'affichage se fait dans un tableau html simple en utilisant les fonctions de Vue. Le style est cependant très simpliste, c'est le point le moins abouti de cette US.

... 
