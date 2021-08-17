Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

# Etat de fonctionnement

L'étape d'analyse des services internes n'a pas été réalisée au moment d'écrire ces lignes. Je vais donc lister les demandes fonctionnelles (issues du cahier des charges et formulées selon la [grille d'évaluation](https://docs.google.com/spreadsheets/d/1qiN9JM7siSJtuPS8yzW4wMV0-qt3k7oB8A_fl6SNHRQ/edit#gid=2022589693)) et indiquer leur état de réalisation :

- [x] Résolution DNS :
    - [x] Le résolveur DNS est déployé.
    - [x] Le résolveur DNS est configuré et accessible sur les postes utilisateurs (en interne).
- [x] Zone DNS interne :
    - [x] Le serveur DNS interne est déployé et disponible (en interne uniquement).
    - [x] Les services internes (résolveur, intranet, serveur DNS) sont renseignés dans la zone interne.
    - [x] La zone reverse est correctement définie dans la zone interne pour les services internes.
- [x] Intranet :
    - [x] Le site intranet fournit une page HTML dynamique (PHP/MySQL) capable de récupérer et d'ajouter des données de la BDD.
    - [x] Le site intranet est accessible depuis l'intérieur du réseau mais pas depuis l'extérieur.
- [x] Postes utilisateurs :
    - [x] Un poste utilisateur est modélisé pour chaque département de WoodyToys.
    - [x] L'adressage IPv4 de chaque poste utilisateur correspond au [[Schéma Réseau]] de WoodyToys.
    - [x] Les postes utilisateurs disposent des logiciels aux test de connectivité (ping et dig), à la consultation d'Internet (elinks) et à la consultation de leurs emails (mutt).

# Organisation des fichiers

```bash
.
├── DNS
│   ├── Dockerfile
│   ├── conf
│   │   └── named.conf
│   └── master
│       ├── 10.16.172.in-addr.arpa
│       └── woodytoys.interne
├── ERP
│   ├── Dockerfile
│   ├── config
│   │   └── vhost.conf
│   └── src
│       └── b2b
│           └── index.php
├── POSTES_UTILISATEURS
│   ├── COMMERCIAUX
│   │   └── Dockerfile
│   ├── COMPTABILITE
│   │   └── Dockerfile
│   ├── DIRECTION
│   │   └── Dockerfile
│   ├── OUVRIERS
│   │   └── Dockerfile
│   └── SECRETARIAT
│       └── Dockerfile
└── RESOLVER
    ├── Dockerfile
    └── conf
        └── named.conf
```

Cette organisation permet de séparer chaque service interne dans son propre répertoire.

1. Service DNS interne :

```bash
.
├── Dockerfile
├── conf
│   └── named.conf
└── master
    ├── 10.16.172.in-addr.arpa
    └── woodytoys.interne
```

Les fichiers sont logiquement séparés afin de facilement retrouver les configurations du serveur DNS (/conf) et les fichiers de zone (/master).

2. Service Intranet :

```bash
.
├── Dockerfile
├── config
│   └── vhost.conf
└── src
    └── b2b
        └── index.php
```

Il s'agit d'une copie (presque, le fichier index.php est légèrement modifié afin de permettre la différenciation entre les deux, et le site HTML statique a été retiré) carbone du serveur PHP Apache du service WEB. Se référer à l'[[Etat des configurations du service web]] pour plus d'informations sur l'organisation des fichiers.

3. Postes utilisateurs

```bash
.
├── COMMERCIAUX
│   └── Dockerfile
├── COMPTABILITE
│   └── Dockerfile
├── DIRECTION
│   └── Dockerfile
├── OUVRIERS
│   └── Dockerfile
└── SECRETARIAT
    └── Dockerfile
```

Pour s'y retrouver facilement, chaque département dispose de son propre dossier. Cela permet de facilement différencier chaque poste utilisateur car ils sont tous identiques en tout point, à l'exception des noms d'utilisateurs.

4. Service résolveur DNS :

```bash
.
├── Dockerfile
└── conf
    └── named.conf
```

Il n'est pas nécessaire de renseigner des fichiers de zones pour un résolveur DNS. Ainsi, seules les configurations se retrouvent dans le répertoire du résolveur DNS.

# Configurations

La configuration des services internes nécessite différents containers docker :
* Un serveur DNS BIND9 (construit à partir de l'image [ubuntu:bionic](https://hub.docker.com/_/ubuntu)).
* Un serveur PHP Apache (image [php:8.0-apache](https://hub.docker.com/_/php)) pour le service intranet.
* Un poste utilisateur pour chaque département de l'entreprise (chacun construit à partir de l'image [ubuntu:bionic](https://hub.docker.com/_/ubuntu)).
* Un résolveur DNS BIND9 (construit à partir de l'image [ubuntu:bionic](https://hub.docker.com/_/ubuntu)).

## Résolveur DNS

Le [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/RESOLVER/conf/named.conf) peut être divisé en deux sections :

1. Les options :

```conf
options {
	directory "/var/cache/bind";
	
	# Allow queries
	listen-on port 53 { any; };
	listen-on { any; };

    ## Recursive Server
	recursion yes;
	dnssec-validation no;
    # Only allow recursion for the WoodyToys network
	allow-recursion { 
        127.0.0.1; 
        172.16.0.0/16;
    };
};
```

Ce fichier contient les directives nécessaires à la configuration des options du serveur DNS BIND9.

2. La zone locale :

```conf
### LOCAL ZONE
# Internal zone
zone "woodytoys.interne" {                                                                                                                                                              
    type forward;     
    # Forward to the internal DNS Server                                                                                                                                                      
    forwarders { 172.16.10.2; };                                                                                                                                            
    forward only;                                                                                                                                                           
};                                                                                                                                                                          

# Internal reverse zone                                                                                                                                                                           
zone "10.16.172.in-addr.arpa" {                                                                                                                                                     
    type forward;     
    # Forward to the internal DNS Server                                                                                                                                                      
    forwarders { 172.16.10.2; };                                                                                                                                            
    forward only;                                                                                                                                                           
};  

# Woody Toys domain name zone
zone "daxhelet.ovh" {                                                                                                                                                              
    type forward; 
    # Forward to the public DNS Server                                                                                                                                                          
    forwarders { 172.16.20.4; };                                                                                                                                            
    forward only;                                                                                                                                                           
};
```

Ce fichier permet de déclarer les zones locales et de renseigner le serveur d'autorité de chaque zone.

## Serveur DNS Interne

1. Le [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/conf/named.conf) :

```conf
### DNS SERVER OPTIONS
options {
	directory "/var/cache/bind";

	# Only allow queries from the WoodyToys network
	listen-on port 53 { any; };
	listen-on { any; };
	allow-query { 
		172.16.0.0/16;
	};

	pid-file "/var/run/named/named.pid";

	# Authoritative server
	allow-recursion { none; };
    recursion no;
    allow-transfer { none; };
};

### LOCAL ZONE
# Internal zone
zone "woodytoys.interne" IN { 
	type master;                                                            
	file "/etc/bind/master/db.woodytoys.interne";                                    
};

# Internal reverse zone
zone "2.16.172.in-addr.arpa" IN {                                                       
        type master;                                                            
        file "/etc/bind/master/2.16.172.in-addr.arpa";                                  
};
```

Tout comme le fichier de configuration du résolveur DNS, il est possible de diviser ce fichier en une section options et une section zone locale.

A la différence du résolveur, le serveur DNS n'est pas récursif (il est donc autoritaire). De plus, dans la section zone locale, il ne pointe pas vers un autre serveur DNS mais vers un fichier de zone (voir plus bas pour la configuration d'un fichier de zone).

Il renseigne à la fois la zone locale interne mais aussi la zone reverse interne.

2. Le [fichier de zone](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/master/db.woodytoys.interne) :

```
$TTL 604800
@       IN      SOA             ns.woodytoys.interne.       admin.woodytoys.interne. (
                2021081601      ; Serial
                604800          ; Refresh
                86400           ; Retry
                2419200         ; Expire
                604800 )        ; Negative Cache TTL

woodytoys.interne.  IN      NS      ns.woodytoys.interne.

ns                  IN      A       172.16.10.2  
resolver            IN      A       172.16.10.3 
erp                 IN      A       172.16.10.4 
```

Ce fichier définit les RR de la zone DNS interne de WoodyToys.

3. Le [fichier de zone reverse](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/master/10.16.172.in-addr.arpa) :

```
$TTL 86400; 24 hours could have been written as 24h or 1d
$ORIGIN 10.16.172.IN-ADDR.ARPA.

@        IN     SOA             ns.woodytoys.interne.        admin.woodytoys.interne. (
                2021081601      ; Serial
                604800          ; refresh
                86400           ; Retry
                2419200         ; Expire
                604800)         ; Negative Cache TTL

        IN      NS      ns.woodytoy.interne.

1       IN      PTR     ns.woodytoys.interne.
2       IN      PTR     resolv.woodytoys.interne.
3       IN      PTR     erp.woodytoys.interne.
```

Ce fichier définit la zone DNS interne inverse de WoodyToys.

## Intranet

Comme énoncé précédemment, il s'agit pratiquement d'une copie carbonne du service web publique. Se référer à l'[[Etat des configurations du service web]] pour plus d'informations.

Notes:
* Le service intranet ne possède pas de site HTML statique (une des deux configurations du virtual host a donc disparue).
* Le contenu HTML de la page PHP est légèrement modifiée afin de permettre une différenciation aisée entre les deux pages web.

Liens vers les fichiers du service Intranet :
* [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/config/vhost.conf).
* [fichier PHP](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/ERP/src/b2b/index.php).

## Dockerfiles

Tous les fichiers Dockerfile sont commentés de façon complète et leur compréhension est aisée. Je ne détaillerai pas leur contenu ici.

Lien vers le [fichier de configuration docker-compose](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

1. Résolveur DNS interne :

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

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/RESOLVER/Dockerfile).

Ensuite une adresse IPv4 est assignée au container.

2. Serveur DNS interne :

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

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/Dockerfile).

Ensuite une adresse IPv4 est assignée au container.

3. Serveur PHP Apache (intranet) :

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
    # Port mapping from Apache (80) to host (8000)
    dns:
        - 172.16.10.3
    networks:
        woodytoys:
            ipv4_address: 172.16.10.4
```

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/DNS/Dockerfile).

Le container erp est alors lié à celui de la base de données (se référer à l'[[Etat des configurations du service web]] pour plus d'informations sur la configuration de la base de données).

Le fichier PHP est copié à l'emplacement ad hoc dans le container.

Enfin, une adresse IPv4 lui est attribuée et le résolveur DNS est configuré sur le container.

4. Exemple pour le poste utilisateur de la direction (valable pour tous les autres départements) :

```yml
### POSTES UTILISATEURS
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

docker-compose construit l'image docker définie dans le [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/SERVICES_INTERNES/POSTES_UTILISATEURS/DIRECTION/Dockerfile).

Ensuite, une adresse IPv4 lui est attribuée et le résolveur DNS est configuré sur le container.