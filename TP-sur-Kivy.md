# Introduction

**Kivy** est une bibliothèque Python faite pour réaliser des interfaces graphiques. Comme **TkInter** par exemple, elle permet de mettre en page des éléments visuels (ou "widgets" en anglais) tels que des boutons, listes déroulantes et cases à cocher, puis d'associer à ces éléments de la logique programmatique (par exemple pour appeler une fonction Python quand on presse un bouton).

Comparée à TkInter, **Kivy** ajoute cependant des possibilités supplémentaires :

* **Pouvoir écrire des applications modernes et visuellement séduisantes** : support pour les animations, les transitions, support pour les écrans tactiles et interfaces gestuelles de type Microsoft Kinect.
* **Possibilité d’écrire des applications Python graphiques portables** qui fonctionnent de manière **identique** (donc sans modifier son code) sur ordinateurs personnels (Linux, Windows, Mac OSX) et sur téléphones et tablettes Google Android et Apple iOS.
* **Possibilité d'accéder aux fonctions natives des téléphones** : par exemple, la lecture de vidéos, l’accès au co-processeur graphique 3D, l’accès au GPS du téléphone ...
* **Possibilité de déclarer textuellement l'interface graphique** en utilisant le langage de script **KV**, ce qui permet de séparer la mise en page de l'interface graphique de la logique de l'application.

# Installation de Kivy

Kivy étant un projet très récent, il n'est pas disponible dans la distribution Ubuntu ou Raspbian habituelle.

## Installation de Kivy sur Ubuntu

Pour installer Kivy sur Ubuntu, il suffit d'ajouter le dépôt de logiciels Kivy.
```shell
sudo add-apt-repository ppa:kivy-team/kivy
sudo apt-get update 
sudo apt-get install python-kivy
```

Pour vérifier l'installation, vous pouvez exécuter le script python suivant :
```python
import kivy
kivy.require('1.8.0') 

from kivy.app import App
from kivy.uix.label import Label

class MyApp(App):
    def build(self):
        return Label(text='Hello world')

if __name__ == '__main__':
    MyApp().run()

```

## Installation de Kivy sur Raspberry Pi

L'installation de Kivy sur Raspberry Pi est un peu plus compliquée, et est résumée à cet endroit :
http://kivy.org/docs/installation/installation-rpi.html

# Usage de Kivy

## Les widgets (éléments graphiques interactifs)
A l'instar de **TkInter**, **Kivy** offre une liste d’éléments graphiques interactifs (*widget* en Anglais) qui permettent de bâtir une interface utilisateur : Boutons, Listes, Menu déroulants, Boites d’édition de texte, Boutons radio, Cases à cocher etc...
Chaque élément graphique interactif fournit une liste d’événements qui permettent à l'utilisateur de faire des choix, saisir des données ou de déclencher une fonction.

Par exemple, un bouton offre un événement **on_press** auquel on associe une fonction Python - la fonction **ma_fonction** sera appelée chaque fois que le bouton sera pressé. L'exemple suivant en donne une démonstration : 

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import kivy

kivy.require('1.8.0')

from kivy.app import App
from kivy.uix.button import Button


def ma_fonction(instance):
    print('Le bouton a été cliqué')

class BoutonApp(App):
    def build(self):
        btn = Button(text='Cliquez moi')
        btn.bind(on_press=ma_fonction)
        return btn

if __name__ == '__main__':
    BoutonApp().run()

```

Les points à noter : 
* Les deux premières lignes en commentaire indiquent que le fichier comporte des caractères non-ASCII (par exemple le caractère "é").
* Kivy nécessite qu'une classe avec le suffixe "App" (pour Application) soit présente dans le fichier Python. Dans notre exemple, cette classe est intitulée "BoutonApp" - Cette classe doit exposer une fonction **build()** que Kivy appelle automatiquement pour démarrer l'application.
* Kivy ajoute aussi automatiquement d'autres fonctions à la classe "BoutonApp" - par exemple la fonction **run()** que l'on peut invoquer pour démarrer l'application.

Comme avec TkInter, chaque *widget* Kivy offre une liste d’événements auxquelles des fonctions Python peuvent être associées.

## Les gestionnaires de mise en page

Puisque **Kivy** propose de développer des applications qui fonctionnent sur des ordinateurs et des téléphones portable, une application **Kivy** doit s'adapter automatiquement à la taille de l'écran.
