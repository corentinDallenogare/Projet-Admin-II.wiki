# Configuration et maintenance

Cette rubrique reprendra toutes les configurations et étapes afin de démarrer le réseau interne et le terminer sans soucis. Ainsi que des aides pour la maintenance de ce service.

## Commandes de test des services
### Commandes au démarrage du service réseau interne

Nous utilisons un docker compose. C'est un outil qui permet de définir et d'exécuter des applications docker multi-conteneurs.
Le fichier est au format YAML, il permet de configurer les différents services de l'applications. 
C'est très simple puisque après l'avoir créer, il suffit d'une commande pour créer et démarrer tout les services de la configuration.
La commande permettant de lancer notre fichier de configuration pour le service réseau interne est : > 
> `docker-compose up -d`

### Commandes pour l'arrêt du service réseau interne 

Pour l'arrêt des services du réseau interne, nous avons opté pour un script shell automatisé.
Cela est très pratique car ça permet de stopper les services voulus en une seule ligne de commande. Pour cela, il suffit d'être dans le bon répertoire (celui qui contient le script stop.sh) et d'appeler le script en lui même:
> `./stop.sh`

Pour plus d'informations sur notre automatisation , vous pouvez vous renseignez sur [la page dédié](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Automatisation) à cela.

# Maintenance 

# Troubleshooting

### Erreurs fréquentes à ne pas faire

https://www.installerunserveur.com/configuration-bind9


