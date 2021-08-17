Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

# Cahier des charges

Il est nécessaire de concevoir un nouveau plan d'adressage en téléphonie IP.

L'entreprise doit être accessible en Voice over IP (VoIP) depuis internet afin d'être contactée. Ces appels doivent être redirigés sur le poste de la secrétaire.

Les employés de l'entreprise doivent pouvoir communiquer entre eux (au sein de l'entreprise) mais aussi depuis l'extérieur.

Les communications identifiées sont les suivantes :

* Les ouvriers disposent d'un poste de téléphonie IP dans leur atelier et dans le hangar (permet de joindre les autres départments internes).
* La secrétaire dispose d'un PC sur lequel se trouve un soft-téléphone. Celui-ci lui permet de contacter n'importe qui.
* Le service comptable est répartit dans deux bureaux et dispose d'un numéro unique permettant de contacter le premier comptable disponible, ainsi que d'un numéro spécifique à chaque bureau. Les comptables peuvent joindre n'importe qui, à l'exception du directeur.
* Les commerciaux son réunis dans un même bureau. Ils peuvent joindre n'imorte qui, à l'exception du directeur. Ils disposent également de smartphones avec lesquels ils peuvent téléphoner en déplacement.
* La direction dispose d'un numéro capable de joindre n'importe qui (mais ne peut pas être joint directement: les appels deuvent transiter par la secrétaire).

Les employés doivent pouvoir disposer d'une boîte vocale.

De plus, l'entreprise est engagée dans le rachat d'une entreprise concurrente. Il est demandé d'étudier la fusion des deux réseaux téléphoniques. Cela signifie que :
* Les deux plans d'adressage doivent être fusionnés en minimisant les changements nécessaires.
* Les deux serveurs de téléphonie doivent être configurés pour que les deux sites puissent se contacter en utilisant le nouveau plan d'adressage interne.

Finalement, il est demandé d'explorer des fonctionnalités supplémentaires comme, par exemple, la visio-conférence ou l'utilisation de téléphones/passerelles SIP vers la téléphonie classique.

# Besoins techniques

* Configurer un serveur VoIP accessible deuis Internet.
* Configurer le service DNS pour rediriger les appels extérieurs entrants.
* Configurer le service DNS pour répartir correctement les appels en fonction du destinataire.
* Allouer un espace de stockage pour les boîtes vocales des employés.
* Etablir un plan d'adressage simple, adaptable facilement et correspondant au besoins de l'entreprise.
* Configurer la visioconférence.
* Etablir des passerelles SIP pour joindre le service à la téléphonie classique.
* Mettre en place un firewall pour sécuriser le service.

# Identification et comparaison des solutions possibles

<details>
<summary><b>Solution A : Asterisk</b></summary>

> Asterisk is basically the gold standard when it comes to open source VoIP systems. It's an open source PBX platform that is used around the world by a variety of businesses of all sizes. In fact, many providers of cloud-based PBX solutions use Asterisk to power their service.

Asterisk est un autocommutateur téléphonique privé (PABX) pour les systèmes opératoires GNU/Linux.

Il s'agit du leader sur le marché des PBX VoIP open-source. Il fonctionne avec la plupart des téléphones et softphones compatibles avec SIP.

Il permet la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente, etc. Il est possible d'ajouter l'utilisation des visioconférences par le biais de modules supplémentaires.

Son principal avantage est donc son énorme liste de features (qui continue à grandir d'année en année).

La plateforme Asterisk PBX est complètement gratuite et open-source, il est donc possible de la déployer et de la modifier selon les besoins, sans avoir à payer quoi que ce soit.

</details>

<details>
<summary><b>Solution B : Elastix/3CX Phone System</b></summary>

> This open source software package (Elastix) offers a complete unified communications solution, which includes an IP PBX, combined with fax, email, IM and collaboration functions. Elastix was originally based on the Asterisk platform and is used by many entrepreneurs who need a convenient and flexible communications solution for their new business. It's completely free to use, no matter the size of your business.

> 3CX is a business phone system that has received many positive comments from companies that use it, with many users praising how simple it is to operate. It offers features that let you work with both standard PSTN and VoIP phone systems. The whole platform is easy to set up and can run on a Windows server. This feature will be quite welcome for those who would rather avoid having to configure a Linux box just to deploy their own PBX.

Il semblerait que 3CX ait racheté Elastix en 2016, aussi je les grouperai dans la même catégorie.

3CX est un PBX basé sur la technologie SIP. Il permet d'effectuer des appels via la téléphonie publique (PSTN) ou via les services VoIP. Il permet également la visio-conférence.

3CX est compatible avec Windows, Linux et Raspberry Pi, mais n'est pas open-source.

Ce logiciel a l'avantage d'être facile à déployer et à administrer.

</details>

<details>
<summary><b>Solution C : SIPfoundry</b></summary>

> Since 2004, SIPfoundry has been one of the main competitors to the Asterisk open source PBX platform. In terms of features, it offers much of the same functionality that the Asterisk engine can deliver. You can customize SIPfoundry to create a communications system that is fully tailored to the needs of your business.

Il s'agit d'une organisation à but non lucratif qui développe des services téléphoniques open source basés sur la technologie SIP.

Avec SIPfoundry, il est possible de mettre en place un système basique d'appel, ou bien d'implémenter un système plus complexe. SIPfoundry supporte les communications par la voix ou la vidéo, la messagerie et possède un client mobile.

SIPfoundry est un PBX open-source a priori gratuit, mais l'équipe de développement propose aussi un support professionnel abordable pour des entreprises.

</details>

## Comparatif

| PBX | Asterisk | Elastix/3CX | SIPfoundry |
| --- | --- | --- | --- |
| OS | GNU/Linux | Linux | linux |
| Support | Documentation complète | Limitée | Limitée |
| Liscence | GPLv2 | Propriétaire | Propriétaire |
| Messagerie vocale | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Messagerie instantanée | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Visio-conférence | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Utilisation sur smartphone | oui | oui | oui |
| GUI | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| SIP | oui | oui | oui |
| Pros | Gratuit, très bonne réputation (leader du marché), beaucoup de fonctionalités | Gratuit la première année (ensuite ça reste pas très cher: autour d'1€ par mois et par utilisateur), bonne documentation et très grosse communauté | Les mêmes fonctionalités qu'Asterisk |
| Cons | Assez ancien, faible évolutivité, difficile à maintenir sur une entreprise grandissante | Aide limitée | Les paquets de support professionnel sont payants |

# Choix, descriptif précis et justification de la solution

Nous avons décidé de choisir Asterisk pour implémenter le service VoIP de WoodToys. En effet, il s'agit là du leader sur le marché des PBX. De surcroit, cette solution est gratuite, ce qui représente un avantage non négligeable pour l'entreprise WoodToys.

Asterisk permet le transfert des appels, donne accès à une messagerie vocale, autorise la visio-conférence, possède une application mobile pour les commerciaux (Asterisk Mobile) et est compatible avec SIP. Autant de qualités nécessaires pour répondre aux besoins fonctionnels de WoodyToys.

Enfin, l'argument le plus convaincant pour nous en tant qu'étudiants en cours de projet, c'est la documentation. Il est important que nous puissions trouver facilement les informations que nous avons besoin afin de mener le prototype à bien.

Asterisk est fiable, performant et reconnu. Nous sommes convaincus de l'intérêt qu'il peut apporter à une PME telle que WoodyToys.

Le seul bémol que nous opposerons à Asterisk est sa portabilité. En effet, WoodyToys est en pleine expansion et il nous faudra faire attention à laisser la place à cette expansion au sein du service VoIP.

# Plan d'adressage

| Poste | Numéro SIP | Contraintes |
| --- | --- | --- |
| Direction | 1000 | Peut joindre n'importe qui, mais injoignable directement (transit par le secrétariat) |
| Secrétariat | 1001 | Peut joindre n'importe qui et, joignable de l'extérieur |
| Comptabilité (numéro unique) | 2000 | Peut joindre n'importe qui (sauf la direction), permet de joindre le premier comptable disponibles (2001 ou 2002), joignable de l'extérieur |
| Comptabilité (bureau 1) | 2002 | Peut joindre n'importe qui (sauf la direction), joignable de l'extérieur |
| Comptabilité (bureau 1) | 2003 | Peut joindre n'importe qui (sauf la direction), joignable de l'extérieur |
| Commerciaux | 30XX | Peut joindre n'importe qui (sauf la direction), chaque commercial possède son propre numéro, joignable de l'extérieur |
| Ouvriers (atelier) | 4000 | Ne peut joindre que des numéros internes, joignable uniquement en interne |
| Ouvriers (hangar) | 4001 | Ne peut joindre que des numéros internes, joignable uniquement en interne |
| Boîte vocale | 5000 | Joignable uniquement en interne |

La boîte vocale enregistre les messages vocaux destinés à un numéro SIP spécifique. Ce numéro peut alors les consulter en appelant le numéro SIP de la boîte vocale (5000)

# Schéma du réseau

[[Schéma Réseau]]

Le serveur VoIP est située dans le réseau DMZ (172.16.20.0/24) et identifiée par l'adresse IPv4 172.16.20.5.

# Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre :

- [ ] Installer Asterisk et le configurer comme serveur PBX.
- [ ] Création et configuration des fichiers de bases : sip.conf, users.conf , extensions.conf, voicemail.conf, rtp.conf.
- [ ] Configurer le SOA externe.
- [ ] Attribution d'un identifiant SIP à chaque poste.
- [ ] Gestion des droits pour les différents postes :
    - [ ] Mise en place de la communication interne entre chaque poste (à l'exception du directeur).
    - [ ] Permettre la communication externe pour les postes qui le nécessitent.
    - [ ] Permettre de joindre l'extérieur pour les postes qui le nécessitent.
- [ ] (Optionel) Planifier la fusion avec le service téléphonique d'une autre entreprise.
- [ ] Mettre en place la viso-conférence.