# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [[Analyse du service web]]), à l'exception des fonctionalités liées à la sécurité. Ces dernières seront configurées plus tard, lors de l'étape de sécurisation (cfr [[Sécurisation du service WEB]]) . 

Voici les fonctionnalités qui fonctionnent : 

- [x] Pouvoir travailler sur Linux (Ubuntu)
- [x] Installer Apache sur le vps du serveur Web
- [x] Configurer Apache 
- [x] Mise en place du service php
- [x] Installer le serveur MySQL
- [x] Configurer le serveur MySQL
- [x] Installer et configurer PhpMyAdmin 

Voici les fonctionnalités qui ne fonctionnent pas (au moment d'écrire ces lignes, l'étape de sécurisation n'est pas encore réalisée sur le service web publique) : 

- [ ] Sécuriser le serveur 
   - [ ] Changer le mot de passe
   - [ ] Enlever l'accès anonyme
   - [ ] Enlever l'accès root depuis d'autre utilisateur 

# Organisation des fichiers

Les fichiers du service web sont agencés comme suit :

```
WEB
    │---DockerFile
    ├───config
    │   |- vhost.conf
    └───src
        ├───b2b
        │     |-index.php
        └───www
              |-index.html
```

Cette organisation ne suit pas la documentation officielle d'Apache. En effet, docker (via le Dockerfile ou bien docker-compose.yml) va copier ces fichiers aux emplacements appropriés dans l'image php, il n'est donc pas nécessaire de maintenir une structure stricte au sein du repository. 

Toutefois, les fichiers sont logiquement distribués dans des dossiers afin de rendre la naviguation aisée : 
* Pour chercher le fichier de configuration, il suffit de se rendre dans le dossier "config".
* Pour chercher les fichiers associés aux sites internet, il suffit de se rendre dans le dossier "src" et de choisir le site désiré en se déplacant dans son propre répertoire (www ou b2b).

# Configurations

La configuration du service nécessite différents containers docker :
* Un Serveur Web PHP Apache (image php:8.0-apache).
* Une base de données MySQL (image mysql).
* Un service fournit par phpMyAdmin afin de se connecter à la base de données à l'aide d'un GUI (image phpmyadmin).

## Serveur Web PHP Apache

Le Serveur Web PHP Apache correspond à la majorité des configurations de notre service web.

Il a été nécessaire de modifier la préconfiguration du serveur afin de lui permettre d'héberger deux sites web différents ([www.daxhelet.ovh](http://www.daxhelet.ovh/) et [b2b.daxhelet.ovh](http://b2b.daxhelet.ovh/)).

Se référer au [fichier de configuration d'apache](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB/config/vhost.conf) pour plus d'informations sur la configuration des Virtual Hosts.

L'image est créée à l'aide du fichier docker-compose.yml (voir ci-dessous).

## Serveur MySQL

Très peu de

## phpMyAdmin

## docker-compose

# Sites internet publiques :