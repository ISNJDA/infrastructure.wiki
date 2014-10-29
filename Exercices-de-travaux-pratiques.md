# Introduction

Le but des exercices travaux pratiques consiste à préparer les composants de la visionneuse. Afin de pouvoir lire des médias et aussi créer une visionneuse fonctionnelle, il faut :

* Pouvoir détecter tous les fichiers présents dans un dossier.
* Comprendre le contenu des fichiers afin de savoir comment les jouer (vidéo, audio, application web).
* Collecter des métadonnées sur ces fichiers afin de pouvoir afficher des informations complémentaires (la durée de la vidéo ou du segment audio, le nom de son auteur, sa date etc...).
* Agréger toutes ces informations dans un format facilement exploitable pour plus tard.
* Déclencher la lecture des fichiers automatiquement par DBUS.

Au cours de ces exercices nous allons donc construire un prototype complet.

# Exercices sur les systèmes de fichiers

## Liste des fichiers dans un dossier

### Exercice 1