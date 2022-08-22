# Choix du serveur d'hébergement

Nous avons choisi de déployé le site sur un VPS azure. Cela permet une première approche du site internet a moindre pris car le VPS coute moins de 10$ par mois. Pour commencer nous n'avons pas pris de nom de domaine personnalisé mais il est tout a fait possible de le faire directement sur la plateforme de gestion azure avec un pris variable en fonction du nom souhaité.

# Technique de déploiement

L'implémentation d'un déploiement continu aurais pu être un piste à approfondir mais nous avons manquer de temps et de connaissance pour le faire efficacement. Nous avons donc déployé le site web entièrement sur un vps azure dédier en suivant ces quelques étapes.

- premièrement cloner les github sur le VPS  `git clone https://github.com/quentinrld/Dev-Web-2022`    

Pour la partie frontend : 
 - Dans le dossier frontend, démarrer la parie frontend avec `npm run build`
 - Ce rendre dans le ficher dist créé avec la commande précédentes `cd dist` 
 - copier le dossier dist dans /var/www/html `cp -r * /var/www/html`

Pour la partie backend :  
 - Dans le dossier backend-api, créer l'image du programme grâce au Dockerfile `docker build . -t backend-image`
 - Exécuter l'image créé avant en reliant les différent port `docker run --name LesExtraimes -p 3000:3000/tcp -d backend-image`

Pour consulter le site : http://20.108.21.225:8080