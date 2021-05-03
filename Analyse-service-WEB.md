##  Besoins techniques

Le client a besoin d'un outil de gestion de stock, organisation de la production , point de vente. 
Apparemment gérer par l'outil ERP Web.
Le service WEB contient 3 sites web dont un portail web public qui présente les articles (www.woodytoys.be), un site web de vente en ligne réservé aux revendeurs (b2b.woodytoys.be) et le site de l'ERP.
Le site "vitrine" sera un site statique (HTML/CSS) les deux autres points de ventes seront implémenté en dynamique (PHP/ MySQL) .

## Eléments techniques

* Mettre en place une base de donnée
* Mettre en place un logiciel de serveur web
* Mettre en place d'une application pour afficher les pages PHP
* Mettre en place les deux sites b2b.woodytoys.be & www.woodytoys.be
* Mettre en place des serveurs locaux pour les sites web statique et dynamique

## Identification et comparaison des solutions possibles

Ici le choix se fait surtout sur le logiciel de serveur web qu'on utiliserait. .
<table>
        <thead>
        <tr>
            <th>Apache
            </th>
            <th>NGINX
            </th>
            <th>LightTPD
            </th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>+ Très populaire et complet</td>
            <td>+ Léger mais plus complet </td>
            <td>+ Léger</td>
        </tr>
        <tr>
            <td>+ Flexibilité de configuration</td>
            <td>+ Polyvalent</td>
            <td>+ Polyvalent et facile à configurer</td>
        </tr>
        <tr>
            <td>+ Installation / activation / désactivation de modules sans modifier les fichiers de configuration</td>
            <td>+ Facilement configurable</td>
            <td>+ Facilement configurable</td>
        </tr>
        <tr>
            <td>+ Open-source</td>
            <td>+ Rapide</td>
            <td>+ Monothread (peu de consommation de mémoire)</td>
        </tr>
        <tr>
            <td>+ module php facilement utilisable</td>
            <td>- Moins facile d'utilisation avec PHP</td>
            <td>+ facilement configurable avec php</td> 
        </tr>
        <tr>
            <td>+ Mise à jour régulière</td>
            <td>+ Beaucoup de documentation</td>
            <td>+ Utilisé par Youtube et Wikipedia</td>
        </tr>
        </tbody>
    </table>

En conclusion, notre choix va se diriger sur Apache car  c'est le leader et la documentation est très très complète.
En plus de cela apache nous avons besoin d'utiliser PHP pour les requêtes, Apache rend la tache facile avec les différents modules. Il suffit donc de rajouter le module PHP pour pouvoir utiliser du PHP dans le serveur directement. C'est pour moi un grand plus car c'est un paramètre principal pour le choix du serveur web ! Donc dans notre cas, apache est le plus adéquat.

## Choix, description et justification de la solution

Nous avons 3 VPS disponible pour héberger les serveurs. Nous pouvons donc séparer le site statique et  les sites dynamique sur plusieurs VPS.
Les serveurs seront donc héberger sur nos VPS, 2 dynamique sur le premier VPS et le statique sur le deuxième VPS. Ce qui vas permettre d'optimiser les performance et ainsi séparer les deux type de programmation.
Pour le serveur web, nous allons nous diriger vers Apache pour des raisons de fonctionnalités et de praticité.
Apache étant le leader comporte une documentation très complète en plus d'être très performant.
Pour **l'interpréteur PHP**, nous allons simplement utiliser un module plug-in PHP pouvant être directement intégré à Apache pour permettre la lecture des pages PHP.
Ainsi pour la base de donnée nous allons nous diriger vers **MySQL** car la combinaison des trois logiciel est la plus performante du marché pour les sites web.
La base de donnée doit être atteignable par l'ERP port 443 qui se trouve dans la zone interne. Facile car il ne doit pas passer par le firewall et donc le lien sera fait directement dans le Layer. Mais pour le WEB port 443 qui se trouve en DMZ nous allons devoir mettre une exception dans le firewall pour lui donner un accès sécuriser juste à lui.

Vous pouvez voir un bref apercu de l'implémentation web sur [notre schéma réseau](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-et-sch%C3%A9ma#sch%C3%A9ma-du-prototype)


## Eléments configuration 

* créer un container docker pour héberger le service et créer les fichiers nécéssaires(dockerfile, docker-compose, ..)
* Installation de apache, php et mysql et les utilitaires
* configuration de Apache : Virtual hosting, adresses ip , port
* configuration MySQl 
* Configurer l'accès à la base de donnée pour le site web externe dans le firewall 
* Configurer les relations avec le site web avec PHP 
* sécuriser la base de donnée et son accès.



