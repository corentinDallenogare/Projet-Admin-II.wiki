# Identification des risques
Nous rencontrons différent types d'attaques sur les serveurs dns.

## Cache Poisoning : 

Un hacker parvient à s'introduire dans le serveur. Il peut donc modifier l'adresse correspondant à b2b.l1-6.ephec-ti.be par l'IP d'un serveur lui appartenant

Lorsque l'utilisateur entre l'adresse b2b.l1-6.ephec-ti.be, il est dirigé vers le serveur DNS pour récupérer l'adresse IP correspondante. Le serveur DNS lui renvoie l'adresse introduite par le hacker. 

Le pirate renvoie donc l'utilisateur vers une page ressemblant à b2b.l1-6.ephec-ti.be, par exemple pour obtenir ses données personnelles.

On appelle ça du phishing.

## DNS ID spoofing
L'objectif est de rediriger des internautes vers des sites pirates. Pour cela, ceux-ci redirigent les utilisateurs vers l'ip voulue

## Attaque par amplification DNS (DDoS)
L’attaquant utilise un réseau d’ordinateurs infectés par des logiciels malveillants pour envoyer de grandes quantités de trafic vers un serveur DNS. Le but est de le surcharger afin de le ralentir ou de l’arreter.


# Contre-mesures contrant les risques identifiés
Afin de réduire le risques liées aux attaques, différentes options s'offrent à vous : 

* Mettre à jour BIND et masquer la version utilisée
* Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité
* Bien paramétrer les restrictions et les autorisations des requêtes des client
* Limiter les transferts de zone DNS

# Choix des contre-mesures et justification.

# Identification des risques résiduels (non-couverts par des contre-mesures)