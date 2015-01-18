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

from kivy.app import App
from kivy.uix.videoplayer import VideoPlayer

class VideoPlayerApp(App):
    def build(self):
        return VideoPlayer(source='bbb_trailer_400p.ogv', state='play')

if __name__ == '__main__':
    VideoPlayerApp().run()
```

Une fenêtre devrait s'ouvrir et lire immédiatement la vidéo.

La classe **VideoPlayer** donne accès entre autres a quelques paramètres qui permettent de contrôler son comportement : 

* **allow_fullscreen** (true/false) La vidéo peut-elle être affichée en mode plein écran ?
* **image_loading** Image a afficher pendant le chargement de la vidéo (utile si la vidéo est obtenue depuis le réseau)
* **thumbnail** Vignette image à afficher pour résumer la vidéo (par défaut <Nom_du_fichier_video>**.png**)

# EXERCICE 2 - Contrôler et customiser la lecture de la video

Nous pouvons utiliser le widget **Video** pour contrôler nous meme la lecture de la video.
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import kivy
from kivy.uix.gridlayout import GridLayout
from kivy.app import App
from kivy.uix.button import Button
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.video import Video

kivy.require('1.8.0')

video = Video(source='bbb_trailer_400p.ogv')

def playPause(instance):
    if video.state == 'play':
        print "Mise en pause de la video"
        video.state='pause'
    else:
        print "Demarrage de la video"
        print "Duree de la video "+str(video.duration)
        video.state= 'play'

def moitieDeLaVideo(instance):
    if(video.eos!=True):
        video.seek(0.5)
    
def revenirAuDebut(instance):
    video.seek(0)
    

class ControleVideoApp(App):
    
    def build(self):
        boite = BoxLayout(orientation="vertical", padding = 10)
        boite.add_widget(video)
        
        barre = GridLayout(rows=1, cols=3, padding = 10, spacing = 5)
        btn1 = Button(text='Revenir au debut') 
        btn1.bind(on_press= revenirAuDebut)
        btn2 = Button(text='Lecture / Pause ') 
        btn2.bind(on_press= playPause)
        btn3 = Button(text='Moitie de la video') 
        btn3.bind(on_press= moitieDeLaVideo)
        barre.add_widget(btn1)
        barre.add_widget(btn2)
        barre.add_widget(btn3)

        boite.add_widget(barre)

        return boite

if __name__ == '__main__':
    ControleVideoApp().run()
```

Le widget **Video** offre plusieurs propriétés pour contrôler son état : 
* **loaded** (True/False) indique si la vidéo a été chargée correctement.
* **eos** (True/False) indique si la vidéo a atteint sa fin (*end of stream* en Anglais).

**Questions**

* Comment modifier le code pour que le premier bouton face reculer la vidéo de 10% de sa durée ? (Attention, ne pas aller au delà de 0).
* Comment modifier le code pour que le troisième bouton face avancer la vidéo de 10% de sa durée ? (Attention, contrôler que la fin de la vidéo n'a pas été dépassée).

# EXERCICE 3 - Connecter la visionneuse et Kivy

* Comment intégrer Kivy dans notre visionneuse ?
* Réaliser un exemple de code qui explore un répertoire et joue les vidéos rencontrées.

# References

* [GSTREAMER](http://gstreamer.freedesktop.org/features/) - Bibliotheque multimedia portable