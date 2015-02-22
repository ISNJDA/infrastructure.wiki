# Introduction

Kivy étant un projet relativement récent, il nécessite l'installation de versions récentes (non disponibles dans une distribution linux existante).
Sur Raspberry Pi (distribution Raspbian), il faut donc suivre une procédure précise (et relativement lente car le Raspberry Pi modèle B ne bénéficie pas d'un processeur très performant).

# Procedure

Sans entrer dans les details, il suffit d'ouvrir une session SSH sur le Raspberry Pi, puis d’exécuter le script suivant (il nécessite de connaitre le mot de passe administrateur "root", qui sur Raspbian est "raspberry" par défaut).

```shell
sudo su -
echo "deb http://vontaene.de/raspbian-updates/ . main" >> /etc/apt/sources.list
apt-get update
apt-get install pkg-config libgl1-mesa-dev libgles2-mesa-dev \
   python-pygame python-setuptools libgstreamer1.0-dev git-core \
   gstreamer1.0-plugins-{bad,base,good,ugly} \
   gstreamer1.0-{omx,alsa} python-dev
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
python get-pip.py
pip install -Iv cython==0.20 # Il y a un bug dans la version 0.22 qui empêche la compilation de Kivy
git clone https://github.com/kivy/kivy
cd kivy
python setup.py build
python setup.py install
exit # Quitter le mode SUDO
```

