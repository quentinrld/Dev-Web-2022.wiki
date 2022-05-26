# Architecture 

![Schéma architecture](https://user-images.githubusercontent.com/94972132/158161385-08d4171b-d368-4924-a18f-9bf9925254f4.png)

Notre architecture web est composée de deux parties principales: la partie Frontend qui se présente aux utilisateurs dans leur navigateur et la partie backend qui est sur un serveur.

Dans le serveur il y aura la base de données des informations utilisateurs et les fichiers du site web, c'est à dire le code HTML, le code CSS, le Node.js et les images.

Quand un utilisateur arrive sur le site web, tous les fichiers sont demandé par des requêtes serveurs et renvoyé sur le support que l'utilisateur utilise.

Les utilisateurs n'ont pas un accès direct à la base de données sauf pour les super administrateurs qui eux ont accès à toutes les bases de données directement via des requêtes spécialement réservées aux responsables de l'asbl.

# Backend

Node JS

1. Justification du choix 

Le Node.js est un framework découlant de javascript pour la backend d'un site ou d'une application web.

Nous allons privilégier l'utilisation de Node.

### Avantages :

* Une des raisons est que Node.js nous permet une grande flexibilité avec le frontend puisque c'est du javascript. On a donc besoin de moins de ressources et nous pouvons avoir une meilleur compréhension entre nous car le frontend et le backend seront basé sur la même type de syntaxe.

* Il nous promet aussi de bonnes performances et une bonne réactivité d'exécution.

### Inconvénients :

* Node.js fonctionne en single thread, ce qui signifie que si il y a un long calcul en cours cela bloque les autres demandes qui suivent.

* Node.js découle de javascript et donc même si il peut communiquer avec le hardware, il n'est pas le plus performant dans ce domaine.

## Comparatif : 

### Python

Python est un langage avec une syntaxe simple et facile à mettre en place rapidement. Seulement en terme de performances, ce n'est pas aussi réactif que le le Node.js. Python est aussi mieux pour le multi-threading mais dans le cadre de notre site, nous pouvons nous en passer puisque il n'y aura quasi aucun calcul complexe et tout se passera avec des requêtes simples.

### PHP

PHP est un langage qui a fait ses preuves et est très bien rôdé aujourd'hui. Seulement les fondements du PHP datent d'il y a longtemps et son fonctionnement est adapté aux standards d'aujourd'hui mais pas forcément conçu pour le développement actuel. C'est pourquoi Node.js est préférable car il a été pensé pour le fonctionnement de nos machines actuelles.

**Source :**
* :https://www.youtube.com/watch?v=YB3-JCIYiUQ
* :https://www.smooth-code.com/articles/6-raisons-de-choisir-node-js
* :https://developer.mozilla.org/fr/docs/Learn/JavaScript/First_steps/What_is_JavaScript
* :https://www.simform.com/blog/nodejs-vs-php/#:~:text=While%20PHP%20is%20a%20scripting,for%20an%20array%20of%20projects.


2. Organisation du code

![Capture d’écran 2022-03-28 124219](https://user-images.githubusercontent.com/71373028/160384819-3aa02d8d-60ac-4ad6-b3d0-7c6205b511a2.jpg)

```
.
├── node_modules
├── package-lock.json
├── package.json
├── src
│   ├── api
│   │   ├── controllers
│   │   ├── helpers
│   │   │   └── http.rest
│   │   ├── middelwares
│   │   ├── routes
│   │   ├── services
│   │   └── validations
│   ├── config
│   └── index.js
└── tests
```

3. Diagramme de classes UML

[Diagramme UML](https://github.com/quentinrld/Dev-Web-2022/blob/main/doc/UML%20ASBL.jpg)

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MySQL

1. Justification du choix : 

Pour notre projet, nous avons besoin d’une base de donnée relationnelle ce qui nous permet déjà d’exclure les bases NoSQL comme MongoDB, Apache Cassandra et Redis. Maintenant, comparons deux grosses bases de données SQL qui sont MariaDB et MySQL toute deux étant bien connue et développé par la même structure, MySQL est la plus utilisée des deux malgré certaines fonctionnalités payante, comparé a MariaDB qui a de nombreuses fonctionnalités gratuite supplémentaire grâce à sa grande communauté qui amène de nouvel possibilité. Dans notre projet, nous allons utiliser MySQL en nous laissant la possibilité de migré vers MariaDB ce qui est impossible dans l'autre sens.


2. Diagrammes

* [diagramme database](https://github.com/quentinrld/Dev-Web-2022/blob/main/doc/image_2022-03-16_184819.png)
* [Texte expliquant les diagrammes](https://github.com/quentinrld/Dev-Web-2022/blob/main/doc/explication%20DB.pdf)


# Frontend 

**[Vue.js]**

1. Justification du choix du Framework JS:

On a choisie vue parce que c'est un langage neuve qui monte fortement en popularité depuis les derniers temps et possible que d'ici quelques années il dépasse le react. Le langage est également pas produit par une grande entreprise du coup il à pas de mises à jour poussées constamment même si celles-ci ne sont pas toujours judicieuses.
Vue est un bon Framework qui permet de construire des petits modules facilement intégrables dans des sites ce qui pour notre projet est utile vu qu'il sera composé de beaucoup de petit modules intégré dans plusieurs pages différentes.
Vue permet aussi de facilement adapter les affichages différents qui occurrent entre pc et Gsm, ce qui sera exploité dans notre site.

2. Justification du choix pour la mise en œuvre du CSS (Framework?)
On emploie du scss ainsi que les différents éléments vue qui permettent de styliser le site ainsi que les éléments de style intégré dans vue. Nous n'employons pas de Framework css parce que nous ne trouvons pas que c'est nécessaire, vue que notre site à un look simple.

3. Organisation du code

La présentation de la gestion du code source se trouve au dessus avec la gestion du code backend.

4. Apparence


![navOpacite](https://user-images.githubusercontent.com/64025269/159253997-693a99a7-94bf-4cd2-b4ba-775d10b78cfb.PNG)
![navScroll](https://user-images.githubusercontent.com/64025269/159254004-c981579f-a24d-44be-a588-40dc2e834799.PNG)
![navGSMSideBar](https://user-images.githubusercontent.com/64025269/159254011-47b587ee-8966-4e35-820c-507971de9782.PNG)
![Capture_decran_2022-05-26_191731](https://user-images.githubusercontent.com/64025269/170542160-cbe2f7c2-e50d-4476-9027-d4876e5177dc.jpg)
![Capture_decran_2022-05-26_191822](https://user-images.githubusercontent.com/64025269/170542171-51bdd059-5d0b-43da-b3a6-5501c4287727.jpg)
![Capture_decran_2022-05-26_191844](https://user-images.githubusercontent.com/64025269/170542184-8b385888-8bd2-4d17-997e-391a39772a8a.jpg)
![Capture_decran_2022-05-26_191915](https://user-images.githubusercontent.com/64025269/170542187-00d9b177-104f-427a-a373-dabd6f2d4fef.jpg)

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]

La site fonctionne sur base de "views" qui sont des éléments appartenant à vue, plus précisément au vue-router. Ces différents views sont les pages composants le site. Elles sont toutes appelé lors du premier appel du site et chargé à ce moment la, cela permet à une navigation rapide entre les différentes parties du site. L'utilisateur peut naviguer entre les différentes pages du site grâce à la navbar se situant en haut du site ou sur le cote après déploiement en actionnant l'hamburger au dessus du site si il navigue depuis un Gsm.

Il y a également des boutons intégré dans les pages qui permettent de naviguer plus loin dans le site depuis une page plus générale qui est composé de plusieurs éléments. La navigation est identique que celle de la navbar à travers le vue-router. En principe l'utilisateur ne devrait pas avoir besoin de plus de 3 clics pour atteindre la destination qu'il désire.

Les donnes de la base de données sont affiché sur la page à son démarrage. En effet pour la majorité des données à afficher sur la page ce sont des données générales qui sont invariables sauf si le responsable du site désire les changer. Les seules données dépendantes de l'utilisateur est la création de son compte et son identification sur le site. Dans quel cas lors de la création du site il envoye ses données dans la DB en actionant le bouton de création de compte.


