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


# Solutions possibles

Dans la liste des serveurs web existants on trouve plein d'offre différentes mais ceux qui reviennent souvent sont Apache, NGINX et LighthtTPD

## Comparatif

 Apache  | NGINX  | LightTPD |
| :------------: |:---------------:| :-----: |
| ✔️ Très populaire    | ✔️ Très léger | ✔️ Rapide |
| ✔️ Multiplateforme    | ✔️ Grandes performances  | ✔️ Flexible |
| ✔️ Open source | ✔️ configuration simple | ❌ Un seul fichier de configuration |
| ❌ Trop d’options de configuration (Complexe)  | ✔️ bien documenté | 
| ❌ Supporte pas la surcharge de trafic | |

# Choix et justifications de la solution choisie

Suite au comparatif, nous préconisons l'utilisation du serveur web Apache. Premièrement Apache est open source, même dans le domaine commerciale ce qui réduira le coût du développement. Ensuite il s'agit du serveur web le plus populaire, donc en plus des avantages cité ci-dessus la grande communauté du serveur web permet de ne pas avoir de difficulté pour de trouver de la documentation et de l'aide.
Et les inconvénients d'un sevrer Apache ne sont pas conséquents dans le cadre du projet, dans notre cas, le trafic ne sera pas important on aura donc pas à générer un tel problème.

## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

