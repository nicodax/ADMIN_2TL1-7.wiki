Voici le schéma du réseau WoodyToys. Il comprend les différents services à implémenter pour l'entreprise, ainsi que leurs ports et protocoles.

<a href="https://imgur.com/I3leGGx"><img src="https://i.imgur.com/I3leGGx.png" title="source: imgur.com" /></a>

## DMZ

La zone démilitarisée (DMZ) est la zone dans laquelle se trouvent les services publics, accessibles de l'extérieur comme de l'intérieur.

Le sous réseau DMZ possède l'IPv4 suivant : 172.16.20.0/24.

Plusieurs machines se trouvent dans ce sous-réseau : 
* Le Serveur Web Publique, d'adresse IPv4 172.16.20.2 et ayant ses ports 80 (http) et 443 (https) ouverts et expposés aux trafics interne et public (sinon, le Serveur Web ne serait pas "public").
* Le Serveur Mail, d'adresse IPv4 172.16.20.3 et ayant ses ports 587 (SMTP), 993 (IMAP) et 110 (POP) ouverts et expposés aux trafics interne et public (possibilité de consulter ses mails professionnels en dehors de l'entreprise).
* Le serveur DNS Public, d'adresse IPv4 172.16.20.4 et ayant son port 43 (TCP & UDP) ouvert et exposé aux trafics internes et public (possibilité de résoudre les noms de domaines du réseau DMZ depuis l'extérieur).
* Le Serveur VoIP, d'adresse IPv4 172.16.20.5 et ayant son port 5060 (VoIP) ouvert et exposé aux trafics internes et publics (commerciaux en déplacement)

## Intranet

## LAN interne

## Analyses des services

Les détails de chaque services sont disponibles dans les sections suivantes : 

* [[Analyse du service DNS]]
* [[Analyse du service mail]]
* [[Analyse du service VoIP]]
* [[Analyse du service web]]
* [[Analyse des services internes]]
* [[Analyse]] du prototype