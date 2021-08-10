# Cahier des charges

L’entreprise fournit une adresse mail à chacun de ses employés, au format nom.prenom@woodytoys.be. 

Elle dispose également d’adresse mail génériques, dont actuellement :
* contact@woodytoys.be, redirigée chez la secrétaire.
* b2b@woodytoys.be, redirigée sur les commerciaux.

Les employés doivent pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (i.e. pas webmail en interne)
depuis l’entreprise. Ils doivent également être en mesure d’utiliser leur mail en déplacement ou à domicile.

# Besoins techniques

* Implémenter un serveur POP et IMAP (courrier entrant).
* Implémenter un serveur SMTP (courrier sortant).
* Configurer le SOA externe pour l'envoi/réception de mails.
* Attribuer une adresse mail à chaque employé (nom.prenom@woodtoys.be).
* Configurer les adresses mail génériques (contact@woodtoys.be & b2b@woodtoys.be).

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- A. Solution Google Cloud : 2To pour 100 euros / an
- B. Solution Cloud X : x To pour xx euros/an
- C. Disque dur 1To + système backup : x euros
- D. NAS de 1To : x euros 


## Comparatif (non finalisé)

| Solution |Prix par an  	|Taille	|  Backup 	|   Autre	|
|---   |---	|---	|---	|---	|
| A     |   	|   	|   	|   	|
| B  	|   	|   	|   	|   	|
| C  	|   	|   	|   	|   	|
| D  	|   	|   	|   	|   	|


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

