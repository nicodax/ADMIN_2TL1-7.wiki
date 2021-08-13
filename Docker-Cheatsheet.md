# DOCKER CHEATSHEET

Nettoyer docker :
```bash
docker system prune -a --volumes -f
```

## Docker Images

Construire une image à partir d'un Dockerfile
```bash
docker build [-t IMAGE_NAME[:TAG_NAME]] PATH
```

Lister les images
```bash
docker images
```

Exécuter une image : 
```bash
docker run [-d] [-p CONTAINER_PORT:HOST_PORT] [--name CONTAINER_NAME] IMAGE_NAME
```

> -d permet d'exécuter la commande en mode détaché (background)
>
> -p permet de spécifier quel port de la machine client doit être
> mappé au port que l'application écoute.
>
> --name permet d'assigner un nom au container.

## DockerHub

Connection à DockerHub :
```bash
docker login
```

Tagger une image :
```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

Push une image sur DockerHub :
```bash
docker push IMAGE_NAME[:TAG]
```

Pull une image sur DockerHub :
```bash
docker pull IMAGE_NAME[:TAG]
```

## Docker containers

Lister les containers :
```bash
docker ps [-a]
```

> -a permet d'afficher l'entièreté des containers (par défaut, affiche uniquement ceux en cours d'exécution)

Inspecter les logs d'un container :
```bash
docker logs CONTAINER_NAME
```

Supprimer un container :
```bash
docker container rm CONTAINER_NAME
```

Interrompre l'exécution d'un container :
```bash
docker stop CONTAINER_NAME
```

Démarrer l'exécution d'un container :
```bash
docker start CONTAINER_NAME
```

## Docker Compose

Construit, (re)crée, démarre et attache les containers à un service :
```bash
docker-compose up [-d]
```

> -d permet d'exécuter la commande en mode détaché (background)

Stopper l'exécution des containers : 
```bash
docker-compose down
```