# Architecture 

![Schéma architecture](https://user-images.githubusercontent.com/94972132/158161385-08d4171b-d368-4924-a18f-9bf9925254f4.png)

Notre architecture web est composée de deux parties principales: la partie Frontend qui se présente aux utilisateurs dans leur navigateur et la partie backend qui est sur un serveur.

Dans le serveur il y aura la base de données des informations utilisateurs et les fichiers du site web, c'est à dire le code HTML, le code CSS, le Node.js et les images.

Quand un utilisateur arrive sur le site web, tous les fichiers sont demandé par des requêtes serveurs et renvoyé sur le support que l'utilisateur utilise.

Les utilisateurs n'ont pas un accès direct à la base de données sauf pour les super administrateurs qui eux ont accès à toutes les bases de données directement via des requêtes spécialement réservées aux responsables de l'asbl.

# Backend

Node JS

1. Justification du choix 

Nous allons privilégier l'utilisation de Node.

Une des raisons est que Node.js nous permet une grande flexibilité en travaillant via React nous pourrons incorporer notre frontend sans problème.

Il nous promet aussi une grande efficacité et rapidité d'exécution ainsi que la possiblité d'effectuer des tâches complexes, dynamiques grâce à ses fondements basés sur le Javascript.
* Source : 
* :https://www.smooth-code.com/articles/6-raisons-de-choisir-node-js
* :https://developer.mozilla.org/fr/docs/Learn/JavaScript/First_steps/What_is_JavaScript


2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

https://github.com/quentinrld/Dev-Web-2022/blob/main/doc/UML%20ASBL.jpg

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MySQL

1. Justification du choix : 
Etant donné notre utilisation d'une base de donnée relationnelle pour pouvoir relier les donnée utilisateur a leurs activités les base de donnée comme mongoDB ne fonctionne pas avec nos besoin 

2. Diagrammes

https://github.com/quentinrld/Dev-Web-2022/blob/main/doc/database%20asbl.jpg
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]