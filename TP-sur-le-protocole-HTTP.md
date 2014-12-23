# Introduction
Le protocole HTTP (**H**yper**t**ext **T**ransfer **P**rotocol) est un protocole d’échange de données utilisé pour naviguer sur le World Wide Web. Il définit un ensemble de commandes et d'options très simples qui permettent à un client Web (un navigateur web tels que Internet Explorer, Firefox ou Google Chrome) de demander un document à un serveur Web.

Inventé au CERN au début des années 1990 pour échanger des documents textes sans images, ce protocole permet aujourd'hui de visionner des vidéos, faire des achats ou encore réserver un billet d'avion. Mais son principe de base n'a quasiment pas changé.

![Principe d'échange de données HTTP](http://uploads.siteduzero.com/files/5001_6000/5675.jpg)

Quelques exemples de requêtes HTTP :
* http://google.com ( la page d'accueil de Google, sur le serveur Google.com )
* http://home.web.cern.ch/fr/topics/birth-web ( la page d'information sur la naissance du Web, hébergée au CERN )

# Syntaxe générale d'une requête client HTTP

Si on reprend l'exemple **http://home.web.cern.ch/fr/topics/birth-web**
Une requête HTTP est donc composée :
* Du serveur internet auquel on adresse notre demande (dans notre exemple **home.web.cern.ch**, qui est un ordinateur du CERN)
* Du chemin unique menant à la page qui nous intéresse (dans notre exemple **/fr/topics/birth-web**)

Quand on tape l'adresse **http://home.web.cern.ch/fr/topics/birth-web** dans un navigateur Web, elle se traduit en une requête HTTP que le navigateur va envoyer au serveur pour se procurer la page correspondante (pour l'afficher).

Pour se procurer la page en question, notre navigateur Web enverrait la requête HTTP suivante :
```http
GET /fr/topics/birth-web HTTP/1.1
```
La syntaxe de la requête client est toujours la même :

```http
**Commande HTTP**
**En-tête de requête**
<nouvelle ligne>
**Corps de requête**
**Ligne de commande**
```

La **commande HTTP** est la partie la plus significative de la requête.

## La commande HTTP
La commande indique quel fichier est visé sur le serveur et comment il doit être affecté par notre appel.
La commande est composée de :

* La **Méthode HTTP**
* Le **chemin d’accès au fichier** (URL)
* La *version du protocole HTTP* (une chaîne de caractères fixe)

Dans notre exemple 
```http
GET /fr/topics/birth-web HTTP/1.1
```
La méthode HTTP employée est **GET**, l'URL est **/fr/topics/birth-web**, la version du protocole HTTP est **HTTP/1.1**

Voyons en détail les éléments de la commande (la méthode HTTP, l'URL, la version du protocole).

### La méthode HTTP

Le protocole HTTP permet  :
* de télécharger un fichier  --> méthode HTTP **GET**
* d'obtenir les métadonnées d'un fichier (par exemple sa date de modification ou de création, la taille du fichier etc...) sans devoir télécharger le fichier entier --> méthode HTTP **HEAD**
* de créer un nouveau document sur le serveur --> méthode HTTP **POST** ou **PUT**
* d'effacer un document existant --> méthode HTTP **DELETE**
en spécifiant une **méthode HTTP**.

Voici les principales méthodes HTTP :

* GET - C'est la méthode la plus courante pour demander le téléchargement du fichier.
* HEAD - Cette méthode ne demande que des informations sur le fichier, sans demander le fichier lui-même.
* POST - Cette méthode doit être utilisée lorsqu'une requête modifie le fichier.
* PUT - Cette méthode permet d'ajouter un fichier sur le serveur (mais on utilise en général POST pour cet usage).
* DELETE - Cette méthode permet de supprimer un fichier du serveur.

### L'URL (Uniform Resource Locator)
L'URL est l'adresse de la page sur le serveur ; elle est du type : "/fr/about/birth-web".
Traduction : le fichier "birth-web" dans le dossier "/fr/about/" qui se situe à la racine du serveur.

### La version de protocole HTTP
Le dernier élément de ligne de commande est la version de HTTP utilisée.
La version la plus courante est HTTP 1.1, nous devons donc écrire : "HTTP/1.1".

Exemple :
```http
GET /fr/topics/birth-web HTTP/1.1
```

# Les appels à distance avec le protocole HTTP

Comme nous l'avons mentionné, le protocole HTTP ne sert plus seulement à un utilisateur de télécharger des documents textes ou des images pour les consulter, mais il peut être utilisé pour permettre à deux ordinateurs d’échanger des informations, ou de permettre à un terminal internet d'en commander un autre.

Par exemple, on pourrait utiliser un téléphone portable pour envoyer des requêtes HTTP à un serveur pour s'en servir de télécommande.

Par rapport à d'autres protocoles de commandes à distance, le HTTP présente les avantages suivants :
* Dû à sa simplicité et à la présence de navigateur Web, le HTTP est disponible sur n'importe quelle plateforme (consoles de jeux, téléphones et ordinateurs sont tous capables de parler le HTTP).
* Parce qu'il est très répandu, sa sécurité est bien comprise, ce protocole est donc autorisé à traverser les pare-feus et les routeurs.


# Références
[Openclassrooms - Les requetes HTTP](http://openclassrooms.com/courses/les-requetes-http)
[Wikipedia - HTTP](http://fr.wikipedia.org/wiki/Hypertext_Transfer_Protocol)