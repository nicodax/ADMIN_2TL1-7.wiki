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

Chaque service et poste utilisateur possède une section dans le fichier de configuration. La suite de ce document sera consacré à leur description.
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