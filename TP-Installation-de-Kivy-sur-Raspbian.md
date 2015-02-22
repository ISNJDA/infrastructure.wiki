# Introduction

Kivy étant un projet relativement récent, il nécessite l'installation de versions récentes (non disponibles dans une distribution linux existante).
Sur Raspberry Pi (distribution Raspbian), il faut donc suivre une procédure précise (et relativement lente car le Raspberry Pi modèle B ne bénéficie pas d'un processeur très performant).

# Procedure

Sans entrer dans les details, il suffit d'ouvrir une session SSH sur le Raspberry Pi, puis d’exécuter le script suivant (il nécessite de connaitre le mot de passe administrateur "root", qui sur Raspbian est "raspberry" par défaut).

```shell
# On ajoute un dépôt de mises à jour "instables", plus récentes
# que la distribution Raspbian standard
sudo echo "deb http://vontaene.de/raspbian-updates/ . main" >> /etc/apt/sources.list
sudo apt-get update
# On ajoute des dépendances "instables", plus récentes, requises par Kivy, comme GSTREAMER
sudo apt-get install pkg-config libgl1-mesa-dev libgles2-mesa-dev \
   python-pygame python-setuptools libgstreamer1.0-dev git-core \
   gstreamer1.0-plugins-{bad,base,good,ugly} \
   gstreamer1.0-{omx,alsa} python-dev
# On installe PIP - aussi en version instable
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
sudo python get-pip.py
# On installe Cython, requis pour compiler Kivy
sudo pip install -Iv cython==0.20 # Il y a un bug dans la version 0.22 qui empêche la compilation de Kivy
############
# On récupère Kivy (version 1.8 stable)
git clone https://github.com/kivy/kivy
git fetch --tags
git checkout tags/1.8.0
cd kivy
# On compile Kivy
python setup.py build
# ... Puis on l'installe centralement
sudo python setup.py install
```

Vous pouvez ensuite exécuter quelques démos Kivy pour vérifier que l'installation a réussi : 
```shell
cd kivy/examples/demo/pictures
python main.py
cd ../../tutorials/pong
python main.py
```