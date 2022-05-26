# Qualité du code

[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]

# Bilan global de la réalisation

## Historique des fonctionnalités

[Descriptions des fonctionnalités réalisées aux différentes étapes du projet (ex : MVP, sprint 1, ...), type "release notes"]

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

## Bugs résiduels / dette technique

- l'accès aux donnés de son compte lorsqu'on est connecter : difficulté a récupérer uniquement les donnés de l'utilisateur loguer
- modification directement sur le site : même problème que de savoir qui modifie ses donnés

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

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
