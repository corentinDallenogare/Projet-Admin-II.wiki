# Besoins techniques

Le client a besoin que ses postes de travail aient un acces aux services interne et externe tel que la résolution DNS ainsi que le service web interne. Le web intenre doit être accessible uniquement de l'entreprise. Il doit être relié a une base de donnée et être dynamique. Le client a également besoin d'un plan d'adressage des IP et souhaite potentiellement obtenir un contrôle du trafic web ainsi que la gestion des identités des employés pour les services internes. 

## technologie à mettre en place 
* Serveur SOA
* Résolveur DNS
* Une base de donnée
* Serveur web
* Des postes utilisateurs


# Descriptif des solutions possibles

## Service DNS interne
Notre outil reste le même que pour le service DNS externe. Vous pouvez retrouver les information [à l'adresse suivante](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-service-DNS#descriptif-des-solutions-possibles)


Nous avons tout de même besoin de modifier la configuration. En effet, nous allons utiliser un SOA avec un résolveur DNS. 
* Résolveur DNS 
      Il s'occupe d'effectuer les requètes au serveur faisant authorité sur le domaine. Il ne connait pas le contenu de notre zone
* SOA
      Il connait le contenu de notre zone. Il va répondre aux requètes du résolveur

Nous allons donc mettre en place deux serveurs différents. Un pour le résolveur DNS et un pour notre SOA, serveur faisant authorité sur le domaine.

[Source](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software)

## Service Web interne
### Serveur web
Nous avons décider d'utiliser un serveur Apache2 avec php et mySql. Il s'agit de la même solution que pour notre service web externe. Vous pouvez retrouver les détails [ici](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-service-WEB#identification-et-comparaison-des-solutions-possibles)
### Base de donnée
**My SQL**

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Base de donnée relationelle | Prévu pour fonctionner parfaitement avec PHP  |
| Open source, gratuit  | Ne gère pas les requètes impriquées |
| Performances excellantes  |   |
| Multi utilisateurs |  |
| Sécurité de l'accès à la base de donnée  | |
| Multi plateformes | |
| Il utilise le language standard SQL | |
| Beaucoup de documentation + grande commmunautée ||

**PostgreSQL**

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Documentation complète | Moins utilisé que My SQL |
| Open source | Personne de notre groupe est familier avec ce service |
| Utilise le language SQL | Plus lent que MY SQL |
| Compatibilité avec plusieurs langages| |

**MongoDb**

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| Orienté document | Ne fonctionne pas avec un sytème de table |
| Excellente performances | Nouveau language a apprendre |
| Système totalement dynamique |  |
| Jystème de gestion en JSON|


# Choix, description justification de la solution

## DNS interne
Les besoin du service interne sont différents mais le choix reste applicable car BIND propose diverses fonctionnalitées. En effet, suite à l'analyse des différentes possibilitées nous avons décidé d'utiliser Bind9. Le choix de cette solution c'est fait via différents critères. Tout d'abord, Bind9 est le serveur DNS le plus utilisé sur internet. Ensuite il s'agit d'un logiciel libre, ce qui nous permet de réduire les couts lié au développement du réseau. De plus, il est disponible sur la plupart des plates-formes Unix et Linux, ce qui permet un large choix de la platforme à utiliser. Depuis BIND 9, la sécuritée a été revue, ce qui est un point positif dans une entreprise. Enfin, la liste des fonctionnalitées de BIND est très complète, cela permet d'avoir un seul système pour les différentes fonctionnalitées a implimenter, tel que le SOA et le résolveur DNS. Bind fournit egalement différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.

## Web interne 
### Serveur web
Notre choix s'est tourné vers Apache2. En effet, Apache2 est le leader de ce domaine. Il permet donc une très grande adaptabilité, est open-source et possède une documentation très complète. De plus il permet d'utiliser des module pour l'interpréteur PHP.

### Base de donnée 
Pour la base de donnée, nous avons décider d'utiliser MySQL. En effet, cette base de donnée est open source et gratuite. De plus ses performances sont excellantes et elle permet une utilisation multi-utilisateurs. Le fait qu'elle soit prévue pour fonctionner parfaitement avec PHP n'est pas un inconvénient pour nous car nous avons décidé d'utiliser PHP.

### Lien entre la base de donnée et le serveur web
Nous avons décidé d'utiliser PHP pour plusieurs raisons. Tout d'abord, il s'agit d'un langage que l'on peut directement utiliser avec du html. Cela nous permet d'avoir des fichiers regroupant différentes synthaxes. Ensuite, MySQL a été conçu pour fonctionner parfaitement avec PHP, ce qui nous assure une parfaite harmonie entre les deux systèmes. Enfin, Apache2 permet d'inclure des modules afin d'intégrer facilement php.

# Eléments de configuration

## DNS interne
Pour installer et configurer Bind9 , voici les étapes qu'il faudra suivre :

 1. Installer Bind 9
 2. Configurer BIND en tant que resolver: 
    * Configurer named.conf, qui contient les options générales du serveurs 
    * Créer le fichier de zone ainsi que sa zone reverse

 3. Configurer BIND en tant que SOA interne : 
    * Configurer named.conf.options, qui contient les options générales du serveurs 
    * Ajouter notre zone dns dans le répertoir master
    * Ajouter notre zone reverse dns dans le répertoir master
    * Indiquer les deux fichiers de zones dans le fichier de configuration

## Web Interne
Afin de configurer notre web interne il faut faire différentes configurations : 

 1. Installer une image contenant Apache et PHP
 2. Installer MySQL sur cette image
 3. Configurer correctement Apache : 
     * Configurer correctement le fichier 'Apache2.conf' présent dans le dossier '/etc/apache2/'
 4. Créer notre fichier script pour notre base de donnée et y indiquer différentes directives : 
     * Créer la base de donnée
     * Créer un utilisateur
     * Créer une table dans la base de donnée
 5. Créer le fichier HTML/PHP qui sera notre site interne
 6. Créer les différents postes utilisateurs et leurs donner l'accès à la zone interne. 
     * Vous pouvez retrouver le plan d'adressage [à l'adresse suivante](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-et-sch%C3%A9ma/_edit#sch%C3%A9ma-du-prototype)