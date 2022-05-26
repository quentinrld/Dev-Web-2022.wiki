# Description générale du projet

1. Contexte : 
Dans le cadre de la création d'une nouvelle ASBL sportive pour personne handicapée, son président souhaite avoir un site web pour pouvoir exposé ses activités et agrandir ses horizons.

2. Présentation du client et de son domaine d'activité : 
C'est un étudiant en tant que professeur d'éducation physique ainsi que coach sportif, sportif depuis très longtemps il a voulu permettre à tous d'accéder aux activités dans lesquels il prend du plaisir pour pouvoir le partager. 

3. Description du besoin : 
* Le site doit être représentatif des différentes activités proposé ainsi que de permettre au client de s'inscrire à certaine activités et d'en avoir les informations nécessaire, il doit également donner les information qu'une personne aurait besoin pour contacter directement les responsable.
* le site doit être intuitif pour l'utilisateur mais aussi pour les administrateur dans les menu de modification.
* selon les accès qui sont donné au personne, le site change légèrement 

4. Objectif / valeur ajoutée du projet pour le client : 
Créer un site web de zéro, le client n'ayant rien à l'heure actuelle ce site lui permettra de facilité ca gestion des activités et augmentera également ca communication sur ce que fais et propose son ASBL.  

5. Contraintes : 
* le site doit être accessible pour tout le monde 

# Contacts avec le client

1. Organisation des interactions : 
La première fois, le client a été contacter via un appel vidéo pour discuter du projet, ensuite les interaction suivante on été entre Quentin et lui, mais des futurs interaction en groupe sont a prévoir lors de grosse avancée 

2. Compte-rendu des contacts avec le client 15/02 : 
Nous avons discuter avec le client de ses attentes et objectifs pour son site web mais également de la manière dont nous allions avancer dans celui-ci.

3. Compte-rendu des contacts avec le client


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|  15/02       |  présentation du projet |  client content de l'idée du projet |
|  28/02       |  présentation des premier plan |  globalement satisfait, apporte son avis |
|  20/03       |  présentation des première fonction (console) et db | un peu perdu avec ca mais aime ce qu'il voit |
|  12/04       |  présentation de la maquette  |  ajustement avec le client |
|  30/04       |  présentation du début site sur base de la maquette  |  satisfais du travail effectuer jusque la  |
|  21/05       |  présentation des derniers avancement | globalement contant de ce qui a été mis en place même si le projet n'a pas su être mener a son terme   |



# [Backlog](https://github.com/quentinrld/Dev-Web-2022/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

[Explication de l'ergonomie de votre interface utilisateur, en référence aux principes vus au cours théorique]

L'interface utilisateur de notre site va être conçu d'une navbar qui va permet à l'utilisateur de naviguer de manière simple et efficace à travers les différentes parties/pages du site. La navbar sera conçu de manière à être responsive par rapport à l'appareil depuis lequel le site est consulté. La navbar comportera soit des liens direct vers les pages en question ou des menus déroulants avec plus de possibilités de navigation si nécessaire. Dans le cas d'un site consulté sur pc le barre de navigation se situera au dessus du site et le suivra au fur et à mesure que l'utilisateur scroll, dans le cas d'une consultation sur Gsm la barre ne contiendra qu'un bouton à actionner pour afficher une navbar sur le coté de l'appareil avec encore une fois les menus déroulants si nécessaire ou des liens direct si ceux si seront suffisants. Les liens seront sous titres de pages en un ou deux mots affin de ne pas sur compliquer la recherche des informations, mais de les centraliser avec un concept. La transition entre affichage Gsm peut être affiché sur pc en descendant en dessous d'un certain nombre de pixels de largeur, pour éviter de casser le site avec une navbar Gsm sur un site pc ou celle-ci ne serait plus refermable, un system de fermeture automatique à été implémenté pour éviter que l'utilisateur se retrouve dans une situation ou le site serait cassé et qu'il doive le recharger pour corriger l'erreur.

En ce qui concerne l'expérience utilisateur un certain nombre de transitions sur le site sont déja implémenté affin que l'utilisateur puisse voir que ces actions ont des effets et encore plus sont prévus. Pour le moment il y a des transitions sur la navbar celle-ci change de forme et de couleur une fois que l'utilisateur scroll à delà d'un certain point dans la page ainsi que une transition sur la couleur de l'élément de navbar sur lequel se situe le curseur de l'utilisateur, d'autres transitions sont implémenté sur Gsm la première est une rotation du logo qui permet l'ouverture de la navbar sur le coté du site. Une autre est un glissement de la navbar une fois que celle-ci est ouverte. D'autres transitions sont prévu d'être implémenté dans le futur comme un défilement d'éléments lors du scroll de l'utilisateur.


2. Design 

[Contraintes/choix du client, maquettes du site, polices/palettes choisies, ...] 

Le client n'a pas encore exprimé ses préférence en ce qui consiste des visuel du site, il veut d'abord voir une première conception du site totalement prévu par nous, pour le moment seul un logo (provisoire, possible qu'il change sous peu) nous à été fourni. Le client veux voir ce qu'on fait et garder ce qu'il aime bien avant de rajouter du sien.

le logo : 

![logo_asbl](https://user-images.githubusercontent.com/64025269/160384802-dee7be35-3f62-4d97-adcc-2eb4dc646f25.jpg)

Pour ce qui consiste de ce qu'on a prévu pour le site, nous employons une palette de couleurs neutre plus sombre vu qu'elle va faire ressortir plus le reste du site qui aurait des couleurs plus clairs principalement du bleu vu que celui-ci apparait dans le logo. Pour le moment on a pas défini de police à utiliser sur le site du coup on utilise une police arial standard qui est facilement lisible.

