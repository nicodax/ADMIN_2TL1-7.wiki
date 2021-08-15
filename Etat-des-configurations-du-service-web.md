Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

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

L'image est créée à l'aide du fichier docker-compose.yml :

```yml
# PHP Apache container
php-apache-environment:
    container_name: php-apache
    # Build custom PHP Apache image and environment
    build:
        context: ./WEB
        dockerfile: Dockerfile
    depends_on:
        - db
    # Present Working Directory Setup :
    #   copy all files from ./WEB/src/b2b to /var/www/html inside the container
    volumes:
        - ./WEB/src/b2b:/usr/local/apache2/htdocs/b2b/
        - ./WEB/src/www:/usr/local/apache2/htdocs/www/
    # Port mapping from Apache (80) to host (8000)
    ports:
        - 80:80
    networks:
        woodytoys:
            ipv4_address: 172.16.20.1
```

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB/Dockerfile).

Ensuite, le container php-apache est lié à celui de la base de données.

Enfin, les fichiers php et html sont copiés dans les répertoires internes du service afin de pouvoir être hébergés par celui-ci.

## Serveur MySQL

Très peu de configuration est nécessaire, hormis celle comprise dans le fichier docker-compose.yml :

```yml
# MySQL containerkey
db:
    container_name: db
    image: mysql
    # Restarts the service whenever any defined configuration changes
    restart: always
    # Environment Variables Setup
    environment:
        MYSQL_ROOT_PASSWORD: root
        MYSQL_DATABASE: b2b
        MYSQL_USER: admin
        MYSQL_PASSWORD: admin
    # Port mapping from MySQL (3306) to host (9906)
    ports:
        - 9906:3306
    networks:
        woodytoys:
            ipv4_address: 172.16.10.4
```

Quatre variables d'environnement sont crées afin de permettre la création d'une base de donnée dans MySQL et de s"y connecter.

Une adresse IPv4 lui est assignée selon le [[Schéma Réseau]] de l'entreprise.

## phpMyAdmin

Très peu de configuration est nécessaire, hormis celle comprise dans le fichier docker-compose.yml :

```yml
# MySQL Handler
phpmyadmin:
    container_name: phpmyadmin 
    image: phpmyadmin/phpmyadmin
    ports:
        - 8080:80
    # Restarts the service whenever any defined configuration changes
    restart: always
    environment:
        PMA_HOST: db
    depends_on:
        - db
```

Le container est lié à la base de données afin de pouvoir en modifier le contenu.

## docker-compose

Se référer au fichier [docker-compose.yml](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

# Sites internet publiques :

* Le site vitrine de WoodyToys est accessibles à l'URL suivant : [http://www.daxhelet.ovh/](http://www.daxhelet.ovh/).
* Le site b2b de WoodyToys est accessible à l'URL suivant : [http://b2b.daxhelet.ovh/](http://b2b.daxhelet.ovh/).