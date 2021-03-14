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
			

<table  style="font-size: 85%; text-align: center; width: auto;">

    <thead><tr>
        <th style="width:20em" class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Server
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Name_server#Authoritative_name_server" title="Name server">Authoritative</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Name_server#Recursive_query" title="Name server">Recursive</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Recursion <a href="/wiki/Access_control_list" class="mw-redirect" title="Access control list">ACL</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Secondary mode
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Name_server#Caching_name_server" title="Name server">Caching</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Domain_Name_System_Security_Extensions" title="Domain Name System Security Extensions">DNSSEC</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/TSIG" title="TSIG">TSIG</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/IPv6" title="IPv6">IPv6</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Wildcard_DNS_record" title="Wildcard DNS record">Wildcard</a>
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Free Software
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Interface
        </th>
        <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending"><a href="/wiki/Split-horizon_DNS" title="Split-horizon DNS">split horizon</a>
        </th></tr></thead><tbody>
<tr>
    <th><a href="/wiki/F5_Networks" title="F5 Networks">BIG-IP DNS</a>
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td>API, command line
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td></tr>
<tr>
    <th><a href="/wiki/BIND" title="BIND">BIND</a>
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes (since 9.x)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes (since 4.x)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>Web<sup id="cite_ref-bind_web_21-0" class="reference"><a href="#cite_note-bind_web-21">[Note 1]</a></sup>, command line
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td></tr>
<tr>
    <th><a href="/wiki/PowerDNS" title="PowerDNS">PowerDNS</a>
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes<sup id="cite_ref-powerdns_sec6_22-0" class="reference"><a href="#cite_note-powerdns_sec6-22">[Note 2]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes (since 3.0) <sup id="cite_ref-powerdns_dnssec_23-0" class="reference"><a href="#cite_note-powerdns_dnssec-23">[Note 3]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes (since 3.0)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes<sup id="cite_ref-powerdns_sec6_22-1" class="reference"><a href="#cite_note-powerdns_sec6-22">[Note 2]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>REST, Web<sup id="cite_ref-powerdns_web_24-0" class="reference"><a href="#cite_note-powerdns_web-24">[Note 4]</a></sup>, command line
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial<sup id="cite_ref-powerdns_views_25-0" class="reference"><a href="#cite_note-powerdns_views-25">[Note 5]</a></sup>
    </td></tr>
<tr>
    <th><a href="/wiki/Djbdns" title="Djbdns">djbdns</a>
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes<sup id="cite_ref-djbsec_26-0" class="reference"><a href="#cite_note-djbsec-26">[Note 6]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial<sup id="cite_ref-djbdns_dnssec_27-0" class="reference"><a href="#cite_note-djbdns_dnssec-27">[Note 7]</a></sup>
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial via generic records. <a rel="nofollow" class="external autonumber" href="http://www.fefe.de/dns/">[6]</a>
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial<sup id="cite_ref-djbdns_wild_28-0" class="reference"><a href="#cite_note-djbdns_wild-28">[Note 8]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>command line and web (<a rel="nofollow" class="external text" href="http://vegadns.org/">VegaDNS</a> &amp; <a rel="nofollow" class="external text" href="http://www.nictool.com/">NicTool</a>)
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes<sup id="cite_ref-locations_29-0" class="reference"><a href="#cite_note-locations-29">[Note 9]</a></sup>
    </td></tr>

<tr>
    <th><a href="/wiki/Pdnsd" title="Pdnsd">pdnsd</a>
    </th>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No <sup id="cite_ref-30" class="reference"><a href="#cite_note-30">[21]</a></sup>
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>command line, pdnsd-ctl program
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial
    </td></tr>



<tr>
    <th><a href="/wiki/Dnsmasq" title="Dnsmasq">Dnsmasq</a>
    </th>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial<sup id="cite_ref-masqauth_32-0" class="reference"><a href="#cite_note-masqauth-32">[Note 11]</a></sup>
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes (since 2.69) <sup id="cite_ref-masqdnssec_33-0" class="reference"><a href="#cite_note-masqdnssec-33">[Note 12]</a></sup>
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>command line
    </td>
    <td style="background:#FFB;vertical-align:middle;text-align:center;" class="table-partial">Partial<sup id="cite_ref-masqsplit_34-0" class="reference"><a href="#cite_note-masqsplit-34">[Note 13]</a></sup>
    </td></tr>

<tr>
    <th><a href="/wiki/Knot_DNS" title="Knot DNS">Knot DNS</a>
    </th>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#F99;vertical-align:middle;text-align:center;" class="table-no">No
    </td>
    <td data-sort-value="" style="background: #ececec; color: #2C2C2C; vertical-align: middle; text-align: center;" class="table-na">N/A
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td data-sort-value="" style="background: #ececec; color: #2C2C2C; vertical-align: middle; text-align: center;" class="table-na">N/A
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes
    </td>
    <td>command line
    </td>
    <td style="background:#9F9;vertical-align:middle;text-align:center;" class="table-yes">Yes<sup id="cite_ref-knotdns_modules_35-0" class="reference"><a href="#cite_note-knotdns_modules-35">[Note 14]</a></sup>
    </td></tr>



</tbody></table>


# Choix, descriptif précis et justification de la solution

Suite à l'analyse des différentes possibilitées nous avons décidé d'utiliser Bind9. Le choix de cette solution c'est fait via différents critères. Tout d'abord, Bind9 est le serveur DNS le plus utilisé sur internet. Ensuite il s'agit d'un logiciel libre, ce qui nous permet de réduire les couts lié au développement du réseau. De plus, il est disponible sur la plupart des plates-formes Unix et Linux, ce qui permet un large choix de la platforme a utiliser. Enfin, la liste des fonctionnalitées de BIND est très complète, ce qui permet une évolution facile du système. 

# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 Installer les disques durs dans les slots prévus.
 Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
 Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
 ...
 ...


