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

## Descriptif des solutions possibles (SMTP)
<details>
<summary><b>Solution A : Postfix</b></summary>

> Postfix provides tons of parameters and options and features a security-oriented architecture. Although many milters (mail filters) can be used with Postfix out-of-the-box, you’ll have to learn how to tweak logic using them. 

</details>

<details>
<summary><b>Solution B : Sendmail</b></summary>

> Sendmail is not dead, but it’s dying. Since 1996, its market share dropped from 80% to 4% of all online public email servers on the Internet.

</details>

<details>
<summary><b>Solution C : Exim</b></summary>

> Exim is like a framework with its own application language to perform complex configurations. It has an advanced multi-step mail processing logic which is suitable for complex cases.

</details>

## Comparatif (SMTP)

| MTA | Postfix | Sendmail | Exim |
| --- | --- | --- | --- |
| OS | cross-platform | cross-platform | UNIX |
| Support | excellente documentation | léger et peu user-friendly | grosse communauté d'utilisateur (forums, etc.) |
| Liscence | IBM Public Liscence 1.0 | Sendmail Liscence | GNU GPL | 
| Pros | Orienté sécurité, Vitesse de mise en file d'attente élevée, facile à configurer  | Portabilité, flexibilité, facile à configurer | Evolutivité, configuration flexible et facile |
| Cons | Difficile à personaliser | difficile à personaliser, faible mécanisme de sécurité | complexe, architecture "monolithique", vitesse de fonctionnement de la file d'attente peu rapide |

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution de Postfix parce que la documentation est extensive, ce qui facillite la prise de main et le déboggage du service. De plus, il s'agit d'un MTA orienté sécurité, ce qui ne manque pas d'intérêt dans le cadre de l'entreprise WoodyToys.

L'utilisation de Postfix implique l'utilisation d'un autre serveur pour le courrier entrant : nous implémenterons Dovecot. Il s'agit d'un serveur POP/IMAP open-source pour les systèmes UNIX. Dovecot est rapide et simple à configurer, ne nécessite aucune administration particulière et possède une documentation satisfaisante. 

## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ] Installer Postfix et le configurer comme serveur SMTP.
- [ ] Installer Dovecot et le configurer comme serveur POP/IMAP.
- [ ] Définir le nom de domaine du service mail (l1-7.ephec-ti.be).
- [ ] Créer une adresse mail pour chaque employé (nom.prenom@l1-7.ephec-ti.be).
- [ ] Stocker les informations des utilisateurs dans la BDD.
- [ ] Créer l'adresse mail contact@l1-7.ephec-ti.be.
    - [ ] Rediriger les mails entrant vers le mail employé de la secrétaire.
- [ ] Créer l'adresse mail b2b@l1-7.ephec-ti.be.
    - [ ] Rediriger les mails entrant vers le mail employé du commercial
- [ ] Configurer le SOA externe.
- [ ] Configurer le serveur afin que les courriers électroniques soient consultables : 
    - [ ] Depuis le serveur (via le fichier mailbox).
    - [ ] Depuis l'entreprise (via POP/IMAP).
    - [ ] Depuis l'extérieur (via POP/IMAP).
- [ ] Configurer le serveur afin qu'il soit possible d'envoyer un mail : 
    - [ ] En interne (entre employés de l'entreprise).
    - [ ] En externe (vers d'autres adresses mails).