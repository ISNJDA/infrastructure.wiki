# Introduction

Un programme Python dépend dans certain cas de bibliothèques non-officielles, pour lesquelles leur auteur n'a par exemple pas suivi les démarches nécessaires pour les faire distribuer avec un système d'exploitation officiel, ou n'a pas empaqueté son code de manière à ce qu'il puisse être installé facilement.
De plus si nous utilisons Python 3, de nombreuses bibliothèques qui existaient sous Python 2 ne sont pas encore disponibles sur la plupart des systèmes d'exploitations à l'heure actuelle.

Or, ces bibliothèques peuvent être essentielles (comme Hachoir ou YAML), et un outil spécifique intitulé **pip** (Python Installer) permet de les installer sans devoir attendre qu'elles soient disponibles de manière officielle et centralisée depuis le système d'exploitation.

## Installation de pip sur Raspberry Pi

```shell
sudo apt-get install python3-pip
```

## Installation de pip sur UBUNTU 12.04

```shell
sudo apt-get install python3-setuptools
sudo easy_install3 pip
```

The command **pip3** is now available to install Python packages.

