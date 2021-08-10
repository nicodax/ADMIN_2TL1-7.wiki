# Besoins techniques

L'entreprise WoodyToys souhaite 3 sites web différents.

- Un site présentant les produits de l'entreprise : www.woodytoys.be
- Un site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be
- Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production

Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS
pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne.”

## Tâches Techniques

- Mettre en place une base de données MySQL
- Mettre en place un serveur web
- Mettre en place un outil générant les pages web PHP sur le serveur
- Mettre en place le site www.woodytoys.be
- Mettre en place le site b2b.woodytoys.be


# Identification et comparaison des solutions possibles

Par ex : 

## Descriptif des solutions possibles
- A. Solution Google Cloud : 2To pour 100 euros / an
- B. Solution Cloud X : x To pour xx euros/an
- C. Disque dur 1To + système backup : x euros
- D. NAS de 1To : x euros 


## Comparatif (non finalisé)

 Apache  | NGINX  | LightTPD |
| :------------: |:---------------:| :-----: |
| ✔️ Très populaire    | ✔️ Très léger | ✔️ Rapide |
| ✔️ Multiplateforme    | ✔️ Grandes performances  | ✔️ Flexible |
| ✔️ Open source | ✔️ configuration simple | ❌ Un seul fichier de configuration |
| ❌ Trop d’options de configuration (Complexe)  | ✔️ bien documenté | 
| ❌ Supporte pas la surcharge de trafic | |

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

