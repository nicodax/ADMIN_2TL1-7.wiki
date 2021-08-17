Le déploiement sur le VPS est automatisé à l'aide de [CircleCI](https://app.circleci.com/pipelines/github/nicodax/ADMIN_2TL1-7?invite=true).

# Configuration au niveau de CircleCI

CircleCI requièrt un fichier de configuration :

```yml
version: 2 # CircleCI version
jobs:
    build:
        machine: true # Use a Linux VM instead of docker environment
        working_directory: ~/repo # Default working directory, where your project will be cloned
        steps:
            - checkout
            - run: docker-compose up -d
            - run: docker-compose down
    deploy:
        steps:
            - run: ssh $USER@$IP -p 55555 "/bin/bash ~/circleci/deploy_app.sh"
```

Celui de notre projet est relativement simple :
* Il commence par construire une machine virtuelle Linux. Ceci permettra d'exécuter docker-compose avant de déployer sur le VPS.
* Ensuite il clone le repository GitHub et lance docker-compose. Nous n'avons pas réellement écrit de tests pour le projet. Toutefois, exécuter docker-compose permet de détecter les grosses erreurs de configuration. Toute erreur au long de l'exécution des "jobs" provoque l'arrêt immédiat de l'exécution de circle-ci. Ainsi une erreur de construction lors de l'exécution de docker-compose permet d'empêcher le déploiement de services non-opérationnels sur le VPS.
* Pour finir le premier job, la machine virtuelle arrête l'exécution des services en coupant leur containers.
* Enfin, CircleCI se connecte en SSH au VPS afi de déployer nos services sur celui-ci. Le déployement, au niveau du VPS, se fait par l'exécution d'un script bash nommé deploy_app.sh. Les variables $USER et $IP sont définies dans les variables d'environnement du projet, sur le site de CircleCI.

Pour permettre la connexion SSH au VPS, une clé SSH a été générée. La clé publique est renseignée, sur le VPS, avec les autres clés autorisée (~/.ssh/authorized_keys) et la clé privée est définie dans les clés SSH du projet, sur le site de CircleCI.

# Configuration au niveau du VPS

Sur le VPS se trouve un script bash. Celui-ci est appellé par CircleCI pour démarrer le déployement :

```bash
#!/bin/bash
########################################
#
# CircleCi CI/CD script
#
# Put this on a Server
# run chmod +x deploy_app.sh to make the script executable
#
########################################

# Set Present Working Directory
cd /home/ubuntu/ADMIN_2TL1-7/

# Stop docker-compose execution
docker-compose down

# Clean docker data
docker system prune -a --volumes -f

# Update GitHub Repository
git pull

# Restart docker-compose execution
docker-compose up -d
```

1. Changement du PWD vers le root de le clone du repository GitHub située sur le VPS.
2. Arrêt de tous les services en cours d'exécution.
3. Suppression de toutes les données associées à docker sur le VPS.
4. Mise à jour du clone du repository GitHub sur le VPS afin d'être au même niveau que le HEAD.
5. Reconstruction de toutes les images docker et exécution de celles-ci.

# Notes

Je ne suis pas sur qu'il était nécessaire d'exécuter la commande ```docker system prune -a --volumes -f``` à chaque fois qu'un commit était publié sur le repository GitHub.

En effet, cela allonge considérablement le processus de déployement.

Chaque commit induit une première construction au sein de la machine virtuelle, et puis une deuxième au sein du VPS, ce qui prend environ 6 minutes à finir de bout en bout.

Si la commande de prunage n'était pas présente, reconstruire les images modifiées uniquement avec la commande ```docker-compose up -d --build``` permettrait de diminuer le temps nécessaire au déployement.

Toutefois, pour des raisons que je n'ai pas tout à fait comprise (et que je n'ai pas pris le temps d'explorer), la ```commande docker-compose up -d --build``` ne prend pas en compte tous les types de modification.

Par exemple, j'ai remarqué que des modifications du fichier [docker-compose.yml](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml) n'étaient pas prises en compte dans ce cas de figure.

Aussi, par simplicité (et certainement manque de volonté de rechercher une meilleur solution), j'ai décidé de jouer la carte "safe" et de repartir d'une mémoire docker vierge à chaque fois.

Cette opération est chronophage mais a l'avantage de me donner la certitude que toutes les modifications seront prises en compte.
