# Besoins techniques

- A. Le client demande que les sites web de la société soient disponibles en ligne pour les clients et leurs partenaires.
- B. Le client demande que les employés aient accès à leurs adresse email de n'importe quel endroit.
- C. Le client demande un controle du traffic web généré par les employés.
 

# Identification et comparaison des solutions possibles

## Solutions possibles:

<details>
<summary><b>Solution A : Bind9</b></summary>
A venir...
</details>

<details>
<summary><b>Solution B : Unbound</b></summary>
A venir...
</details>

<details>
<summary><b>Solution C : PowerDNS</b></summary>
A venir...
</details>

<details>
<summary><b>Solution D : DNSmasq</b></summary>
A venir...
</details>

<details>
<summary><b>Solution E : MaraDNS</b></summary>
A venir...
</details>


## Comparatif (non finalisé)
✔️ ❌

| Bind9 | Unbound | PowerDNS| DNSmasq | MaraDNS	|
|---   |---	|---	|---	|---	|
|✔️ Documentation extensive |✔️ Très sécurisé |✔️ Très sécurisé |✔️ Open source |✔️ Open source |
|✔️ Réputés : 70% des serveurs l'utilisent|✔️ Très rapide |✔️ Facile à configurer |✔️ Facile à configurer |✔️ Facile à configurer |
|✔️ Compatible avec: Linux, NetBSD, FreeBSD, OpenBSD, macOs et Windows|✔️ Compatible avec: FreeBSD, OpenBSD, NetBSD, Linux et Windows|✔️ Bcp de backend différents |✔️ Rapide: met en cache toutes les requêtes DNS |✔️ Sécurité correctes |
|✔️ Contient toutes les fonctionnalités DNS basic |❌ Peu de documentation |✔️ Fait pour les petits réseaux |✔️ Fait pour les petits réseaux |❌ Nécéssite un redémarrage après un changement de configuration |
|❌ Nécéssite un redémarrage après un changement de configuration |   	|❌ Documentation incomplète |❌ Documentation incomplète |❌ En partie incompatible avec Windows |
|❌ Lent car lourd en code |   	|   	|   	|   	|
|❌ Compliqué à configurer |   	|   	|   	|   	|



## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

