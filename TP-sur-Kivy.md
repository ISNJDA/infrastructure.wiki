# Introduction

Kivy est une bibliothèque Python faite pour réaliser des interfaces graphiques. Comme TkInter par exemple, elle permet de mettre en page des éléments visuels (ou "widgets" en anglais) tels que des boutons, listes déroulantes et cases à cocher, puis d'associer à ces éléments de la logique programmatique (par exemple pour appeler une fonction Python quand on presse un bouton).

Comparée à TkInter, Kivy ajoute cependant des possibilités supplémentaires :

* Pouvoir écrire des applications modernes et visuellement séduisantes (support pour les animations, les transitions, support pour les écrans tactiles et interfaces gestuelles de type Microsoft Kinect).
* Possibilité d’écrire des applications Python graphiques qui fonctionnent de manière identique sur ordinateurs personnels (Linux, Windows, Mac OSX) et sur téléphones et tablettes Google Android et Apple iOS.
* Possibilité d'accéder aux fonctions natives des téléphones (par exemple, la lecture de vidéos, l’accès au co-processeur graphique 3D, l’accès au GPS du téléphone ...).
* Possibilité de déclarer textuellement l'interface graphique en utilisant le langage de script KV, ce qui permet de séparer la mise en page de l'interface graphique de la logique de l'application.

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

