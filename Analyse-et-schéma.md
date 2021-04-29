# Modélisation du réseau
Nous avons décidé de diviser le réseau en différentes zones : 

* La zone entreprise
* La zone DMZ
* La zone interne

La zone interne ainsi que l'ntreprise se situe sur le VPS de Corentin
La zone DMZ quand à elle se situe sur le VPS d'Alexandre

Nous avons opté pour cette division pour deux raisons : 
* Séparer la DMZ du réseau interne
* Allèger un des VPS, afin d'obtenir de meilleures performances


# Schéma du prototype

![schéma réseau](https://github.com/corentinDallenogare/Projet-Admin-II/blob/main/images/adminII%20v7.png)


!!!!!!parler bse de donnée : dmz = aucune connexion => faire une exception pour connecter web a bdd
# Présentations des Zones : 

## Zone entreprise

Il s'agit de la Zone représentant les pièces physique de l'entreprise. Chaques pièces physique dispose d'une adresse ip dédiée.

L'adresse IP englobant toute cette zone est la suivante :  192.168.0.0/16

Les sous réseaux sont représentés comme ci : 
| Pièce  | Adresse IP | 
| ------------- | -------------  |
| Comptabilitée | 192.168.1.0/24  |
| Direction | 192.168.2.0/24  |
| Secrétariat | 192.168.3.0/24  |
| Atelier de production | 192.168.4.0/24  |
| Hangar | 192.168.5.0/24  |
| Commerciaux | 192.168.6.0/24  |


## Zone DMZ

La zone DMZ est la zone démilitarisée. Celle ci est isolée du réseau local et d'internet via un par feu. 
Cette zone contient les services : 
* Web
* DNS Externe
* VOIP
* Mail
### Service web : 
Il contient les deux sites externe de l'entreprise. C'est à dire le site pour les clients et le site pour les fournisseurs. 

### Service DNS Externe :
C'est celui-ci qui s'assure de transfèrer les informations de zone

### Service VOIP:
Ce service permet la communication des employés dans le batiment de l'entreprise

### Service mail :
Ce service permet la communication par mail de l'entreprise

## Zone Interne 
Il s'agit de la zone interne à l'entreprise. Elle contient les données sensibles de celle-ci.

Cette zone contient les services : 
* ERP
* Resolver
* SOA Interne
* La base de donnée

### ERP :
Il s'agit d'un site web dynamique accessible uniquement sur le réseau interne

### Resolver:
Il permet de résoudre les requètes récursive afin d'obtenir le bon lien en fonction de l'ip

### SOA Interne :
Il fait autorité sur notre dommaine. Il contient les informations de sa zone.

### Base de donnée
Il s'agit de la base de donnée de l'entreprise. Elle contient les différentes informations nécéssaire au bon fonctionnement de celle-ci.
Nous effectuerons une exception ici. La base de donnée étant sur un autre vps. Celle-ci doit donc être accessible avec un mot de passe et un user sécurisé. Celui-ci doit avoir les droits de rajouter des objets dans la base de donnée ainsi que d'afficher les objets présents dans celle-ci.

# Utilisation des ports : 
Les ports sont utilisés comme suit : 

* Les services web : 80 et 443
* La base de donnée : 3306
* Les services DNS : 53
* Le service VOIP : 5060
* Le service mail : 143 / 993 / 465