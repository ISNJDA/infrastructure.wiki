# Notes de preparation

## Mise en place de l'infrastructure

* Une machine serveur - systeme de fichier
* Deux raspberry PI avec acces internet par Ethernet
* Ecrans + PC pour les eleves
  * VNC Client
* Un ecran (ou videoprojecteur) et un adaptateur HDMI vers VGA pour installation des RASPBERRY PIs 
* Installation de Syncthing sur le serveyr de fichier et les raspberry PI


## Echange de contenu

* [SyncThing](http://syncthing.net/) est une plateforme de synchronisation type Cloud, open source, sécurisée, ultra-simple. Il fonctionne comme Dropbox, mais sans la nécessité d'un serveur centralise (il peut donc fonctionner en point a point, sur un Wifi local).
  * SyncThing fonctionne sur Windows / Linux en mode desktop, mais aussi sur Raspberry Pi, et sur Android.
  * Les médias et contenus présents dans un node SyncThing sont automatiquement propagés entre les participants. En l'occurrence, les téléphones portables participants au node SyncThing.
* La visionneuse est un simple Media Renderer (écrit en Python d'abord puis a terme en HTML/Phonegap) avec accès au système de fichier local synchronisé avec SyncThing. Elle surveille les mises à jour et lit automatiquement tout nouveau contenu rendu disponible.

## Visionneuse de media

La visionneuse de media est une simple boucle qui surveille un repertoire sur le systeme de fichier local, genere au vol une PLAYLIST (ou exploite une PLAYLIST existante, mise a jour sur le systeme de fichier) et joue le contenu en faisant appel a un MEDIA PLAYER local (e.g. DBUS + GSTREAMER, VLC etc...).

Dans un premier temps, la visionneuse peut être implémentée en Python comme une application desktop traditionnelle, avec interface DBUS pour invoquer un media player - cela permet de lire des sons et videos, mais pas de contenu interactif type animation HTML ou mini-application HTML (e.g. Twitter feed, meteo, affichage d'un calendrier public Google etc...).

Dans un deuxième temps, la visionneuse peut être implémentée en HTML avec Phonegap (donc, en Python avec PyJS, ou en HTML5 + Javascript) et utiliser Phonegap pour invoquer le media player, mais aussi un navigateur HTML. Cela permet le visionnage de contenu interactif en HTML / Javascript. Cela permet aussi de faire tourner la visionneuse sur un terminal mobile (Smartphone).


## Développement du contenu ( basse priorite)

:warning: Voici des options pour la generation de contenu - mais le plus simple reste de generer du contenu a l'aide d'un smartphone, donc pour l'instant, pas une priorité.

* SONIC PI - environnement de programmation sonore - mais ca ne fonctionne que sur le Raspberry Pi
* SCRATCH - réalisation d'animations en Scratch avec conversion vers format vidéo - ou visionneuse Scratch FLASH (nécessite Flash Player)
* LibreOffice - conversion possible d'une présentation type slideshow avec animations vers HTML 5 + Animations CSS ?
* Application Web GUI - http://pyjs.org/ avec un packaging OPENSOCIAL
* Blockly - environnement Google de programmation comme Scratch, qui produit du code Python et Javascript - https://code.google.com/p/blockly/
  * Blockly Games - un environnement de programmation pour jouer a des jeux de programmation tres simples
  * Made With Code - des projets Blockly tres simples pour apprendre les bases de la programmation - faire une GIF animee, programmer un bracelet 3D imprimable etc.. - https://www.madewithcode.com/projects
* SNAP - une version de SCRATCH en ligne

## Protocoles et standards

* UPnP - Python
* Alljoyn (D-BUS with Peer to Peer capabilities)
* GSTREAMER - GMediaRenderer
* Phonegap multimedia support





