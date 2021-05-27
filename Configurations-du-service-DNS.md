# Etat de fonctionnement

* BIND9 est bien installé et fonctionnel. Ses fichiers de configurations (named.conf / named.conf.option / named.conf.local) sont complet et fonctionnels.
* Le dns est bien configuré avec son fichier de zone SOA externe, ainsi la délégation est totalement fonctionnelle (enregitrement A , CNAME , MX , et NS)
* Le dockerfile est complété et fonctionne parfaitement.
* Il manque le fichier de zone pour le SVR du VOIP, l'abandon de notre cammarade nous a fortement handicaper dans cette partie et nous avons décider de ne pas la faire pour raison de temps.


# IPV6

Afin de rajouter l'accès à l'ipv6 via notre DNS, il faut suivre ces étapes : 

Ajouter les lignes suivantes dans le fichier "/etc/network/interfaces"

      auto eth0
      iface eth0 inet6 static
              address 2001:41d0:404:200::80ab
              netmask 48
              gateway 2001:41d0:404:200::1

Il faut ensuite redémarrer le système réseau : 

       sudo systemctl restart networking

Pour finir, il faut ajouter les RR dans notre fichier de zone : 

      www IN AAAA  2001:41d0:404:200::80ab
      b2b IN AAAA  2001:41d0:404:200::80ab
      ns IN AAAA  2001:41d0:404:200::80ab
      mail IN AAAA  2001:41d0:404:200::80ab

Nous pouvons ensuite visiter notre site à l'adresse suivante : http://[2001:41d0:404:200::80ab]/