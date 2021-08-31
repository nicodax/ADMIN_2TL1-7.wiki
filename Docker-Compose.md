Afin d'automatiser la construction des images du prototype, l'exécution des services (conteneurisés) et l'assignation desdits services au sous-réseaux adéquats, nous utilisons l'outil Docker Compose.

Docker Compose requiert un [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

Pour exécuter Docker Compose, il suffit, dans la racine du projet, d'exécuter la commande suivante : 

```bash
docker-compose up -d --build
```
> -d permet d'exécuter la commande en mode détaché (background)
>
> --build permet de reconstruire les images qui ont été modifiées depuis la dernière construction (ce n'est donc pas systématiquement nécessaire)

Pour exécuter Docker Compose ailleurs que dans la racine du projet, il suffit d'exécuter la commande suivante : 

```bash
docker-compose -f PATH/TO/docker-compose.yml up -d --build
```

> -f permet de préciser le chemin d'exécution du fichier de configuration docker-compose.yml

Pour arreter l'exécution de Docker Compose, il suffit d'exécuter la commande suivante : 

```bash
docker-compose down
```

Il est important de noter que l'exécution de Docker Compose est automatisée par le biais de CircleCi et du fichier _deploy\_app.sh_, situé sur le VPS. Se référer à la section [[Automatisation (CircleCi)]] pour plus d'informations à ce sujet.

# Configurations

Chaque service, poste utilisateur et réseau possède une section dans le fichier de configuration. La suite de ce document sera consacré à leur description.
## Service Web Public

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
        LETS_ENCRYPT_DOMAINS: "www.daxhelet.ovh,b2b.daxhelet.ovh"
    networks:
        woodytoys:
            ipv4_address: 172.16.20.2
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```hostname``` : Assigner un hostname pour le Serveur Web
4. ```restart``` : Donner l'instruction de redémarrer le service pour toute modification dans sa configuration
5. ```depends_on``` : Définir une dépendance avec la base de données (permet la communication entre les deux services)
6. ```volumes``` : Définir les volumes nécessaires à la génération de certificats SSL (letsencrypt)
7. ```ports``` : Exposition des ports (hôte:80 -> conteneur:80 et hôte:443 -> conteneur:443)
8. ```dns``` : Renseigner au conteneur le service DNS (le résolveur DNS en l'occurence)
9. ```environment``` : Définir les variables d'environnement nécessaires à la génération de certificats SSL (letsencrypt)
10. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Base de Données MySQL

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

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```restart``` : Donner l'instruction de redémarrer le service pour toute modification dans sa configuration
4. ```environment``` : Définir les variables d'environnement nécessaires à la création d'un utilisateur non privilégié, à sécuriser l'utilisateur root par un mot de passe et à donner un nom à la base de données
5. ```dns``` : Renseigner au conteneur le service DNS (le résolveur DNS en l'occurence)
6. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Serveur DNS public

```yml
# DNS container
dns-environment:
    container_name: ns
    # Build custom DNS image and environment
    build:
        context: ./DNS
        dockerfile: Dockerfile
    # Port mapping from ns server (53) to host (53)
    ports:
        - 53:53/udp
        - 53:53/tcp
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.20.4
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```ports``` : Exposition des ports (hôte:53 -> conteneur:53 pour udp et hôte:53 -> conteneur:53 pour tcp)
4. ```dns``` : Renseigner au conteneur le service DNS (le résolveur DNS en l'occurence)
5. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Résolveur DNS

```yml
# DNS Resolver
resolver-environment:
    container_name: resolver
    # Build custom DNS image and environment
    build:
        context: ./SERVICES_INTERNES/RESOLVER
        dockerfile: Dockerfile
    networks:
        woodytoys:
            ipv4_address: 172.16.10.3
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Serveur DNS interne

```yml
# INTERNAL DNS container
internal-dns-environment:
    container_name: internal-ns
    # Build custom DNS image and environment
    build:
        context: ./SERVICES_INTERNES/DNS
        dockerfile: Dockerfile
    networks:
        woodytoys:
            ipv4_address: 172.16.10.2
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Service Web interne

```yml
# ERP PHP Apache container
erp-environment:
    container_name: erp
    # Build custom PHP Apache image and environment
    build:
        context: ./SERVICES_INTERNES/ERP
        dockerfile: Dockerfile
    depends_on:
        - db
    # Present Working Directory Setup :
    #   copy all files from ./WEB/src/b2b to /var/www/html inside the container
    volumes:
        - ./SERVICES_INTERNES/ERP/src/b2b:/usr/local/apache2/htdocs/b2b/
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.10.4
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```depends_on``` : Définir une dépendance avec la base de données (permet la communication entre les deux services)
4. ```volumes``` : Définir le volume nécessaires pour servir le site Intranet
5. ```dns``` : Renseigner au conteneur le service DNS (le résolveur DNS en l'occurence)
6. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Postes Utilisateurs

Tous les postes utilisateurs sont identiques, si ce n'est le nom de leur containeur et leur adresse IPv4.

```yml
# DIRECTION
direction-environment:
    container_name: direction
    # Build custom DNS image and environment
    build:
        context: ./SERVICES_INTERNES/POSTES_UTILISATEURS/DIRECTION
        dockerfile: Dockerfile
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.0.2
```

1. ```container_name``` : Assigner un nom au futur containeur
2. ```build``` : Définir le contexte du Dockerfile (c'est à dire son emplacement relatif au fichier de configuration docker-compose.yml)
3. ```dns``` : Renseigner au conteneur le service DNS (le résolveur DNS en l'occurence)
4. ```networks``` : Assigner une adresse IPv4 au conteneur, au sein du réseau de l'entreprise et conformément au [[Schéma Réseau]]

## Réseau WoodyToys

```yml
networks:
    woodytoys:
        ipam:
            driver: default
            config:
                - subnet: 172.16.0.0/16
```

Définition d'un réseau, utilisé par défaut lors de la création de nouveau conteneurs, d'adresse IPv4 172.16.0.0/16.

Ce réseau correspond à l'ensemble du réseau interne de WoodyToys et comprend donc les sous-réseaux DMZ et Intranet, ainsi que le LAN interne.