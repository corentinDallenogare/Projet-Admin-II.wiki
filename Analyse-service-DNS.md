# Besoins techniques

Le client a besoin que ses postes de travail aient un acces interne et externe.  Le client dispose de deux sites web différents. Un pour les revendeurs de produits de l'entreprise, et un pour les client de l'entreprise. Le nom de domaine des deux sites est différent. Afin d'arriver à cette solution, le client a besoin d'un serveur DNS faisant autorité sur le domaine. Le client ne souhaite pas passer par un fournisseur de service DNS. 

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles


1. BIND

Il est le serveur DNS le plus utilisé sur Internet. Il s'agit d'un logiciel libre et est distribué avec la plupart des plates-formes Unix et Linux. 
Différentes versions ont vu le jour. La dernière en date est BIND9

2. Pdnsd

Il s'agit d'un serveur DNS proxy de mise en cache. Il permet donc de stocker les enrgeistrement DNS sur un disque physique pour une conservation à long terme.  Il a été conçu pour les connexion internet lente, peu fiable ou indisponible. 

3. PowerDNS

Il s'agit d'un programme écrit en C++ fonctionnant sous la plus part des plateformes Linux. Il propose un large choix de fonctionnalitées. 

4. Dnsmasq 

Dnsmasq est un serveur légé permettant de fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau. Il offre un nommage des machines du réseau interne qui ne sont pas présente dans le DNS global

5. Djbdns

Djbdns est une collection d'applications DNS, qui était le deuxième logiciel libre de serveur DNS le plus utilisé en 2004. Il vise en particuliarité la sécuritée

6. Knot DNS

Il s'agit d'un logiciel libre faisant uniquement authoritée. Il prend en charge toutes les fonctionnalités clés du système de noms de domaine moderne.
			

<table  style="font-size: 85%; text-align: center; width: auto;">

# Comparatif

<thead><tr>
    <th style="width:20em"   >Server
    </th>
    <th   >Authoritative
    </th>
    <th   >Recursive
    </th>
    <th   >Recursion ACL
    </th>
    <th   >Secondary mode
    </th>
    <th   >Caching
    </th>
    <th   >DNSSEC
    </th>
    <th   >TSIG
    </th>
    <th   >IPv6
    </th>
    <th   >Wildcard
    </th>
    <th   >Free Software
    </th>
    <th   >Interface
    </th>
    <th   >split horizon
    </th></tr></thead>
    
<tbody>

<tr>
    <th>BIND
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes (since 9.x)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes (since 4.x)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>Web
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td></tr>
<tr>
    <th>PowerDNS
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes (since 3.0)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes (since 3.0)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>REST, Web<sup id="cite_ref-powerdns_web_24-0" class="reference">
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td></tr>
<tr>
    <th>djbdns
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial via generic records. 
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>command line and web 
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td></tr>

<tr>
    <th>pdnsd
    </th>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No 
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>command line, pdnsd-ctl program
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td></tr>



<tr>
    <th>Dnsmasq
    </th>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes (since 2.69) 
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>command line
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" >Partial
    </td></tr>

<tr>
    <th>Knot DNS
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" >No
    </td>
    <td data-sort-value="" style="background: #ececec; color: #2C2C2C; vertical-align: middle; text-align: center;" >N/A
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td  style="background: #ececec; color: #2C2C2C; vertical-align: middle; text-align: center;" >N/A
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td>
    <td>command line
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" >Yes
    </td></tr>



</tbody></table>

[Source](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software)

### Légende 
* Authoritative : serveur de noms qui donne des réponses aux questions posées sur les noms dans une zone.
* Recursive : serveur qui peut interroger de manière récursive les serveurs de noms situés plus haut dans la hiérarchie
* ACL : une liste d'autorisations associées à une ressource système
* Secondary mode : Il y a un serveur secondaire contenant une copie en lecture seule du fichier de zone, celle ci contient les enregistrements DNS.
* Caching : stockent les résultats des requêtes DNS pendant une période déterminée dans la configuration
* DNSSEC : c'est une suite de spécifications IETF permettant de sécuriser certains types d'informations fournies par le système de noms de domaine.
* TSIG : C'est un protocole de mise en réseau informatique. (a retirer)
* Ipv6 : C'est la version la plus récente du protocole Internet (IP).
* Wildcard : C'est un enregistrement dans une zone DNS qui correspond aux demandes de noms de domaine inexistants.
* Split-horizon : C'est la fonction DNS d'un serveur.  Elle fourni un mécanisme de gestion de la sécurité et de la confidentialité par séparation logique ou physique des informations DNS.


# Choix, description justification de la solution

Suite à l'analyse des différentes possibilitées nous avons décidé d'utiliser Bind9. Le choix de cette solution c'est fait via différents critères. Tout d'abord, Bind9 est le serveur DNS le plus utilisé sur internet. Ensuite il s'agit d'un logiciel libre, ce qui nous permet de réduire les couts lié au développement du réseau. De plus, il est disponible sur la plupart des plates-formes Unix et Linux, ce qui permet un large choix de la platforme a utiliser. Depuis BIND 9, la sécuritée a été revue, ce qui est un point positif dans une entreprise. 
Enfin, la liste des fonctionnalitées de BIND est très complète, cela permet d'avoir un seul système pour les différentes fonctionnalitées a implimenter, tel que le SOA et le résolveur. Bind fournit egalement différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.

# Eléments de configuration
Pour installer et configurer Bind9 , voici les étapes qu'il faudra suivre :

 1. Installer Bind 9
 2. Configurer BIND en tant que SOA interne: 
* Modifier les fichiers de configuration afin qu'il écoute sur la bonne interface et qu'il utilise la récursion (named.conf)
* Créer le fichier de zone: 

      > Y indiquer les différents ressources record (Mail, VoIP, NS, Web public)
*  Indiquer au résolveur qu'il peut forwarder les requêtes concernant cette zone

* Créer le fichier de zone reverse

* Configurer la délégation de la zone parent


