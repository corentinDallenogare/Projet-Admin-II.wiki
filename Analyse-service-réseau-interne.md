# Besoins techniques

Le client a besoin que ses postes de travail aient un acces aux services interne et externe tel que la résolution DNS ainsi que le service web. Il a également besoin d'un plan d'adressage des IP et souhaite potentiellement obtenir un contrôle du trafic web ainsi que la gestion des identités des employés pour les services internes. 



## Descriptif des solutions possibles

[Voir service DNS](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-service-DNS#descriptif-des-solutions-possibles)

[Source](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software)


# Choix, description justification de la solution

Les besoin du service interne sont différents mais le choix reste applicable car BIND propose diverses fonctionnalitées. En effet, suite à l'analyse des différentes possibilitées nous avons décidé d'utiliser Bind9. Le choix de cette solution c'est fait via différents critères. Tout d'abord, Bind9 est le serveur DNS le plus utilisé sur internet. Ensuite il s'agit d'un logiciel libre, ce qui nous permet de réduire les couts lié au développement du réseau. De plus, il est disponible sur la plupart des plates-formes Unix et Linux, ce qui permet un large choix de la platforme a utiliser. Depuis BIND 9, la sécuritée a été revue, ce qui est un point positif dans une entreprise. Enfin, la liste des fonctionnalitées de BIND est très complète, cela permet d'avoir un seul système pour les différentes fonctionnalitées a implimenter, tel que le SOA et le résolveur. Bind fournit egalement différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.

# Eléments de configuration
Pour installer et configurer Bind9 , voici les étapes qu'il faudra suivre :

 1. Installer Bind 9
 2. Configurer BIND en tant que resolver: 
* Configurer named.conf, qui contient les options générales du serveurs 
*créer le fichier de zone ainsi que sa zone reverse

 3. Configurer BIND en tant que SOA interne : 
* Configurer named.conf.options, qui contient les options générales du serveurs 
* Ajouter notre zone dns dans le répertoir master
* Ajouter notre zone reverse dns dans le répertoir master
* Indiquer les deux fichiers de zones dans le fichier de configuration


