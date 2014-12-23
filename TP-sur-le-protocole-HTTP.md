# Introduction

Le protocole HTTP (**H**yper**t**ext **T**ransfer **P**rotocol) est un protocole d’échange de données utilisé pour naviguer sur le World Wide Web. Il définit un ensemble de commandes et d'options très simples qui permettent à un client Web (un navigateur web tels que Internet Explorer, Firefox ou Google Chrome) de demander un document à un serveur Web.

Inventé au CERN au début des années 1990 pour échanger des documents textes sans images, ce protocole permet aujourd'hui de visionner des vidéos, faire des achats ou encore réserver un billet d'avion. Mais son principe de base n'a quasiment pas changé.

![Principe d'échange de données HTTP](http://uploads.siteduzero.com/files/5001_6000/5675.jpg)

# Syntaxe générale d'une requête client HTTP

La syntaxe de la requête client est toujours la même :

```http
**Commande HTTP** (composée de : <Méthode HTTP> <URL> <Version de protocole>)
**En-tête de requête**
<nouvelle ligne>
**Corps de requête**
**Ligne de commande**
```

La **commande HTTP** est la partie la plus importante du protocole.

## La commande HTTP

La commande indique quel fichier est visé sur le serveur et comment il doit être affecté par notre appel.
Le protocole HTTP permet en effet en spécifiant une **méthode HTTP** :
* de télécharger un fichier  --> méthode HTTP **GET**
* d'obtenir les métadonnées d'un fichier (par exemple sa date de modification ou de création, la taille du fichier etc...) sans devoir télécharger le fichier entier --> méthode HTTP **HEAD**
* de créer un nouveau document sur le serveur --> méthode HTTP **POST** ou **PUT**
* d'effacer un document existant --> méthode HTTP **DELETE**

La **méthode HTTP** est donc la première partie d'une commande HTTP.
Voici un rappel des principales méthodes HTTP :
* GET - C'est la méthode la plus courante pour demander une ressource sans la modifier.
* HEAD - Cette méthode ne demande que des informations sur la ressource, sans demander la ressource elle-même.
* POST - Cette méthode doit être utilisée lorsqu'une requête modifie la ressource.
* OPTIONS - Cette méthode permet d'obtenir les options de communication d'une ressource ou du serveur en général.
* CONNECT - Cette méthode permet d'utiliser un proxy comme un tunnel de communication.
* TRACE - Cette méthode demande au serveur de retourner ce qu'il a reçu, dans le but de tester et d'effectuer un diagnostic sur la connexion.
* PUT - Cette méthode permet d'ajouter une ressource sur le serveur.
* DELETE - Cette méthode permet de supprimer une ressource du serveur.

Je n'aborderai ici que les plus courantes : HEAD, GET et POST.

Ensuite, vient URL, c'est-à-dire l'adresse de la page sur le serveur ; elle est du type : "/dossier/page.ext".
Traduction : le fichier "page.ext" dans le dossier "mondossier" qui se situe à la racine du serveur.

Le dernier élément de ligne de commande est la version de HTTP utilisée.
La version la plus courante est HTTP 1.1, nous devons donc écrire : "HTTP/1.1".

Exemple :
```http
GET /mondossier/page.html HTTP/1.1
```

# Références
[Openclassrooms - Les requetes HTTP](http://openclassrooms.com/courses/les-requetes-http)
[Wikipedia - HTTP](http://fr.wikipedia.org/wiki/Hypertext_Transfer_Protocol)