Responsable : [Nicolas Daxhelet](https://github.com/nicodax)

# Identification des risques

1. DOS Attack (Denial of Service) : il existe plusieurs sortes d'attaques DOS connues. Par exemple, la surcharge de la structure des documents (création d'une arborescence infinie ou des valeurs incorrectes), la surcharge de la taille d'un document (consommation de mémoire élevée) et la replay attack (envoi de requêtes à répétition en de petits intervalles de temps, ce qui mène à une surcharge du service).

2. DDoS Attack (Distributed Denial of Service) : similaire à l'attaque DoS mais à plus grande échelle. Un grand nombre d'adresses IP différentes attaquent un serveur et provoquent sa surcharge (inutilisable).

3. SQL Injections : le but de cette attaque est d'injecter le code SQL de la victime dans son propre flux de données, et de modifier les requêtes SQL pour obtenir des informations. Ceci ne donne pas d'accès direct à la BDD mais permet au pirate de donner de mauvaises information au serveur web qui, à son tour, transmet de mauvaises informations au serveur SQL. Exemple courant: un formulaire accessible sur le site internet est directement utilisé pour effectuer des requêtes à la BDD, le pirate insère dans le formulaire des caractères réservés du language SQL et modifie la requête pour obtenir l'accès à des données "protégées", par exemple.

4. Transfert de données non sécurisé : le danger principal repose sur le fait que l'échange entre client et fournisseur n'est pas crypté. Cela permet aux pirates d'écouter et intercepter des données sensibles, et éventuellement de se faire passer pour le client. Le protocole HTTP envoie les données en clair sur le réseau et un pirate à l'écoute peut intercepter l'échange d'informations.

5. Mauvaises configurations de sécurité : c'est le problème de sécurité le plus fréquement rencontré. Il résulte généralement de configurations par défaut non sécurisées, incomplètes, d'en-têtes HTTP mal configurés, de messages d'erreurs contenant des informations sensibles, etc.

6. Problèmes hardwares : le risque 0 n'éxiste pas et aucun composant harware n'est à l'abri d'un crash intempestif. le routeur d'accès au LAN d'une entreprise peut soudainement tomber et isoler complètement le réseau, le serveur abritant la base de donnée de l'entreprise peut crasher et provoquer la perte de données importantes, le serveur abritant le site internet permettant de commander des produits à l'entreprise peut tomber et voir les clients potentiels dans l'incapacité de se fournir chez l'entreprise et donc d'aller voir ailleurs, etc.

7. BDD mal protégée : si un pirate parvient à obtenir les codes d'accès à la BDD (injections ou faille de sécurité par exemple), il pourra récupérer/modifier/supprimmer des données "protégées".

8. Broken Authentication : les fonctions d'application liées à l'authentication et à la gestion de sessions sont souvent mises en oeuvre de manière incorrecte. Cela permet aux pirates de compromettre les mots de passe/clés/jetons d'identification afin de prendre l'identité d'autres utilisateurs de manière temporaire ou permanente.

9. BDD exposée : si la BDD est directement disponible dans le réseau externe et que le serveur web interagit avec elle par le biais d'un utilisateur privilégié, les conséquences d'une fuite des identificateurs serait catastrophique.

# Contre-mesures contrant les risques identifiés

1. Mettre en place un échange crypté entre client et fournisseur à l'aide d'HTTPS.
2. Désactiver l'affichage de la version du serveur Apache : ce n'est jamais une bonne idée de rendre publique la version du software que l'on utilise. Ca ne rend pas le serveur plus sécurisé mais ça permet de ne pas faciliter la tâches aux pirates.
3. Configuration de la BDD : le site dynamique ne devrait pas avoir accès à la BDD par le biais d'un utilisateur privilégié et la BDD ne devrait pas se trouver dans le réseau publique.
4. Désactiver HTTP TRACE sur le serveur web : HTTP TRACE est une méthode utilisée pour le debogage qui renvoie les inputs à l'utilisateur. Inutile de préciser que le renvoi d'un mot de passe est une mauvaise idée.
5. Se tenir régulièrement au courant des nouvelles technologies de protection et mettre à jour les services régulièrement.
6. Mise en place de services mirroirs capables de prendre le relai en cas d'attaque DoS ou de défaillance hardware.
7. Mise en place de redondances dans les connectiques physiques telles que les routeurs.
8. Mise en place de fail2ban et d'UFW (se référer à la section [[Sécurisation]] du prototype).
9. Validation des inputs utilisateur sur les formulaires connectés à la BDD.
10. Sécuriser les dossiers contenant les configurations et les sites webs : cela permet de protéger les données contre les utilisateurs non autorisés.
11. Pour contrer les attaques DoS, il est conseillé de limiter le nombre de connexions simultanées (maxClients) et le nombre de connexions persistantes (MaxKeepAliveRequests)

# Choix des contre-mesures et justification

1. Mise en place de HTTPS

Le HTTPS est un protocole ayant pour but d'empêcher l'interception de communications entre client et serveur.

Par défaut, HTTPS n'est pas configuré. Deux étapes sont nécessaires pour le mettre en application :
* Générer (renouveler) un certificat valide.
* Configurer le serveur pour prendre en charge HTTPS.

Nous avons changé notre serveur web PHP Apache pour y parvenir. En effet, pour des raisons mal comprises, je ne parvenais pas à faire valider mon nom de domaine manuellement. Aussi j'ai opté pour la solution proposée [ici](https://github.com/enonic-cloud/docker-apache2-letsencrypt).

> **Apache2 with Let's Encrypt**
>
> This is a apache2 docker image with letsencrypt implemented. Before starting the apache2 daemon, this image will check if certificates for the hostname domain exist. If certificates exists, it will do a certbot renew command to check if the certificates needs a renewal and renew it if needed.
>
> In the case that certifacates do not exist, it will create it for the domains in the environment variable LETS_ENCRYPT_DOMAINS with the email in the LETS_ENCRYPT_EMAIL variable as the Let's Encrypt registration and recovery contact. The environment variable LETS_ENCRYPT_DOMAINS can be a comma separated list of domains that should be in the certificate.

Se référer à l' [[Etat des configurations du service web]] pour plus d'informations sur la configuration du serveur web PHP Apache. (l'ancienne configuration n'y est plus expliquée. Toutefois les fichiers résident toujours dans le répertoire ./WEB de notre repository, avec leurs commentaires).

2. Désactiver l'affichage de la version du serveur web Apache :

Les lignes suivantes sont ajoutées au [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/config/myvhost.conf) de Apache :

```
# Disable server version display on the web page
ServerSignature Off
ServerTokens Prod
```

3. Configuration de la BDD :

Le serveur web PHP n'accède pas à la BDD par le biais de l'utilisateur root et celle-ci se trouve dans le sous-réseau intranet (elle n'est pas non plus renseignée dans le fichier de zone du DNS publique).

4. Désactiver HTTP TRACE sur le serveur web :

La ligne suivante est ajoutée au [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/config/myvhost.conf) de Apache :

```
# Deactivate HTTP TRACE
TraceEnable off
```

7. Protéger la BDD :

```bash
mysql> GRANT CREATE, SELECT, INSERT, UPDATE on * . * TO admin;
mysql> DELETE FROM mysql.user WHERE User = 'root' AND Host = '%';
mysql> FLUSH PRIVILEGES;
```

La première commande donne les doits de création, sélection, insertion et update à l'utilisateur admin (créé dans le fichier [docker-compose](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/docker-compose.yml)).

La deuxième commande retire les droits d'accès à la base de donnée de l'utilisateur root (à l'exception de l'accès en localhost).

La troisième commande permet de valider et appliquer les modifications.

Ainsi, les droits de l'utilisateur admin (utilisé par le serveur web PHP Apache) sont clairs et cadrés et l'accès à la BDD avec l'utilisateur root est interdite (sauf en accès direct depuis le serveur MySQL).

9. Validation des inputs utilisateur sur les formulaires connectés à la BDD :

Le [fichier php](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/src/b2b/index.php) effectue une validation basique des inputs accessibles par l'utilisateur :

```php
// define variables and set to empty values
$nameErr = $priceErr = $qtityErr = '';
$name = $price = $qtity = '';

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    if (empty($_POST["name"])) {
        $nameErr = "Name is required";
    } else {
        $name = strtoupper(test_input($_POST["name"]));
        // check if name only contains letters and whitespace
        if (!preg_match("/^[a-zA-Z-' ]*$/",$name)) {
            $nameErr = "Only letters and white space allowed";
        }
    }
    
    if (empty($_POST["price"])) {
        $priceErr = "Price is required";
    } else {
        $price = $_POST["price"];
    }
        
    if (empty($_POST["qtity"])) {
        $qtityErr = "Quantity is required";
    } else {
        $qtity = $_POST["qtity"];
    }
}

// Prepare input for pattern testing 
function test_input($data) {
    $data = trim($data);
    $data = stripslashes($data);
    $data = htmlspecialchars($data);
    return $data;
}
```

* Le champ "name" (le nom du produit à insérer dans la base de donnée) est vérifié afin de ne contenir que des lettres et des espaces (évite l'insersion de caractères pouvant interférer avec les requêtes SQL).
* Les champs "price" (le prix du produit) et "qtity" (la quantité en stock) sont des inputs de type number, ils ne peuvent donc contenir rien d'autre (ce qui ne peut pas interférer avec les requêtes SQL).
* Aucun champ de peut être nul, ce qui permet d'éviter les problèmes dans la BDD (ucun champ défini ne peut être nul).

Le formulaire HTML :

```html
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
    Nom : <input type="text" name="name" value="<?php echo $name;?>">
    <span class="error">* <?php echo $nameErr;?></span>

    <br><br>

    Prix : <input type="number" name="price" value="<?php echo $price;?>" min="1" max="999">
    <span class="error">* <?php echo $priceErr;?></span>

    <br><br>

    Quantité : <input type="number" name="qtity" value="<?php echo $qtity;?>" min="1" max="99">
    <span class="error">* <?php echo $qtityErr;?></span>

    <br>

    <input type="submit" name="submit" value="Submit">  
</form>
```

10. Sécuriser les dossiers contenant les configurations et les sites webs :

```bash
> docker exec -it php-apache bash
root@daxhelet:/# useradd webserver
root@daxhelet:/# chown -R webserver /etc/apache2/sites-enabled/
root@daxhelet:/# chmod -R 555 /etc/apache2/sites-enabled/
root@daxhelet:/# chown -R webserver /usr/local/apache2/htdocs/
root@daxhelet:/# chmod -R 555 /usr/local/apache2/htdocs/
```

Ces commandes sont automatisées dans le fichier [Dockerfile](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/Dockerfile).

On change le propriétaire de ces fichiers, ainsi que leurs permissions d'accès (lecture uniquement).

11. Limiter le nombre de connexions simultanées et persistantes :

Les lignes suivantes sont ajoutées au [fichier de configuration](https://github.com/nicodax/ADMIN_2TL1-7/blob/main/WEB-HTTPS/config/myvhost.conf) de Apache :

```
# MaxClients and KeepAlive
MaxClients 150
KeepAlive On
MaxKeepAliveRequests 100
KeepAliveTimeout 5
```

# Identification des risques résiduels :

6. Mise en place de services mirroirs capables de prendre le relai en cas d'attaque DoS ou de défaillance hardware :

Ce type de sécurité hardware n'a pas été mise en place. Je ne me suis pas vraiment renseigné sur le sujet et je ne saurais pas bien comment justifier mon choix de ne pas le faire, à part le manque de temps.

Toutefois, je ne pense pas que cela soit nécessaire sur un prototype tournant avec des images docker, car il est extrêmement aisé de tout couper et de tout relancer en un coup à l'aide des commandes ```docker-compose down```et ```docker-compose up -d --build```.

7. Mise en place de redondances dans les connectiques physiques telles que les routeurs.

Les connexions physiques n'ont pas été abordées au cours de la configuration du prototype. En effet il n'existe aucune connexion physique entre tous nos services étant donnés qu'ils tournent tous sur des images docker situées sur le même VPS (même adresse IP).
