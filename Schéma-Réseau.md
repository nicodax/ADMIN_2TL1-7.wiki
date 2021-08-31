Voici le schéma du réseau WoodyToys. Il comprend les différents services à implémenter pour l'entreprise, ainsi que leurs ports et protocoles.

<a href="https://imgur.com/I3leGGx"><img src="https://i.imgur.com/I3leGGx.png" title="source: imgur.com" /></a>

## DMZ

La zone démilitarisée (DMZ) est la zone dans laquelle se trouvent les services publics, accessibles de l'extérieur comme de l'intérieur.

Le sous réseau DMZ possède l'IPv4 suivant : 172.16.20.0/24.

Plusieurs machines se trouvent dans ce sous-réseau : 
* Le Serveur Web Publique, d'adresse IPv4 172.16.20.2 et ayant ses ports 80 (http) et 443 (https) ouverts et expposés aux trafics interne et public (sinon, le Serveur Web ne serait pas "public").
* Le Serveur Mail, d'adresse IPv4 172.16.20.3 et ayant ses ports 587 (SMTP), 993 (IMAP) et 110 (POP) ouverts et expposés aux trafics interne et public (possibilité de consulter ses mails professionnels en dehors de l'entreprise).
* Le serveur DNS Public, d'adresse IPv4 172.16.20.4 et ayant son port 53 (TCP & UDP) ouvert et exposé aux trafics internes et public (possibilité de résoudre les noms de domaines du réseau DMZ depuis l'extérieur).
* Le Serveur VoIP, d'adresse IPv4 172.16.20.5 et ayant son port 5060 (VoIP) ouvert et exposé aux trafics internes et publics (commerciaux en déplacement)

## Intranet

Le sous-réseau Intranet est dédié aux serveurs internes de l'entreprise. Cela permet un accès exclusif à ces services depuis les machines du réseau interne (DMZ, Intranet et LAN interne).

Le sous-réseau Intranet possède l'IPv4 suivante : 172.16.10.0/24.

Plusieurs machines se trouvent dans ce sous-réseau : 
* Le Serveur DNS interne, d'adresse IPv4 172.16.10.2 et ayant son port 53 (TCP & UDP) ouvert et exposé au trafic interne.
* Le Résolveur DNS interne, d'adresse IPv4 172.16.10.3 et ayant son port 53 (TCP & UDP) ouvert et exposé au trafic interne.
* Le Serveur Web interne, d'adresse IPv4 172.16.10.4 et ayant son port 80 (HTTP) ouvert et exposé au trafic interne.
* La Base de Données, d'adresse IPv4 172.16.10.5 et ayant son port 3306 (MySQL) ouvert et exposé au trafic interne.

## LAN interne

Le LAN interne est dédié aux postes utilisateurs de l'entreprise. Il possède l'adresse IPv4 suivante : 172.16.0.0/24.

Il existe un poste utilisateur par département au sein de l'entreprise : 
* Le poste utilisateur de la direction, d'adresse IPv4 172.16.0.2.
* Le poste utilisateur du secrétariat, d'adresse IPv4 172.16.0.3.
* Le poste utilisateur de la comptabilité, d'adresse IPv4 172.16.0.4.
* Le poste utilisateur des commerciaux, d'adresse IPv4 172.16.0.5.
* Le poste utilisateur des ouvriers, d'adresse IPv4 172.16.0.6.

Chaque requête de poste utilisateur est considéré comme du trafic interne, aussi ils ont accès à tous les services fournis par l'entreprise (ceux de la zone DMZ comme ceux de l'Intranet).

## Analyses des services

Les détails de chaque services sont disponibles dans les sections suivantes : 

* [[Analyse du service DNS]]
* [[Analyse du service mail]]
* [[Analyse du service VoIP]]
* [[Analyse du service web]]
* [[Analyse des services internes]]
* [[Analyse]] du prototype