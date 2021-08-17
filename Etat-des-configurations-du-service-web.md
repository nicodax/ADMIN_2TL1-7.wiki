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

# Sites internet publiques :

* Le site vitrine de WoodyToys est accessibles à l'URL suivant : [https://www.daxhelet.ovh/](https://www.daxhelet.ovh/).
* Le site b2b de WoodyToys est accessible à l'URL suivant : [https://b2b.daxhelet.ovh/](https://b2b.daxhelet.ovh/).

# Organisation des fichiers

Les fichiers du service web sont agencés comme suit :

```
.
├── Dockerfile
├── apt
│   └── sources.list
├── config
│   └── myvhost.conf
├── etcletsencrypt
│   └── ...
├── src
│   ├── b2b
│   │   └── index.php
│   └── www
│       └── index.html
└── varletsencrypt
    └── ...
```

Cette organisation ne suit pas la documentation officielle d'Apache. En effet, docker (via le Dockerfile ou bien docker-compose.yml) va copier ces fichiers aux emplacements appropriés dans l'image php, il n'est donc pas nécessaire de maintenir une structure stricte au sein du repository. 

Toutefois, les fichiers sont logiquement distribués dans des dossiers afin de rendre la naviguation aisée : 
* Pour chercher le fichier de configuration, il suffit de se rendre dans le dossier "config".
* Pour chercher les fichiers associés aux sites internet, il suffit de se rendre dans le dossier "src" et de choisir le site désiré en se déplacant dans son propre répertoire (www ou b2b).
* Pour chercher les fichiers associés à Let's Encrypt, il suffit de se rendre dans les dossiers "etcletsencrypt" ou "varletsencrypt".
* Le dossier apt est utilisé pour adapter la liste des packages apt installés. Certains sont obsolètes et ne permettent plus l'exécution de apt-get update. Pour contrer ce problème, les packages en question ont été marqués.

# Configurations

La configuration du service nécessite différents containers docker :
* Un Serveur Web PHP Apache (construit à partir de l'image [enoniccloud/apache2-letsencrypt](https://github.com/enonic-cloud/docker-apache2-letsencrypt)).
* Une base de données MySQL (image [mysql](https://hub.docker.com/_/mysql/)).
* Un service fournit par phpMyAdmin afin de se connecter à la base de données à l'aide d'un GUI (image [phpmyadmin/phpmyadmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin)).

## Serveur Web PHP Apache

Le Serveur Web PHP Apache correspond à la majorité des configurations de notre service web.

Il a été nécessaire de modifier la préconfiguration du serveur afin de lui permettre d'héberger deux sites web différents ([www.daxhelet.ovh](https://www.daxhelet.ovh/) et [b2b.daxhelet.ovh](https://b2b.daxhelet.ovh/)) en HTTPS.

```conf
####################################################################

# ICI SE TROUVENT DES COMMANDES IMPLIQUANT LA SECURITE,
# ELLES SONT DETAILLEES DANS LA SECTION SECURISATION DU SERVICE WEB
# DE NOTRE WIKI

####################################################################

# Access Control for the document base directory
<Directory "/usr/local/apache2/htdocs">
    # Show directory listing, and allow symbolic links
    Options Indexes FollowSymLinks
 
    # Cannot override with .htaccess files.
    AllowOverride None
 
    Require all granted
</Directory>

<VirtualHost *:80>
    ServerName www.daxhelet.ovh
    DocumentRoot "/usr/local/apache2/htdocs/www"

    #RewriteEngine on
    #RewriteRule ^/(.*) https://yourserver.com/$1 [L,R=301]

    Redirect permanent / https://www.daxhelet.ovh
</VirtualHost>

<VirtualHost *:443>
    ServerName www.daxhelet.ovh
    DocumentRoot "/usr/local/apache2/htdocs/www"
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/certs/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/certs/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/certs/chain.pem

    RequestHeader set X-Forwarded-Proto "https"
    # HTTP Strict Transport Security (mod_headers is required)
    #Header always set Strict-Transport-Security "max-age=63072000"
</VirtualHost>

<VirtualHost *:80>
    ServerName b2b.daxhelet.ovh
    DocumentRoot "/usr/local/apache2/htdocs/b2b"

    #RewriteEngine on
    #RewriteRule ^/(.*) https://yourserver.com/$1 [L,R=301]

    Redirect permanent / https://b2b.daxhelet.ovh
</VirtualHost>

<VirtualHost *:443>
    ServerName b2b.daxhelet.ovh
    DocumentRoot "/usr/local/apache2/htdocs/b2b"
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/certs/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/certs/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/certs/chain.pem

    RequestHeader set X-Forwarded-Proto "https"
    # HTTP Strict Transport Security (mod_headers is required)
    #Header always set Strict-Transport-Security "max-age=63072000"
</VirtualHost>

SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1
SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
SSLHonorCipherOrder off
SSLSessionTickets off

SSLUseStapling On
SSLStaplingCache "shmcb:logs/ssl_stapling(32768)"
```

Quatre balises \<VirtualHost> ont été créées afin de permettre la configuration de deux sites webs sur un unique serveur PHP Apache.

Pour chaque site web :
* Un virtual host écoute sur le port 80 (HTTP) pour une requête de la page web spécifiée dans son Servername
* Un virtual host écoute sur le port 443 (HTTPS) pour une requête de la page web spécifiée dans son Servername

Toutes les requêtes sur le port 80 (HTTP) sont redirigées vers le port 443 (HTTPS).

Après avoir reçu une requête, il renvoie le contenu du fichier HTML ou PHP situé dans son DocumentRoot.

* [Fichier PHP dynamique](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/src/b2b/index.php).
* [Fichier HTML statique](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/src/www/index.html).

## docker-compose

Le fichier [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/Dockerfile) du serveur web PHP Apache est commenté de façon complète et sa compréhension est aisée. Je ne détaillerai pas son contenu ici.

Lien vers le [fichier de configuration docker-compose](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

1. Serveur Web PHP Apache :

```yml
# PHP Apache Web Server
php-apache-environment:
    container_name: php-apache
    # Build custom PHP Apache image and environment
    build:
        context: ./WEB-HTTPS
        dockerfile: Dockerfile
    hostname: daxhelet.ovh
    restart: always
    depends_on:
        - db
    volumes:
        - ./WEB-HTTPS/etcletsencrypt:/etc/letsencrypt
        - ./WEB-HTTPS/varletsencrypt:/var/lib/letsencrypt
    ports:
        - "80:80"
        - "443:443"
    dns:
        - 172.16.10.3
    environment:
        LETS_ENCRYPT_EMAIL: "he201753@students.ephec.be"
        LETS_ENCRYPT_DOMAINS: "daxhelet.ovh,www.daxhelet.ovh,b2b.daxhelet.ovh"
    networks:
        woodytoys:
            ipv4_address: 172.16.20.2
```

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/Dockerfile).

Le nom de domaine est défini et on donne au serveur pour instruction de se redémarrer après chaque changement de configuration.

Le container php-apache est alors lié à celui de la base de données.

Les certificats Let's Encrypt sont égallement rendus accessibles au container.

Deux variables d'environement sont alors définies afin de renseigner noms de domaines hébergés et adresse email du responsable (nécessaire pour la (re)création de certificats Let's Encrypt).

Enfin, on attribue les port 80 et 443 de la machine hôte aux ports 80 et 443 du container, une adresse IPv4 lui est attribuée et le résolveur DNS est configuré sur le container.

2. Serveur MySQL (Base de Donnée) :

```yml
# MySQL containerkey
db:
    container_name: db
    build:
        context: ./WEB-HTTPS/MySQL
        dockerfile: Dockerfile
    # Restarts the service whenever any defined configuration changes
    restart: always
    # Environment Variables Setup
    environment:
        MYSQL_ROOT_PASSWORD: root
        MYSQL_DATABASE: b2b
        MYSQL_USER: admin
        MYSQL_PASSWORD: admin
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.10.5
```

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/MySQL/Dockerfile).

On donne au container pour instruction de se redémarrer après chaque changement de configuration.

Ensuite on définit diverses variables d'environnement (pwd root, nom de la BDD, username) et on attribue le port 9906 de la machine hôte au port 3306 du container.

Enfin, on attribue une adresse IPv4 et on configure le résolveur DNS sur le container.
