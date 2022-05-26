# Choix du serveur d'hébergement

Nous avons choisi d'héberger le serveur sur SQL pour une configuration matérielle de 50 machines, le prix quant à lui serait de 1349 euros annuel.
Si le client veut prendre une licence de plus d'un an, il est également possible d'acheter une licence de 3 ans ou même 5 ans avec une réduction.

Ces licences fournissent un serveur coeur mais également un serveur de backup en cas de crash sans frais supplémentaire.

Voir les offres ci-jointes: https://www.paessler.com/fr/prtg/pricing?gclid=CjwKCAjwyryUBhBSEiwAGN5OCNTbWvYS8HCu_zD9CGST8F0zpGu_YxWUODbFukFFs1p2WCF8Fmi3whoC_ycQAvD_BwE

L'avantage de ce choix est que le paiement est unique donc les seuls frais à rajouter seront les frais de maintenance de la structure.
# Technique de déploiement


![image](https://user-images.githubusercontent.com/92713802/170548498-f0831ab7-34f1-41e4-9e30-c96544dae33a.png)

Le serveur communique avec le site web par le biais de L'API en node.js

Le code peut-être modifié par le biais des différentes interfaces misent à la disposition de l'utilisateur ou des administrateurs sur le site comme par exemple la modification de mots de passe, d'adresses ou d'autres données personnels mais également les différents tableaux représentatifs des cours donnés par l'ASBL.

Ces modifications sont alors transmises à la DB qui se mettra à jour automatiquement via l'API. 
Hors mis node.js nous utilisons également javascript pour transmettre ces données.