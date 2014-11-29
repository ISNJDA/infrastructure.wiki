# Notes de preparation

## Mise en place de l'infrastructure

* Une machine serveur - systeme de fichier
* Deux raspberry PI avec acces internet par Ethernet
* Ecrans + PC pour les eleves
  * VNC Client
* Un ecran (ou videoprojecteur) et un adaptateur HDMI vers VGA pour installation des RASPBERRY PIs 
* Installation de Syncthing sur le serveyr de fichier et les raspberry PI


## Echange de contenu

* [Pulse](https://ind.ie/pulse/) (auparavant intitulé [SyncThing](http://syncthing.net/) est une plateforme de synchronisation type Cloud, open source, sécurisée, ultra-simple. Il fonctionne comme Dropbox, mais sans la nécessité d'un serveur centralise (il peut donc fonctionner en point a point, sur un Wifi local).
  * **Pulse** fonctionne sur Windows / Linux en mode desktop, mais aussi sur Raspberry Pi, et sur Android.
  * Les médias et contenus présents dans un node Pulse sont automatiquement propagés entre les participants. En l'occurrence, les téléphones portables participants au node Pulse.
* La visionneuse est un simple Media Renderer (écrit en Python d'abord puis a terme en HTML/Phonegap) avec accès au système de fichier local synchronisé avec **Pulse**. Elle surveille les mises à jour et lit automatiquement tout nouveau contenu rendu disponible.

## Visionneuse de media

La visionneuse de média est une simple boucle qui surveille un répertoire sur le système de fichier local, généré au vol une PLAYLIST (ou exploite une PLAYLIST existante, mise a jour sur le systeme de fichier) et joue le contenu en faisant appel a un MEDIA PLAYER local (e.g. DBUS + GSTREAMER, VLC etc...).

Dans un premier temps, la visionneuse peut être implémentée en Python comme une application desktop traditionnelle, avec interface DBUS pour invoquer un média player - cela permet de lire des sons et vidéos, mais pas de contenu interactif type animation HTML ou mini-application HTML (e.g. Twitter feed, météo, affichage d'un calendrier public Google etc...).

Dans un deuxième temps, la visionneuse peut être implémentée en HTML avec Phonegap (donc, en Python avec PyJS, ou en HTML5 + Javascript) et utiliser Phonegap pour invoquer le media player, mais aussi un navigateur HTML. Cela permet le visionnage de contenu interactif en HTML / Javascript. Cela permet aussi de faire tourner la visionneuse sur un terminal mobile (Smartphone).


## Développement du contenu ( basse priorité)

:warning: Voici des options pour la génération de contenu - mais le plus simple reste de generer du contenu a l'aide d'un smartphone, donc pour l'instant, pas une priorité.

* SONIC PI - environnement de programmation sonore - mais ca ne fonctionne que sur le Raspberry Pi
* SCRATCH - réalisation d'animations en Scratch avec conversion vers format vidéo - ou visionneuse Scratch FLASH (nécessite Flash Player)
* LibreOffice - conversion possible d'une présentation type slideshow avec animations vers HTML 5 + Animations CSS ?
* Application Web GUI - http://pyjs.org/ avec un packaging OPENSOCIAL
* Blockly - environnement Google de programmation comme Scratch, qui produit du code Python et Javascript - https://code.google.com/p/blockly/
  * Blockly Games - un environnement de programmation pour jouer a des jeux de programmation tres simples
  * Made With Code - des projets Blockly tres simples pour apprendre les bases de la programmation - faire une GIF animee, programmer un bracelet 3D imprimable etc.. - https://www.madewithcode.com/projects
* SNAP - une version de SCRATCH en ligne
* Reveal JS - self-contained HTML animated presentations (https://github.com/hakimel/reveal.js)

## Protocoles et standards

* UPnP - Python
* Alljoyn (D-BUS with Peer to Peer capabilities)
* GSTREAMER - GMediaRenderer
* Phonegap multimedia support
* Unmanaged Internet Architecture (http://pdos.csail.mit.edu/uia/) - MIT-based project for ad-hoc content sharing - (https://github.com/berkus/mettanode) is an example implementation.
* WebDAV
  * Milton.io - Implementation WebDAV fonctionnant a partir d'annotations Java
    * A fork of Milton before it went commercial ? : (https://github.com/pymonger/milton)
  *  Simple Servlet 2.5 WebDAV implementation (https://github.com/zinal/webdav-simple)
* Mesh low-power networking that is Arduino compatible - https://pinocc.io/

## Plateformes équivalentes

* ArkOS (http://arkos.io) - un système d'exploitation Linux pour le Raspberry PI qui offre une plateforme de développement de contenu décentralisée (données personnelles, synchronization cloud, blogging) - il faut cependant écrire des plugins, et aucun système n'est propose pour visionner du contenu.
* BuddyCloud (http://buddycloud.com/) - offre une base similaire a Pulse, ainsi que des protocoles décentralisés de Chat, File Push, Notifications... basé sur XMPP
* MOVIM (https://movim.eu/) a decentralized offline-capable social network.
* Share-IT (https://github.com/ShareIt-project/ShareIt) - Système de partage décentralisé sur un navigateur web.
* Syncany - Plateforme de synchronization Java avec support pour WebDAV, SFTP, Openstack Swift + support pour l'encryption des fichiers (https://github.com/syncany/syncany)
* Hoodie (http://hood.ie) - Plateforme NodeJS offline-first pour le developpement d'applications web decentralisees
* Unhosted (https://unhosted.org/getting-started/) - guidelines for decentralized web development 
* Oasis Javascript sandboxing - https://github.com/tildeio/oasis.js - embedding untrusted content as IFRAME or Webworker with granular trusted permissions.