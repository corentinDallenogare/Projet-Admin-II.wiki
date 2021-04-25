# Maintenance du VPS

## Création des utilisateurs : 

Afin de créer un utilisateur sur le vps, il faut utiliser la commande suivante : 

      sudo adduser nomUtilisateur

Ensuite, il faut lui donner les privilège. Pour cela, utilisez la commande suivante : 

      sudo adduser nomUtilisateur sudo
## Sécurisation avec une clef

Afin de protéger au mieux notre vps, nous pouvons implémenter la connexion avec une clef. Pour se faire, il faut générer une péire de clef avec putty. 
Nous allons ensuite garder la clef privée pour nous même. La cléf publique vas quand à elle etre copiée dans le fichier "authorized_keys" sur le vps.
L'ajout d'une paraphrase est recommandée. Elle permet d'ajouter une sécuritée en plus.

## Sécurisation avec fail to ban

Afin d'éviter les attaques de brut force, un fail to ban est indispensable. 
Pour ce faire, il faut l'ajouter avec cette commande : 

      apt-get install fail2ban
Ensuite, il faut utiliser cette commande : 

      cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

Vous pouvez parametrer différentes options dans le fichier de configuration. Nous règlerons ici le nombre de tentative de connexion à 3. 
Afin de voir la liste des personnes bannie, vous pouvez utiliser la commande suivante : 

      sudo fail2ban-client status sshd

Si vous vous êtes auto-banni, il faut demander a une personne de vous débannir. Cette personne doit avoir une adresse ip différente de la votre et doit se connecter avec vos identifiants sur votre vps. Elle doit ensuite utiliser cette commande pour vous débannir :
 
      sudo fail2ban-client set sshd unbanip ipADebannir

## Supression de la connexion root via SSH
Afin de désactiver la connexion en ssh root, il faut utiliser cette commande : 

      nano sshd_config
Ensuite, vous devez modifier la ligne "permitrootlogin". La valeur doit être mise sur "no"

# Débuter avec Docker

## Installation de docker-compose
Afin d'utiliser l'utilitaire docker-compose, il faut installer celui-ci. Suivez ces différentes étapes afin de pouvoir l'utiliser correctement.

1. Installation : 

      sudo curl -L "https://github.com/docker/compose/releases/download/1.29.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

2. Gestion des droits : 

      sudo chmod +x /usr/local/bin/docker-compose
      sudo chmod 666 /var/run/docker.sock

3. Vérification de l'installation : 

      docker-compose --version    

4. Ajout d'un utilisateur a docker-compose : 

      sudo usermod -aG docker monUtilisateur

## Utiliser docker-compose 

Afin d'utiliser docker-compose, vous aurez besoin d'un fichier "docker-compose.yml". Celui-ci contiendra les différentes directives pour lancer votre container docker