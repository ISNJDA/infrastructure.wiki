# Introduction

Nous allons a présent explorer les fonctions multimédia de Kivy, telles que la lecture de videos ou de sons. Lire des fichiers sons et surtout vidéos demande l’accès a des ressources conséquentes, les ordinateurs, téléphones portables modernes et même le Raspberry Pi integrent un co-processeur graphique, un processeur spécialisé dont la seule tache est de décoder des informations vidéo et de les afficher sur un écran haute définition.

Evidemment, chaque architecture et chaque fabricant de matériel informatique fournit une implémentation différente se reposant sur des standards différents. Si nous devions écrire une application multimédia pour un iPhone, un téléphone Android ou encore un Raspberry Pi, nous devrions écrire trois applications différentes dans un langage différent.

Kivy offre la possibilité de réaliser des applications multimédia, faisant appel au décodage de vidéos ou de sons, sans devoir modifier son code. Kivy se repose pour cela sur la bibliothèque opensource GSTREAMER qui peut décoder des fichiers multimédia dans une multitude de formats (MPEG, AVI, MOV, OGG, MP3 etc...) et fournit une interface Python très simple pour contrôler GSTREAMER.



# References

* [GSTREAMER](http://gstreamer.freedesktop.org/features/) - Bibliotheque multimedia portable