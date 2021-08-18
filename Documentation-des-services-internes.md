Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

# Organisation des configurations & description des fichiers

L'organisation et la descriptions des fichiers des services internes sont décrites dans la section [[Etat des configurations des services internes]] denotre Wiki.

* Serveur DNS interne :
    * [Fichier de configuration du serveur DNS interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/conf/named.conf) contient les directives du SOA interne pour sa zone locale ainsi que sa zone reverse.
    * [Fichier de zone du serveur DNS interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/master/db.woodytoys.interne) contient les RR de la zone interne.
    * [Fichier de zone inverse du serveur DNS interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/master/10.16.172.in-addr.arpa) contient les RR de la zone interne inverse.
    * [Dockerfile du serveur DNS interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du serveur DNS interne.
* Intranet :
    * [Fichier de configuration du serveur web PHP Apache interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/config/vhost.conf) contient les directives de configuration du serveur web PHP Apache ainsi que son VirtualHost pour l'hébergement du site intranet (http://erp.woodytoys.interne).
    * [Dockerfile du serveur web PHP Apache interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du serveur web PHP Apache.
    * [Fichier PHP du serveur web PHP Apache interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/src/b2b/index.php) contient la programmation PHP et HTML du site intranet.
* Postes utilisateurs :
    * [Dockerfile du poste utilisateur de la direction](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/DIRECTION/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du poste utilisateur de la direction.
    * [Dockerfile du poste utilisateur du secrétariat](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/SECRETARIAT/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du poste utilisateur du secrétariat.
    * [Dockerfile du poste utilisateur de la comptabilité](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/COMPTABILITE/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du poste utilisateur de la comptabilité.
    * [Dockerfile du poste utilisateur des commerciaux](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/COMMERCIAUX/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du poste utilisateur des commerciaux.
    * [Dockerfile du poste utilisateur des ouvries](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/OUVRIERS/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du poste utilisateur des ouvriers.
* Résolveur DNS interne :
    * [Fichier de configuration du résolveur DNS interne ](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/RESOLVER/conf/named.conf) contient les directives du résolveur DNS interne pour sa zone locale, sa zone reverse et la zone publique de l'entreprise.
    * [Dockerfile du résolveur DNS interne](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/RESOLVER/Dockerfile) contient les instructions nécessaires à la construction de l'image Docker du résolveur DNS interne.


# Validation

Différentes commandes permettent de s'assurer le bon fonctionnement des services internes :

1. Depuis n'importe quelle machine du réseau interne :

```bash
> dig ns woodytoys.interne

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> ns woodytoys.interne
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 55531
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 1f9575456a6a74632b201e07611cdc715e8f83e11b40b809 (good)
;; QUESTION SECTION:
;woodytoys.interne.             IN      NS

;; ANSWER SECTION:
woodytoys.interne.      604800  IN      NS      ns.woodytoys.interne.

;; ADDITIONAL SECTION:
ns.woodytoys.interne.   604800  IN      A       172.16.10.2

;; Query time: 1 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:09:53 UTC 2021
;; MSG SIZE  rcvd: 107
```

Cette commande permet de renseigner le serveur autoritaire du domaine spécifié.

2. Depuis n'importe quelle machine du réseau interne :
```bash
> dig soa woodytoys.interne

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> soa woodytoys.interne
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 13887
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 7a54c2606c57a8a1f5c074e6611cdd2fbb47a8e19b166ebc (good)
;; QUESTION SECTION:
;woodytoys.interne.             IN      SOA

;; ANSWER SECTION:
woodytoys.interne.      604693  IN      SOA     ns.woodytoys.interne. admin.woodytoys.interne. 2021081601 604800 86400 2419200 604800

;; AUTHORITY SECTION:
woodytoys.interne.      604610  IN      NS      ns.woodytoys.interne.

;; ADDITIONAL SECTION:
ns.woodytoys.interne.   604610  IN      A       172.16.10.2

;; Query time: 0 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:13:03 UTC 2021
;; MSG SIZE  rcvd: 149
```

Cette commande permet de renseigner le SOA du domaine spécifié.

3. Depuis n'importe quelle machine du réseau interne :

```bash
> dig ns.woodytoys.interne

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> ns.woodytoys.interne
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48652
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 39f49854010655e2022f19c4611cddb3bd057f08e97f44b3 (good)
;; QUESTION SECTION:
;ns.woodytoys.interne.          IN      A

;; ANSWER SECTION:
ns.woodytoys.interne.   604800  IN      A       172.16.10.2

;; AUTHORITY SECTION:
woodytoys.interne.      604478  IN      NS      ns.woodytoys.interne.

;; Query time: 1 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:15:15 UTC 2021
;; MSG SIZE  rcvd: 107
```

```bash
> dig resolver.woodytoys.interne

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> resolver.woodytoys.interne
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 233
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: d0c4cdc6cf77ed67a839f032611cde1c0c5c25c84589c258 (good)
;; QUESTION SECTION:
;resolver.woodytoys.interne.    IN      A

;; ANSWER SECTION:
resolver.woodytoys.interne. 604800 IN   A       172.16.10.3

;; AUTHORITY SECTION:
woodytoys.interne.      604373  IN      NS      ns.woodytoys.interne.

;; ADDITIONAL SECTION:
ns.woodytoys.interne.   604695  IN      A       172.16.10.2

;; Query time: 1 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:17:00 UTC 2021
;; MSG SIZE  rcvd: 132
```

```bash
> dig erp.woodytoys.interne

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> erp.woodytoys.interne
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20390
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 538f0516de47dd0615dfa5bb611cde04b8af3d727a603735 (good)
;; QUESTION SECTION:
;erp.woodytoys.interne.         IN      A

;; ANSWER SECTION:
erp.woodytoys.interne.  552927  IN      A       172.16.10.4

;; AUTHORITY SECTION:
woodytoys.interne.      604397  IN      NS      ns.woodytoys.interne.

;; ADDITIONAL SECTION:
ns.woodytoys.interne.   604719  IN      A       172.16.10.2

;; Query time: 0 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:16:36 UTC 2021
;; MSG SIZE  rcvd: 127
```

Ces commandes permettent de renseigner l'adresse IP de l'URL spécifié.

4. Depuis l'invite de commande du serveur DNS :

(entrer dans l'invite de commande d'un container docker:) ```docker exec -it CONTAINER_NAME /bin/bash```

```bash
> named-checkzone woodytoys.interne /etc/bind/master/db.woodytoys.interne
zone woodytoys.interne/IN: loaded serial 2021081601
OK
```

Dans l'exemple ci-dessus, le fichier de zone ne comporte pas d'erreurs.

5. Depuis l'invite de commande du serveur DNS :

```bash
> named-checkconf /etc/bind/named.conf
>
```

Dans l'exemple ci-dessus, le fichier de zone ne comporte pas d'erreurs (aucun message n'apparait à la suite de la commande).

6. Depuis l'invite de commande d'un poste utiisateur :

```bash
> elinks http://erp.woodytoys.interne
```

Cette commande permet d'accéder au site intranet de WoodyToys. L'entrée et l'envoi de données via le formulaire devrait être possible, et les données envoyées doivent également se retrouver affichées sur le site https://b2b.daxhelet.ovh.

# Maintenance

Attention, notre projet fonctionne à l'aide de docker-compose. Le fichier [docker-compose.yml](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml), situé au niveau du root du projet, permet de lancer l'exécution de tous les containers en une fois à l'aide de la commande ```docker-compose up -d```. Les commandes suivantes permettent de lancer l'exécution d'un service seul.

## Procédure pour lancer l'exécution du service DNS interne (avec docker)

1. Vérifier si le réseau admin2tl17_woodytoys existe déjà :
```bash
> docker inspect network admin2tl17_woodytoys
```

2. Si celui-ci n'existe pas, le créer :
```bash
> docker network create --driver bridge --subnet 172.16.0.0/16 --gateway 172.16.0.254 admin2tl17_woodytoys
```

3. Construire l'image docker du service DNS interne (si le PWD est le dossier SERVICE_INTERNE/DNS):
```bash
> docker build -t dns-interne .
```

4. Exécuter l'image docker du service DNS interne :
```bash
> docker run --name internal-ns -d --net admin2tl17_woodytoys --ip 172.16.10.2 dns-interne
```

5. Vérifier que l'exécution s'est bien déroulée :
```bash
> docker ps
```
Le container internal-ns devrait apparaitre.

6. Si ce n'est pas le cas, il peut être utile de consulter les logs du container afin de comprendre la raison de l'erreur :
```bash
> docker logs internal-ns
```

## Procédure pour lancer l'exécution du résolveur DNS interne (avec docker)

1. Vérifier si le réseau admin2tl17_woodytoys existe déjà :
```bash
> docker inspect network admin2tl17_woodytoys
```

2. Si celui-ci n'existe pas, le créer :
```bash
> docker network create --driver bridge --subnet 172.16.0.0/16 --gateway 172.16.0.254 admin2tl17_woodytoys
```

3. Construire l'image docker du résolveur DNS interne (si le PWD est le dossier SERVICE_INTERNE/RESOLVER):
```bash
> docker build -t resolv .
```

4. Exécuter l'image docker du service DNS interne :
```bash
> docker run --name resolver -d --net admin2tl17_woodytoys --ip 172.16.10.3 resolv
```

5. Vérifier que l'exécution s'est bien déroulée :
```bash
> docker ps
```
Le container resolver devrait apparaitre.

6. Si ce n'est pas le cas, il peut être utile de consulter les logs du container afin de comprendre la raison de l'erreur :
```bash
> docker logs resolver
```

## Procédure pour lancer l'exécution du service Intranet (avec docker)

1. Vérifier si le réseau admin2tl17_woodytoys existe déjà :
```bash
> docker inspect network admin2tl17_woodytoys
```

2. Si celui-ci n'existe pas, le créer :
```bash
> docker network create --driver bridge --subnet 172.16.0.0/16 --gateway 172.16.0.254 admin2tl17_woodytoys
```

3. Construire l'image docker du service Intranet (si le PWD est le dossier SERVICE_INTERNE/ERP):
```bash
> docker build -t erp .
```

4. Exécuter l'image docker du service DNS interne :
```bash
> docker run --name erp -d --net admin2tl17_woodytoys --ip 172.16.10.4 erp
```

5. Vérifier que l'exécution s'est bien déroulée :
```bash
> docker ps
```
Le container erp devrait apparaitre.

6. Si ce n'est pas le cas, il peut être utile de consulter les logs du container afin de comprendre la raison de l'erreur :
```bash
> docker logs erp
```

## Procédure pour lancer l'exécution d'un poste utilisateur (avec docker)

1. Vérifier si le réseau admin2tl17_woodytoys existe déjà :
```bash
> docker inspect network admin2tl17_woodytoys
```

2. Si celui-ci n'existe pas, le créer :
```bash
> docker network create --driver bridge --subnet 172.16.0.0/16 --gateway 172.16.0.254 admin2tl17_woodytoys
```

3. Construire l'image docker du poste utilisateur (si le PWD est le dossier SERVICE_INTERNE/NOM_DU_POSTE_UTILISATEUR):
```bash
> docker build -t NOM_DU_POSTE_UTILISATEUR .
```

4. Exécuter l'image docker du service DNS interne :
```bash
> docker run --name NOM_DU_POSTE_UTILISATEUR -d --net admin2tl17_woodytoys --ip 172.16.0.X NOM_DU_POSTE_UTILISATEUR
```

5. Vérifier que l'exécution s'est bien déroulée :
```bash
> docker ps
```
Le container NOM_DU_POSTE_UTILISATEUR devrait apparaitre.

6. Si ce n'est pas le cas, il peut être utile de consulter les logs du container afin de comprendre la raison de l'erreur :
```bash
> docker logs NOM_DU_POSTE_UTILISATEUR
```

## Bonnes pratiques

Après toute modification d'un fichier de configuration, il est nécessaire de reconstruire l'image docker du service et relancer l'exécution du container en question.

Par exemple :

```bash
> docker container stop CONTAINER_NAME
> docker container rm CONTAINER_NAME
> docker rmi IMAGE_NAME
> docker build -t IMAGE_NAME .
> docker run --name CONTAINER_NAME -d --net admin2tl17_woodytoys --ip SERVICE_IPv4 IMAGE_NAME
```

Il est plus facile (mais pas plus rapide) de relancer la construction via docker-compose, et puis d'exécuter docker-compose à nouveau :

```bash
> docker-compose build
> docker-compose up -d
```

## Procédure pour mettre à jour le logiciel des services

Depuis l'invite de commande du service à mettre à jour :

```bash
> apt-get update && apt-get upgrade
```

## Procédure pour ajouter/modifier/supprimer des éléments dans le zone DNS interne

1. Ajout d'un service à la zone DNS interne :

Il est nécessaire de lui attribuer un nom et une adresse IPv4 (A RECORD) dans le fichier de zone. Par exemple :

```
SERVICE_NAME IN A IPV4_ADDRESS
```

2. Modification d'un service de la zone DNS interne :

Il est nécessaire d'en modifier la ligne du A RECORD dans le fichier de zone.

3. Suppression d'un service de la zone DNS interne :

Il est nécessaire de supprimer la ligne du A RECORD dans le fichier de zone.

## Procédure pour ajouter un poste utilisateur :

1. Création d'un nouveau Dockerfile (se référer aux autres Dockerfiles des postes utilisateurs (par exemple, celui de la [direction](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/DIRECTION/Dockerfile)).

2. Ajout d'une section pour le nouveau poste utilisateur dans le [fichier de configuration docker-compose](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

```yml
# NOUVEAU DEPARTEMENT
nouveau-departement-environment:
    container_name: nouveau-departement
    # Build custom DNS image and environment
    build:
        context: ./SERVICES_INTERNES/POSTES_UTILISATEURS/NOUVEAU_DEPARTEMENT
        dockerfile: Dockerfile
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.0.X
```

3. Relancer docker-compose avec la commande ```docker-compose up -d --build```

## Procédure pour appliquer des modifications du site intranet PHP

1. Modification en environment de développement :

Il est bien entendu nécessaire de stage les modifications, de les commit (en respectant la structure de rédaction d'un commit) et enfin de les push sur l'origin du repository GitHub.

Ensuite, CircleCI prend la main et déploiera seul les modifications sur le VPS.

Attention, une erreur peut survenir lors du déploiement. Vérifier les logs de circleCi pour plus d'informations en cas d'erreur.

2. Modification en environnement de production (sur le VPS) :

Après avoir modifié le contenu du fichier PHP, il suffit simplement de sauvegarder les modifications pour les appliquer immédiatement.

## Procédure pour héberger un site supplémentaire sur le serveur intranet :

1. Créer le fichier de la page web (HTML ou CSS) et l'enregistrer à l'endroit adéquat dans l'arborescence du repository.
2. Adapter le [fichier de configuration du serveur Intranet](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/config/vhost.conf) en y ajoutant un VirtualHost :

```conf
# Virtual host for my-new-domain-name.woodytoys.interne
<VirtualHost *:80>
  DocumentRoot "/usr/local/apache2/htdocs/my-new-domain-name"
  ServerName my-new-domain-name.woodytoys.interne
</VirtualHost>
```
3. Renseigner le nouveau nom de domaine dans les zones internes et reverse du SOA interne (cfr plus haut dans cette section du Wiki).

## Procédure pour consulter les logs du container d'un service

```bash
> docker logs CONTAINER_NAME
```
# Troubleshooting

## Procédures et collecte d'information

En cas de disfonctionnement du DNS, se référer à la section [[Documentation du service DNS]].

Pour le reste, les commandes suivantes permettent de récupérer des informations :
* Afficher la liste de tous les containers docker (en exécution ou non) : ```docker ps -a```
* Afficher les logs d'un container en particulier : ```docker logs CONTAINER_NAME```
* Afficher les ports à l'écoute du VPS : ```netstat -lta```

## Erreurs rencontrées

Cette erreur fait référence au service Web publique. Etant donné que la section [[Documentation du service web publique]] n'existe pas, je la renseignerai ici.

https://letsencrypt.org/fr/docs/rate-limits/

La page web ci-dessus explique les limites d'utilisation de Let's Encrypt (que j'ai dépassées).

Lorsque je lance mes services avec docker-compose, le container du serveur web PHP Apache ne reste pas Up plus de quelques secondes avant de crasher et puis de redémarrer (ce qui relance le cycle).

En consultant les logs du container, je constate ceci :

```bash
----------------------------------------------------------------
 Running /usr/local/bin/launcher.sh to check for letsencrypt certificate and renewal
--------------------------------------------------------------- -
Checking if certificate [/etc/letsencrypt/live/daxhelet.ovh/privkey.pem] exist ).
Certificate file [/etc/letsencrypt/live/daxhelet.ovh/privkey.pem] does not exist
Requesting certificates for [certbot -n certonly --no-self-upgrade --agree-tos --standalone -m "he201753@students.ephec.be" -d daxhelet.ovh -d www.daxhelet.ovh -d b2b.daxhelet.ovh]
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Obtaining a new certificate
An unexpected error occurred:
There were too many requests of a given type :: Error creating new order :: too many certificates (5) already issued for this exact set of domains in the last 168 hours: b2b.daxhelet.ovh,daxhelet.ovh,www.daxhelet.ovh: see https://letsencrypt.org/docs/rate-limits/
Please see the logfiles in /var/log/letsencrypt for more details.
Linking certificate folder
ln: failed to create symbolic link '/etc/letsencrypt/certs': File exists
Launching apache2.
AH00526: Syntax error on line 39 of /etc/apache2/sites-enabled/myvhost.conf:
SSLCertificateFile: file '/etc/letsencrypt/certs/cert.pem' does not exist or is empty
```

La limite de certificats a été largement dépassée. Il est donc impossible de générer un nouveau certificat avant le début d'une nouvelle semaine.

La solution à cette erreur est donc évidente : attendre une semaine.