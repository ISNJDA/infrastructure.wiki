# Introduction

Nous allons a présent explorer les fonctions multimédia de Kivy, telles que la lecture de videos ou de sons. Lire des fichiers sons et surtout vidéos demande l’accès a des ressources conséquentes, les ordinateurs, téléphones portables modernes et même le Raspberry Pi integrent un co-processeur graphique, un processeur spécialisé dont la seule tache est de décoder des informations vidéo et de les afficher sur un écran haute définition.

Evidemment, chaque architecture et chaque fabricant de matériel informatique fournit une implémentation différente se reposant sur des standards différents. Si nous devions écrire une application multimédia pour un iPhone, un téléphone Android ou encore un Raspberry Pi, nous devrions écrire trois applications différentes dans un langage différent.

Kivy offre la possibilité de réaliser des applications multimédia, faisant appel au décodage de vidéos ou de sons, sans devoir modifier son code. Kivy se repose pour cela sur la bibliothèque opensource GSTREAMER qui peut décoder des fichiers multimédia dans une multitude de formats (MPEG, AVI, MOV, OGG, MP3 etc...) et fournit une interface Python très simple pour contrôler GSTREAMER.

# EXERCICE 1 - Instancier un lecteur vidéo

Kivy fournit un widget **VideoPlayer** qui permet d'afficher et de lire une vidéo très simplement.
Nous allons écrire une application Kivy qui instancie un **VideoPlayer** et déclenche une lecture.

Il nous faut pour cela une vidéo a lire, nous allons prendre l'exemple présent dans Github.
Ouvrez une ligne de commande et exécutez l'appel suivant : 

```shell
svn export https://github.com/ISNJDA/infrastructure/trunk/travaux_pratiques/medias/videos/bbb_trailer_400p.ogv
```

Vous pouvez ensuite exécuter le script Python suivant : 
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import kivy

kivy.require('1.8.0')

from os.path import dirname, join

from kivy.app import App
from kivy.uix.videoplayer import VideoPlayer

class VideoPlayerApp(App):

    def build(self):
        curdir = dirname(__file__)
        filename = join(curdir, 'bbb_trailer_400p.ogv')
        return VideoPlayer(source=filename, state='play')

if __name__ == '__main__':
    VideoPlayerApp().run()
```

Une fenêtre devrait s'ouvrir et lire immédiatement la vidéo.

La classe **VideoPlayer** donne accès entre autres a quelques paramètres qui permettent de contrôler son comportement : 

*
*
* 


# EXERCICE 2 - Contrôler et customiser la lecture de la video

Nous pouvons utiliser le **VideoPlayer** pour contrôler la lecture de la video, et aussi la customiser.

# EXERCICE 3 - Connecter la visionneuse et Kivy



# References

* [GSTREAMER](http://gstreamer.freedesktop.org/features/) - Bibliotheque multimedia portable