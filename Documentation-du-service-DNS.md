Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent [ici](https://github.com/nicodax/ADMIN_2TL1-7/tree/main/DNS). 

Ils ont organisés de la manière suivante : 

* Le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/DNS/Dockerfile) rassemble les commandes nécessaire à la création de l'image docker du serveur DNS (BIND9).
* Le [fichier de zone](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/DNS/db.daxhelet.ovh) décrit la zone DNS publique. 
* Le [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/DNS/named.conf) rassemble les options de configurations du serveur DNS et pointe vers le fichier de zone.

# Description des fichiers

1. Le Dockerfile :
```Dockerfile
# Import Ubuntu 18.04 image from Dockerhub
FROM ubuntu:bionic

# Update the ubuntu image
RUN apt-get update && apt-get upgrade -y

# Install the needed dependencies to run a BIND9 server
RUN apt-get install -y bind9
RUN apt-get install -y dnsutils
RUN apt-get install -y bind9utils
RUN apt-get install -y bind9-doc

# Copy the configuration file to the ubuntu image
COPY named.conf /etc/bind/
# Copy the zone file to the ubuntu image
COPY db.daxhelet.ovh /etc/bind/zones/

# Open the port 53 to UDP and TCP trafic
EXPOSE 53/udp
EXPOSE 53/tcp

# Start the BIND9 DNS Server
CMD named -g
```

Ce fichier importe l'image docker [ubuntu:bionic](https://hub.docker.com/_/ubuntu?tab=description&page=1&name=bionic). Elle servira de base à la création du serveur DNS.

Après avoir mis l'image à jour (pour des raisons évidentes de sécurité), le Dockerfile y installe les dépendances nécessaires au bon fonctionnement de bind9 (bind9, dnsutils, bind9utils et bind9-docs).

Ensuite, il y copie le fichier de configuration (named.conf) et le fichier de zone (db.daxhelet.ovh) dans les répertoires adéquats, ce qui permettra leur utilisation par l'image docker.

Avant d'exécuter la commande de démarage du service BIN9 (```named -g```), il s'assure que l'image ouvre son port 53 aux trafic UDP et TCP.

2. Le fichier de zone (db.daxhelet.ovh) :
```
$ORIGIN daxhelet.ovh.           ; designates the start of this zone file in the namespace
$TTL 86400                      ; default time to live

@ IN SOA ns.daxhelet.ovh. admin.daxhelet.ovh. (
        2021081307              ; serial number
        21600                   ; Refresh
        3600                    ; Retry
        1209600                 ; Expire
        86400                   ; Min TTL
        )

daxhelet.ovh.   IN      NS      ns.daxhelet.ovh.
@               IN      NS      ns.daxhelet.ovh.
@               IN      MX      10 mail.daxhelet.ovh.
@               IN      A       37.187.225.10


ns              IN      A       37.187.225.10
www             IN      A       37.187.225.10
b2b             IN      A       37.187.225.10
mail            IN      A       37.187.225.10
voip            IN      A       37.187.225.10
```

Ce fichier commence par définir le nom de la zone DNS et le TTL du serveur DNS.

Ensuite, il définit le SOA (Start of Authority) de la zone DNS, ainsi que différentes informations (contact de l'administrateur de la zone, version du fichier au format YYYYMMDDXX, etc.).

Il définit ensuite les différent ns (Name Server), l'alias du serveur mail et l'IPv4 associée à la zone DNS.

Pour finir, il définit les différents A RECORDS (liens entre un alias et une adresse IPv4).

Dans l'exemple ci-dessus, on peut voir que l'adresse IPv4 du ns, du serveur mail et du serveur VoIP sont renseignées au côté de celle des sites web publiques [www.daxhelet.ovh](http://www.daxhelet.ovh/) et [b2b.daxhelet.ovh](http://b2b.daxhelet.ovh/).

3. Le fichier de configuration (named.conf) :

```bash
### DNS SERVER OPTIONS
options {
	directory "/var/cache/bind";
	
	# Allow everyone to query the DNS Server
	querylog yes;
	listen-on port 53 { any; };
	listen-on { any; };
	allow-query { any; };

	# Authoritative DNS Server
        recursion no;
        allow-transfer { none; };
};

### LOCAL ZONE
zone "daxhelet.ovh" {
    type master;
    file "/etc/bind/zones/db.daxhelet.ovh";
};
```

Pour des NS de zones importantes, il peut être intéressant de remplacer le contenu du fichier de configuration par des liens vers d'autres fichiers assurant chacun une subdivision du fichier de configuration (par exemple named.conf.options, named.conf.default-zones, named.conf.log, etc.).

Dans un soucis de simplicité, nous avons décidés de ne pas allourdir le répertoire de nombreux fichiers car la configuration est très simple et concise pour les besoins que nous en avons.

Il est donc possible de "diviser" ce fichier en deux :
* Les options.
* La zone par défaut.

Les options commencent par définir le PWD (Present Working Directory) du serveur DNS.

Ensuite elles s'assurent que le serveur accepte toutes les requêtes sur son port 53 (port réservé à TCP et UDP).

Pour finir, elles s'assurent que le serveur n'est pas de type récursif (il ne s'agit pas d'un résolveur).

La configuration locale définit la zone daxhelet.ovh. Dans l'exemple ci-dessus, le serveur DNS est le ns primaire de la zone, et le fichier de configuration pointe vers le fichier de zone de la zone DNS décrite.

# Validation

Différentes commandes permettent de s'assurer du bon fonctionnement du service DNS :

1. Depuis n'importe quelle machine :

```bash
> dig NS daxhelet.ovh

; <<>> DiG 9.16.1-Ubuntu <<>> NS daxhelet.ovh
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 42608
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;daxhelet.ovh.                  IN      NS

;; ANSWER SECTION:
daxhelet.ovh.           0       IN      NS      ns.daxhelet.ovh.

;; Query time: 40 msec
;; SERVER: 172.19.224.1#53(172.19.224.1)
;; WHEN: Sun Aug 15 23:52:14 CEST 2021
;; MSG SIZE  rcvd: 71
```

Cette commande permet de renseigner le serveur autoritaire du domaine spécifié.

2. Depuis n'importe quelle machine :
```bash
> dig soa daxhelet.ovh

; <<>> DiG 9.11.3-1ubuntu1.15-Ubuntu <<>> soa daxhelet.ovh
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 65116
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 13, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
; COOKIE: 0ff367c855b47632e3b74def611cdcee124459842c2d55a8 (good)
;; QUESTION SECTION:
;daxhelet.ovh.                  IN      SOA

;; ANSWER SECTION:
daxhelet.ovh.           86400   IN      SOA     ns.daxhelet.ovh. admin.daxhelet.ovh. 2021032801 21600 3600 1209600 86400

;; AUTHORITY SECTION:
.                       466360  IN      NS      b.root-servers.net.
.                       466360  IN      NS      j.root-servers.net.
.                       466360  IN      NS      k.root-servers.net.
.                       466360  IN      NS      f.root-servers.net.
.                       466360  IN      NS      a.root-servers.net.
.                       466360  IN      NS      m.root-servers.net.
.                       466360  IN      NS      g.root-servers.net.
.                       466360  IN      NS      e.root-servers.net.
.                       466360  IN      NS      i.root-servers.net.
.                       466360  IN      NS      l.root-servers.net.
.                       466360  IN      NS      h.root-servers.net.
.                       466360  IN      NS      d.root-servers.net.
.                       466360  IN      NS      c.root-servers.net.

;; Query time: 1 msec
;; SERVER: 127.0.0.11#53(127.0.0.11)
;; WHEN: Wed Aug 18 10:11:58 UTC 2021
;; MSG SIZE  rcvd: 325
```

Cette commande permet de renseigner le SOA du domaine spécifié.

3. Depuis n'importe quelle machine :
```bash
> dig www.daxhelet.ovh

; <<>> DiG 9.16.1-Ubuntu <<>> www.daxhelet.ovh
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52128
;; flags: qr rd ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;www.daxhelet.ovh.              IN      A

;; ANSWER SECTION:
www.daxhelet.ovh.       0       IN      A       37.187.225.10
ns.daxhelet.ovh.        0       IN      A       37.187.225.10

;; Query time: 30 msec
;; SERVER: 172.19.224.1#53(172.19.224.1)
;; WHEN: Mon Aug 16 00:00:13 CEST 2021
;; MSG SIZE  rcvd: 97
```

```bash
> dig b2b.daxhelet.ovh

; <<>> DiG 9.16.1-Ubuntu <<>> b2b.daxhelet.ovh
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 37866
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;b2b.daxhelet.ovh.              IN      A

;; ANSWER SECTION:
b2b.daxhelet.ovh.       0       IN      A       37.187.225.10

;; Query time: 70 msec
;; SERVER: 172.19.224.1#53(172.19.224.1)
;; WHEN: Sun Aug 15 23:58:56 CEST 2021
;; MSG SIZE  rcvd: 66
```

Ces commandes permettent de renseigner l'adresse IP de l'URL spécifié.

4. Depuis n'importe quelle machine :
```bash
> dig MX daxhelet.ovh

; <<>> DiG 9.16.1-Ubuntu <<>> MX daxhelet.ovh
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 42530
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;daxhelet.ovh.                  IN      MX

;; ANSWER SECTION:
daxhelet.ovh.           0       IN      MX      10 mail.daxhelet.ovh.

;; Query time: 50 msec
;; SERVER: 172.19.224.1#53(172.19.224.1)
;; WHEN: Mon Aug 16 00:03:22 CEST 2021
;; MSG SIZE  rcvd: 75
```

Cette commande permet de renseigner le serveur MAIL du domaine spécifié.



5. <b>A COMPLETER UNE FOIS QUE LE SERVICE VOIP SERA UP :</b> dig SRV

6. Depuis l'invite de commande du serveur DNS :

(entrer dans l'invite de commande d'un container docker:) ```docker exec -it CONTAINER_NAME /bin/bash```

```bash
> named-checkzone daxhelet.ovh /etc/bind/zones/db.daxhelet.ovh
zone daxhelet.ovh/IN: loaded serial 2021032801
OK
```

Dans l'exemple ci-dessus, le fichier de zone ne comporte pas d'erreurs.

6. Depuis l'invite de commande du serveur DNS :

```bash
> named-checkconf /etc/bind/named.conf
>
```

Dans l'exemple ci-dessus, le fichier de zone ne comporte pas d'erreurs (aucun message n'apparait à la suite de la commande).

# Maintenance

## Procédure pour lancer l'exécution du serveur DNS (avec docker)

Attention, notre projet fonctionne à l'aide de docker-compose. Le fichier [docker-compose.yml](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml), situé au niveau du root du projet, permet de lancer l'exécution de tous les containers en une fois à l'aide de la commande ```docker-compose up -d```. Les commandes suivantes permettent de lancer l'exécution du serveur DNS seul.

1. Vérifier si le réseau admin2tl17_woodytoys existe déjà :
```bash
> docker inspect network admin2tl17_woodytoys
```

2. Si celui-ci n'existe pas, le créer :
```bash
> docker network create --driver bridge --subnet 172.16.0.0/16 --gateway 172.16.0.254 admin2tl17_woodytoys
```

3. Construire l'image docker du service DNS (si le PWD est le dossier DNS):
```bash
> docker build -t dns .
```

4. Exécuter l'image docker du service DNS :
```bash
> docker run --name ns -d -p 53:53/tcp -p 53:53/udp --net admin2tl17_woodytoys --ip 172.16.20.3 dns
```

5. Vérifier que l'exécution s'est bien déroulée :
```bash
> docker ps
```
Le container ns devrait apparaitre.

6. Si ce n'est pas le cas, il peut être utile de consulter les logs du container afin de comprendre la raison de l'erreur :
```bash
> docker logs ns
```

## Bonnes pratiques

Après toute modification d'un fichier de configuration, il est nécessaire de reconstruire l'image docker du service et relancer l'exécution du container en question.

Dans le cas du service DNS (depuis le PWD /DNS):

```bash
> docker container stop ns
> docker container rm ns
> docker rmi dns
> docker build -t dns .
> docker run --name ns -d -p 53:53/tcp -p 53:53/udp --net admin2tl17_woodytoys --ip 172.16.20.3 dns
```

Il est plus facile (mais pas plus rapide) de relancer la construction via docker-compose, et puis d'exécuter docker-compose à nouveau :

```bash
> docker-compose build
> docker-compose up -d
```

## Procédure pour mettre à jour le logiciel serveur

Depuis l'invite de commande du serveur DNS :

```bash
> apt-get update && apt-get upgrade
```

## Procédure pour ajouter/modifier/supprimer des éléments dans le zone DNS Publique

1. Ajout d'un service à la zone DNS :

Il est nécessaire de lui attribuer un nom et une adresse IPv4 (A RECORD) dans le fichier de zone. Par exemple :

```
SERVICE_NAME IN A IPV4_ADDRESS
```

2. Modification d'un service de la zone DNS :

Il est nécessaire d'en modifier la ligne du A RECORD dans le fichier de zone.

3. Suppression d'un service de la zone DNS :

Il est nécessaire de supprimer la ligne du A RECORD dans le fichier de zone.

## Procédure pour consulter les logs du container abritant le service DNS

```bash
> docker logs ns
```

# Troubleshooting

## Procédures et collecte d'information

En cas de disfonctionnement, voici les éléments à observer pour trouver des informations de debuggage sur le serveur DNS : 

* Logs : ```docker logs ns```
* Tester la connectivité IP : depuis un autre container, ```ping 172.16.20.3```
* Tester des requêtes DNS : depuis n'importe quelle machine, ```dig daxhelet.ovh```
* Vérifier que les ports sont ouverts : depuis l'invite de commande du VP, ```nmap localhost```
* Vérifier que BIND9 est actif : depuis l'invite de commande du service DNS, ```service bind9 status```
* Vérifier l'état des configurations : depuis l'invite de commande du service DNS, ```named-checkconf /etc/bind/named.conf```
* Vérifier l'état du fichier de zone : depuis l'invite de commande du service DNS, ```named-checkzone daxhelet.ovh /etc/bind/zones/db.daxhelet.ovh```

## Erreurs rencontrées

1. Port 53 indisponible

Se référer à la section Maintenance / Procédure pour lancer l'exécution du serveur DNS (avec docker). J'y ferai référence pour annoncer l'étape qui nous a posé problème.

Après avoir construit l'image docker (étape 3). L'étape 4 ne voulait pas se laisser exécuter.

L'erreur était la suivante :

```bash
docker: Error response from daemon: driver failed programming external connectivity on endpoint ns (15c4b76d4acab9c9cbf3b922e8f81480cec4e14517f21760f541e68290fa10c6): Error starting userland proxy: listen tcp4 0.0.0.0:53: bind: address already in use.
```

Des recherches sur internet nous ont montré que l'erreur venait bien du port 53 (que nous tentions d'ouvrir sur le container docker).

L'exécution de la commande netstat nous a montré que le port 53 n'était effectivement pas disponible.

```bash
> netstat -ano | findStr "53"
TCP    0.0.0.0:5357           0.0.0.0:0              LISTENING       4
TCP    [::]:5357              [::]:0                 LISTENING       4
UDP    0.0.0.0:53             *:*                                    1976
UDP    0.0.0.0:53             *:*                                    1976
```

Nous avons essayé, sans succès, de nombreuses "solutions" trouvées sur Internet.

Il s'est finalement avéré que la version d'Ubuntu que nous faisions tourner sur notre VPS (Ubuntu 21.04) était la cause du problème.

Nous avons alors réinstallé l'OS du VPS à une version antérieure (Ubuntu 16.04 dans notre cas. Nous n'avons pas essayé avec les versions parues entre le deux extrêmes, nous ne savons donc pas à partir de quelle version ce problème au niveau du port 53 est apparu).

L'étape 4 a alors bien voulu coopérer et nous avons pu continuer sans trop de problème la configuration du serveur DNS sur notre VPS.

2. Serveur DNS inaccessible depuis Internet.

A ce moment de la configuration, notre service DNS était "up and running".

Il nous était possible d'effectuer la commande dig en précisant l'IPv4 du VPS et d'obtenir toutes les informations contenues dans le fichier de zone.

```bash
> dig @37.187.225.10 b2b.daxhelet.ovh
```

Toutefois, cette même commande sans préciser le @VPS_IP n'aboutissait à rien.

```bash
> dig b2b.daxhelet.ovh
```

Un peu de contexte: nous n'avons pas été assez proactif en cours d'année pour profiter du nom de domaine de l'EPHEC, aussi nous avons utilisé mon nom de domaine (daxhelet.ovh).

Nous n'avions pas changé le serveur DNS du nom de domaine. Celui-ci était toujours pointée vers les serveurs DNS d'OVH.

Après avoir changé cela (et attendu quelques heures que la modification s'applique), tout fonctionnait comme attendu.