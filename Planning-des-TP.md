# Travaux pratiques pour l'apprentissage de Python

* Programmation évènementielle, avec TkInter, puis PYJS
  * Créer un widget, y associer une routine de gestion d'évènement
     * Un bouton avec un Click Handler
     * Une surface type canevas, avec gestion des déplacements du curseur de la souris
     * Un champ texte, qui mis a jour, déclenche un calcul
     * Créer un Layout, qu'est ce qu'un LAYOUT ?

## Les systemes de fichiers, les types MIME, DBUS
* Interaction avec le système de fichier local
  * Lire le contenu d'un répertoire
  * Détecter le contenu d'un fichier (contenu MIME par exemple)
  * Qu'est ce qu'un MIME TYPE ?
* Interaction avec le système d'exploitation pour lire un fichier
  * Obtenir programmatiquement du système d'exploitation une application susceptible de lire le fichier (Acrobat pour PDF, VLC ou GSTREAMER pour une vidéo etc...).
  * Invoquer une application programmatiquement par DBUS / Python
  * Commander la lecture d'un média ou d'une playlist programmatiquement (DBUS + GStreamer pour lire une vidéo, arrêter la lecture, passer au média suivant)

## Les formats de donnees textuels

* JSON et YAML
* Sérialisation et Désérialisation en Python.
* Conversion de structures de données en Python vers JSON/YAML et vice-versa.

## Les appels HTTP en Python

* Télécharger des images et des pages en HTML.
* Faire des appels de procedure distants par HTTP avec REST.
# Travaux pratiques pour l'apprentissage de Pulse (ex. SyncThing)

* Installation de Pulse (ex. SyncThing)
  * Installer Pulse (https://ind.ie/pulse/) sur un systeme Windows / Linux / Android
  * Configurer un Node via l'interface de configuration web
  * Rejoindre un Node
* Integration Python / Pulse par HTTP
  * Générer / Mettre a jour une configuration Pulse
  * Demarrer / Arreter la synchronisation
  * Détecter si un fichier est complètement synchronisé / prêt à être lu par exemple.

# Travaux pratiques sur la programmation HTML

* Introduction au Javascript
  * Comparaison Python / Javascript
  * Programmation evenementielle en Javascript
  * Utilisation de PyJS pour eviter de programmer directement en Javascript
* Conversion d'un TP TKINTER en PyJS
  * Créer un widget, y associer une routine de gestion d’événement
     * Un bouton avec un Click Handler
     * Une surface type canevas, avec gestion des déplacements du curseur de la souris
     * Un champ texte, qui mis a jour, déclenche un calcul
     * Créer un Layout, qu'est ce qu'un LAYOUT ?
  * Générer une application web avec PyJS / Comparaison d'une application Web avec une application Desktop (cybersecurite, interaction, accès aux fonctions natives, restrictions de cross-domain etc...)
* Introduction a Phonegap / Apache Cordova
  * Créer une application mobile multiplateforme (par exemple, Android sans utiliser Java / C++, iOS sans utiliser Objective-C, Nokia Symbian sans utiliser J2ME)
  * Accès aux fonctions natives du terminal (e.g. lecture de média, géolocalisation)
  * Création d'une application qui indique où dans le monde se situe le téléphone portable.
  * Création d'une application qui affiche le TOP 5 des numéros les plus appelés, avec affichage du contact dans le répertoire du téléphone.

# Phase Project 1 : création d'une visionneuse avec PyJS Desktop

PyJS desktop permet de créer une application desktop, avec accès aux fonctions Python natives.
* Création d'une boucle de surveillance d'un folder local, en quête de nouveaux fichiers média à lire.
* Invocation d'un lecteur média approprié pour le nouveau fichier détecté.
* Installation de la visionneuse sur un Raspberry Pi connecté à un écran HDMI.

# Phase Projet 2 : création d'une visionneuse avec PyJS + Phonegap
Plus compliqué, car Phonegap doit demander les accès à l'utilisateur, par contre lire des médias est plus simple car pas besoin d'utiliser DBUS, un appel en Javascript suffit.
* Création d'une boucle de surveillance d'un folder local, en quête de nouveaux fichiers média à lire.
* Invocation d'un lecteur média approprié pour le nouveau fichier détecté.
* Installation de la visionneuse sur un terminal mobile.

# Phase Projet 3 : intégration de la visionneuse avec SyncThing
A explorer, comment connecter Phonegap et SyncThing (à priori, avec le système de fichier. Mais comment savoir quel média est disponible en lecture, par exemple est ce qu'une vidéo est disponible ou juste téléchargée à moitié ?)

