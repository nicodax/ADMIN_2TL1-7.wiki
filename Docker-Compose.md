Afin d'automatiser la construction des images du prototype, l'exécution des services (conteneurisés) et l'assignation desdits services au sous-réseaux adéquats, nous utilisons l'outil Docker Compose.

Docker Compose requiert un [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml).

Pour s'exécuter, il suffit, dans la racine du projet, d'exécuter la commande suivante : 

```bash
docker-compose up -d --build
```
> -d permet d'exécuter la commande en mode détaché (background)
> --build permet de reconstruire les images qui ont été modifiées depuis la dernière construction