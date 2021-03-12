# Besoins techniques

Le client a besoin que ses postes de travail aient un acces à l'extérieur du réseau. Le client dispose de deux sites web différents. Un pour les revendeurs de produits de l'entreprise, et un pour les client de l'entreprise. Le nom de domaine des deux sites est différent. Afin d'arriver à cette solutin, le client a besoin d'un serveur faisant autorité sur le domaine. 

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles

1. DNS BIG-IP  

La plateforme BIG-IP est vendue par F5 Networks. Elle offre un serveur DNS en tant que serveur faisant autorité, récursif et ajoute des mesures de sécurité supplémentaires. Le principal avantage est d'utiliser le même contrôleur de livraison d'applications pour prendre en charge le DNS et l'accélération des applications. 

2. BIND

Il est le serveur DNS le plus utilisé sur Internet. Il s'agit d'un logiciel libre et est distribué avec la plupart des plates-formes Unix et Linux. 
Différentes versions ont vu le jour. La dernière en date est BIND9

3. Cisco Network Registrar

Il s'agit d'un service faisant autorité et récursion. Il prend en charge le transfert de zone, la notification et mise à jour dinamique, le traitement des demandes ipv6 ainsi que l'autentification TSIG.

4. CoreDNS

Il s'agit du serveur recommandé pour Kurbernetes

5. Dnsmasq 

Dnsmasq est un serveur légé permettant de fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau. Il offre un nommage des machines du réseau interne qui ne sont pas présente dans le DNS global

6. Djbdns

Djbdns est une collection d'applications DNS, qui était le deuxième logiciel libre de serveur DNS le plus utilisé en 2004. Il vise en particuliarité la sécuritée

7. Knot DNS

Il s'agit d'un logiciel libre faisant uniquement authoritée. Il prend en charge toutes les fonctionnalités clés du système de noms de domaine moderne.

8. Knot Resolver

Il s'agit d'un résolveur DNS de mise en cache. Il a été conçu pour l'évolutivité

Comparatif (non finalisé)
Solution	Prix par an	Taille	Backup	Autre
A				
B				
C				
D	

*** Export HTML ***
*******************

<table>
    <thead>
        <tr>
            <th>header 1</th>
            <th align="center">header 2</th>
            <th align="right">header 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>line 1</td>
            <td align="center">1</td>
            <td align="right">value</td>
        </tr>
        <tr>
            <td>row 2</td>
            <td align="center">2</td>
            <td align="right">value</td>
        </tr>
        <tr>
            <td>line 3</td>
            <td align="center">3</td>
            <td align="right">value</td>
        </tr>
    </tbody>
</table>			

# Choix, descriptif précis et justification de la solution
Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>. Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>. Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client. (etc.)

# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 Installer les disques durs dans les slots prévus.
 Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
 Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
 ...
 ...


