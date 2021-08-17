Responsable : [Nicolas Daxhelet](https://github.com/nicodax)
# Identification des risques

1. DoS et DDoS : se référer à la [[Sécurisation du service web]] pour la description de ces attaques.

2. Attaques "brute force" : il s'agit d'attaques automatisées lancées par un pirate pour obtenir les identifiants d'un utilisateur par "force brute" (tentatives de connexions en chaîne à l'aide de longues listes de mots de passes connus/souvent utilisés).

3. Accès shell distant par un pirate sur l'utilisateur root du VPS : l'utilisateur root est créé par défaut sur les systèmes UNIX. Il possède l'ensemble des droits pour réaliser n'importe quoi sur le système. Un accès non autorisé au root a potentiellement des conséquences dramatiques dans les mains d'un utilisateur malveillant. Il est d'ailleurs déconseillé d'utiliser soi même l'utilisateur root lorsque ce n'est pas nécessaire. En effet, une mauvaise manipulation peut avoir de lourdes conséquences.

4. Ouverture des ports de services internes : lorsque ce n'est pas nécessaire pour le fonctionnement d'un service, l'ouverture de ses ports sur le réseau publique est à éviter. En effet, toute ouverture du réseau interne sur le réseau publique est une faille de sécurité potentielle en plus (un point d'accès supplémentaire). Une bonne pratique est donc de n'ouvrir que les ports de services qui le nécessitent pour leur fonctionnement.

5. Mises à jour système trop peu fréquentes : les mises à jour système permettent de régler et réparer les potentielles failles de sécurité des logiciels utilisés dans nos services. Il est donc irresponsable de ne pas tirer parti de ces mises à jour pour protéger ses biens.

5. Logiciels malveillants (malware) : logiciel indésirable installé sur un système sans le consentement de l'administrateur/du propriétaire. Il existe toute sorte de malwares différents, exploitant toute sorte de failles différentes. Liste non-exhaustive :
    * Virus (se réplique automatiquement et incontrôlablement dans le système hôte).
    * Worms (se trouve caché au sein d'un autre logiciel et est activé lorsque l'utilisateur exécute le logiciel porteur).
    * Trojan Horses (malware se camouflant en un logiciel légitime).
    * Rootkits (collection de mawares dont le but est de récupérer des informations sensibles sur l'hôte).
    * Ransomwares (bloque l'accès aux données de la victime).
    * Keyloggers (malware enregistrant les inputs au clavier de la victime).
    * Grayware (terme relativement nouveau utilisé pour classifier tout type de programme allourdissant/ralentissant la machine de la victime).

6. Man in the middle : attaque au cours de laquelle le pirate s'insère dans une communication entre client et serveur.

# Contre-mesures contrant les risques identifiés

1. Contrer les attaques "brute force" :

Il existe différentes façons de s'en protéger :

* Changer le port par défaut utilisé pour la connexion SSH (le port 22) en un autre port. Attention le nouveau port doit être un port inutilisé (au risque de causer des soucis de fonctionnement) ! La documentation d'OVH conseille d'utiliser un numéro de port compris entre 49152 et 65535.
* Configurer le framework Fail2Ban. Ce dernier permet de ralentir les requêtes de connexion en plaçant les adresses IP sources d'échec de tentative de connexion répétée dans les règles de blocage du pare-feu du système.
* Configuration du parefeu UFW. Celui-ci est installé par défaut sur toutes les distributions UNIX, mais nécessite une configuration pour être activé.
* Définir un mote de passe difficile à trouver (utilisation d'un mélange de lettres majuscules et minuscule, de chifres et de caractères spéciaux par exemple).

2. Empecher les connexions non-désirées sur le VPS :

Il existe différentes façons d'augmenter la sécurité de l'accès au VPS :

* Changer le mot de passe du compte privélégié ubuntu (créé par défaut pour les VPS OVH sous systèmes Ubuntu). Le mot de passe par défaut est envoyé par mail lors de l'installation du VPS.
* Désactiver la connexion au compte root.
* Désactiver la connexion par mot de passe et forcer la connexion à l'aide de clés SSH.
* Se conecter au VPS par le biai d'un utilisateur non privilégié.
* Changer les permissions sur les fichiers source des containers docker (et donc les fichiers de configuration des services).

3. Fermer les ports des services qui ne nécessitent pas un accès publique.

4. Régulièrement mettre à jour les services en exécution.

5. Consulter les logs des services en exécution. Toute tentative d'intrusion (avec succès ou non) y sera documentée.

# Contre-mesures mises en place

1. Changer le mot de passe par défaut du compte par défaut du VPS :
```bash
passwd
```

2. Configurer un mot de passe pour le compte root du VPS :
```bash
sudo su -
passwd
```

3. Créer un utilisateur non privilégié pour l'utilisation courante du VPS :
```bash
sudo adduser daxxramass
```

Après avoir installé [docker](https://docs.docker.com/engine/install/ubuntu/) et [docker-compose](https://docs.docker.com/compose/install/), il est nécessaire d'ajouter le compte non privélégié au groupe docker :
```bash
sudo usermod -aG docker daxxramass
sudo reboot
```

Cette opération donne, en quelques sorte, des privilèges identiques à ceux des sudoers, mais uniquement en ce qui concerne l'utilisation de docker. Il n'est désormais plus nécessaire de préfixer ses commandes docker par sudo (ce qui est de toute façon impossible étant donné que l'utilisateur ne fais pas partie des sudoers).

5. Désactiver la connexion SSH par mot de passe, configurer les clés publiques autorisées et changer le port associé à SSH :

En premier lieu, il est nécessaire de copier les clés publiques dans le répertoire ~/.ssh/ des utilisateurs sur lesquels on souhaite se connecter à l'aide de SSH :

```bash
scp ./VPS/daxxramass/authorized_keys daxxramass@37.187.225.10:./.ssh
scp ./VPS/ubuntu/authorized_keys ubuntu@37.187.225.10:./.ssh
scp ./VPS/vvandens/authorized_keys vvandens@37.187.225.10:./.ssh
```

Ensuite, il est nécessaire de modifier la configuration SSH pour ne pas autoriser la connexion à l'utilisateur root et désactiver la connexion par mot de passe (en clair et donc non sécurisée). Il est également conseillé de changer le port SSH :
```bash
sudo nano /etc/ssh/sshd_config
```

Dans le fichier de configuration, mettre à jour les lignes suivantes :
```

...

# What ports, IPs and protocols we listen for
Port 55555

...

# Authentication:
LoginGraceTime 120
PermitRootLogin no
StrictModes yes

...

# Change to no to disable tunnelled clear text passwords
PasswordAuthentication no
```

Enfin, il est nécessaire de redémarer le service sshd pour appliquer les modifications :
```bash
systemctl restart sshd
```

6. Installer et configurer Fail2Ban :

En premier lieu, il est nécessaire d'installer Fail2Ban :
```bash
sudo apt-get install -y fail2ban
```
Il est ensuite temps de configurer F2B :
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup
sudo nano /etc/fail2ban/jail.conf
```

Modifier la configuration afin de renseigner l'adresse email de contact et, dans le cas de notre projet, les options de "jail" pour SSH :
```conf

...

# Sender email address used solely for some actions
sender = he201753@students.ephec.be

...

#
# JAILS
#

#
# SSH servers
#

[sshd]

port = ssh
logpath = /var/log/auth.log
filter = sshd
maxretry = 3
```

Enfin, il est nécessaire de redémarer le service F2B pour appliquer les changements :
```bash
sudo systemctl restart fail2ban.service
```

> Commandes utiles :
> * ```sudo fail2ban-client status``` permet d'inspecter le statut de F2B.
> * ```sudo fail2ban-client status ssh``` permet d'inspecter le statut de F2B concernant le service ssh.
> * ```tail -f /var/log/fail2ban.log``` permet d'inspecter les logs du service F2B.

7. Mettre en place UFW :

UFW est installé par défaut sur les systèmes UNIX, il n'est donc pas nécessaire de l'installer. Toutefois, il est désactivé par défaut.

Une configuration basique s'effectue en trois temps :

* Bloquer tout traffic entrant :
```bash
sudo ufw default deny incoming
```
* Autoriser tout traffic sortant :
```bash
sudo ufw default allow outgoing
```
* Autoriser le trafic entrant sur les ports nécessaires (dans notre cas SSH, HTTP et HTTPS) :
```bash
sudo ufw allow 55555
sudo ufw allow 80
sudo ufw allow 443
```

Enfin, il est nécessaire d'activer UFW :
```bash
sudo ufw enable
```

Pour vérifier l'état de UFW :
```bash
> sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
55555                      ALLOW IN    Anywhere
80                         ALLOW IN    Anywhere
443                        ALLOW IN    Anywhere
55555 (v6)                 ALLOW IN    Anywhere (v6)
80 (v6)                    ALLOW IN    Anywhere (v6)
443 (v6)                   ALLOW IN    Anywhere (v6)
```

8. Changer les permissions sur les fichiers source des containers docker (et donc les fichiers de configuration des services) :

Nous clonons directement le repository GitHub sur le VPS :
```bash
git clone https://github.com/nicodax/ADMIN_2TL1-7.git
```

Il suffit ensuite de changer les permissions pour n'accorder que le droit de lecture aux utilisateurs autres que le propriétaire (utilisateur non privilégié) :
```bash
chmod -R 755 ADMIN_2TL1-7/
```
