# Besoins techniques

Le client a besoin que ses postes de travail aient un acces interne et externe. Le client dispose de deux sites web différents. Un pour les revendeurs de produits de l'entreprise, et un pour les client de l'entreprise. Le nom de domaine des deux sites est différent. Afin d'arriver à cette solution, le client a besoin d'un serveur faisant autorité sur le domaine. 

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles

1. DNS BIG-IP  

La plateforme BIG-IP est vendue par F5 Networks. Elle offre un serveur DNS en tant que serveur faisant autorité, récursif et ajoute des mesures de sécurité supplémentaires. Le principal avantage est d'utiliser le même contrôleur de livraison d'applications pour prendre en charge le DNS et l'accélération des applications. 

2. BIND

Il est le serveur DNS le plus utilisé sur Internet. Il s'agit d'un logiciel libre et est distribué avec la plupart des plates-formes Unix et Linux. 
Différentes versions ont vu le jour. La dernière en date est BIND9

3. Pdnsd

Il s'agit d'un serveur DNS proxy de mise en cache. Il permet donc de stocker les enrgeistrement DNS sur un disque physique pour une conservation à long terme.  Il a été conçu pour les connexion internet lente, peu fiable ou indisponible. 

4. PowerDNS

Il s'agit d'un programme écrit en C++ fonctionnant sous la plus part des plateformes Linux. Il propose un large choix de fonctionnalitées. 

5. Dnsmasq 

Dnsmasq est un serveur légé permettant de fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau. Il offre un nommage des machines du réseau interne qui ne sont pas présente dans le DNS global

6. Djbdns

Djbdns est une collection d'applications DNS, qui était le deuxième logiciel libre de serveur DNS le plus utilisé en 2004. Il vise en particuliarité la sécuritée

7. Knot DNS

Il s'agit d'un logiciel libre faisant uniquement authoritée. Il prend en charge toutes les fonctionnalités clés du système de noms de domaine moderne.
			

# Choix, descriptif précis et justification de la solution

Suite à l'analyse des différentes possibilitées nous avons décidé d'utiliser Bind9. Le choix de cette solution c'est fait via différents critères. Tout d'abord, Bind9 est le serveur DNS le plus utilisé sur internet. Ensuite il s'agit d'un logiciel libre, ce qui nous permet de réduire les couts lié au développement du réseau. De plus, il est disponible sur la plupart des plates-formes Unix et Linux, ce qui permet un large choix de la platforme a utiliser. Enfin, la liste des fonctionnalitées de BIND est très complète, ce qui permet une évolution facile du système. 

# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 Installer les disques durs dans les slots prévus.
 Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
 Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
 ...
 ...


