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
.
├── Dockerfile
├── config
│   └── vhost.conf
└── src
    ├── b2b
    │   └── index.php
    └── www
        └── index.html
```

Cette organisation ne suit pas la documentation officielle d'Apache. En effet, docker (via le Dockerfile ou bien docker-compose.yml) va copier ces fichiers aux emplacements appropriés dans l'image php, il n'est donc pas nécessaire de maintenir une structure stricte au sein du repository. 

Toutefois, les fichiers sont logiquement distribués dans des dossiers afin de rendre la naviguation aisée : 
* Pour chercher le fichier de configuration, il suffit de se rendre dans le dossier "config".
* Pour chercher les fichiers associés aux sites internet, il suffit de se rendre dans le dossier "src" et de choisir le site désiré en se déplacant dans son propre répertoire (www ou b2b).

# Sites internet publiques :

* Le site vitrine de WoodyToys est accessibles à l'URL suivant : [http://www.daxhelet.ovh/](http://www.daxhelet.ovh/).
* Le site b2b de WoodyToys est accessible à l'URL suivant : [http://b2b.daxhelet.ovh/](http://b2b.daxhelet.ovh/).

# Configurations

La configuration du service nécessite différents containers docker :
* Un Serveur Web PHP Apache (image [php:8.0-apache](https://hub.docker.com/_/php)).
* Une base de données MySQL (image [mysql](https://hub.docker.com/_/mysql/)).
* Un service fournit par phpMyAdmin afin de se connecter à la base de données à l'aide d'un GUI (image [phpmyadmin/phpmyadmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin)).

## Serveur Web PHP Apache

Le Serveur Web PHP Apache correspond à la majorité des configurations de notre service web.

Il a été nécessaire de modifier la préconfiguration du serveur afin de lui permettre d'héberger deux sites web différents ([www.daxhelet.ovh](http://www.daxhelet.ovh/) et [b2b.daxhelet.ovh](http://b2b.daxhelet.ovh/)).

```conf
User daemon
Group daemon

# NAME / PORT
ServerName localhost

# CONF / ERROR / LOG
ServerRoot "/usr/local/apache2"


<Directory />
	AllowOverride none
	Require all denied
</Directory>


# Document to send
DocumentRoot "/usr/local/apache2/htdocs"

# Access Control for the document base directory
<Directory "/usr/local/apache2/htdocs">
    # Show directory listing, and allow symbolic links
    Options Indexes FollowSymLinks
 
    # Cannot override with .htaccess files.
    AllowOverride None
 
    Require all granted
</Directory>

<IfModule dir_module>
	DirectoryIndex index.html index.php
</IfModule>

# Virtual host for www.daxhelet.ovh
<VirtualHost *:80>
  DocumentRoot "/usr/local/apache2/htdocs/www"
  ServerName www.daxhelet.ovh
</VirtualHost>

# Virtual host for b2b.daxhelet.ovh
<VirtualHost *:80>
  DocumentRoot "/usr/local/apache2/htdocs/b2b"
  ServerName b2b.daxhelet.ovh
</VirtualHost>
```

Deux balises \<VirtualHost> ont été créées afin de permettre la configuration de deux sites webs sur un unique serveur PHP Apache.

Chaque virtual host écoute sur le port 80 pour une requête de la page web spécifiée dans son Servername.

Après avoir reçu une requête, il renvoie le contenu du fichier HTML ou PHP situé dans son DocumentRoot.

* [Fichier PHP dynamique](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB/src/b2b/index.php).
* [Fichier HTML statique](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB/src/www/index.html).

## docker-compose

Le fichier Dockerfile du serveur web PHP Apache est commenté de façon complète et sa compréhension est aisée. Je ne détaillerai pas son contenu ici.

Lien vers le [fichier de configuration docker-compose](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

1. Serveur Web PHP Apache :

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
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.20.2
```

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB/Dockerfile).

Le container php-apache est alors lié à celui de la base de données.

Les fichiers PHP et HTML sont alors copiés aux emplacements ad hoc dans le container.

Enfin, on attribue le port 80 de la machine hôte au port 80 du container, une adresse IPv4 lui est attribuée et le résolveur DNS est configuré sur le container.

2. Serveur MySQL (Base de Donnée) :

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
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.10.5
```

docker-compose construit l'image à partir de l'image [mysql](https://hub.docker.com/_/mysql/).

On donne au container pour instruction de se redémarrer après chaque changement de configuration.

Ensuite on définit diverses variables d'environnement (pwd root, nom de la BDD, username) et on attribue le port 9906 de la machine hôte au port 3306 du container.

Enfin, on attribue une adresse IPv4 et on configure le résolveur DNS sur le container.

3. phpMyAdmin :

```yml
# MySQL Handler
phpmyadmin:
    container_name: phpmyadmin 
    image: phpmyadmin/phpmyadmin
    # Restarts the service whenever any defined configuration changes
    restart: always
    environment:
        PMA_HOST: db
    depends_on:
        - db
    ports:
        - 8080:80
    dns:
        - 172.16.10.2
```

docker-compose construit l'image à partir de l'image [phpmyadmin/phpmyadmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin).

On donne au container pour instruction de se redémarrer après chaque changement de configuration.

Ensuite, le container phpmyadmin est lié à celui de la base de données et on attribue le port 8080 de la machine hôte au port 80 du container.

Enfin, on configure le résolveur DNS sur le container.
