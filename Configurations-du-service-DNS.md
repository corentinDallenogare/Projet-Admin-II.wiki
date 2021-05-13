# Etat de fonctionnement

* BIND9 est bien installé et fonctionnel. Ses fichiers de configurations (named.conf / named.conf.option / named.conf.local) sont complet et fonctionnels.
* Le dns est bien configuré avec son fichier de zone SOA externe, ainsi la délégation est totalement fonctionnelle (enregitrement A , CNAME , MX , et NS)
* Le dockerfile est complété et fonctionne parfaitement.
* Il manque le fichier de zone pour le SVR du VOIP, l'abandon de notre cammarade nous a fortement handicaper dans cette partie et nous avons décider de ne pas la faire pour raison de temps.
