# Identification des risques
Nous rencontrons différents types d'attaques sur les serveurs mails.

##  Email bombing : 

Il s'agit d'une attaque qui consiste a envoyer un grand nombre de mails à une adresse électronique pour tenter de saturer sa boîte de réception ou bien de submerger le serveur où l'adresse électronique est hébergée.

## Vol de mots de passes : 

Les personnes se connectant à une borne WiFi publique, ne sont pas protégées par une clé d’accès. Leurs données ne sont donc pas cryptées et celles-ci circulent en clair, y compris les mots de passe de comptes e-mail. 
Une personne disposant d’un logiciel de « reniflage » de trafic réseau peut donc récupérer ces informations très facilement.

## Phishing

Cette attaque consiste à tromper une personne afin qu'elle transmette volontairement des informations personnelles. Les cybercriminels envoient généralement des messages de spam contenant un lien vers des sites malveillants. Ces attaques de phishing trompent les utilisateurs en les incitant à donner volontairement des informations sensibles ou à télécharger des programmes malveillants qui volent des données.
Ces attaques sont souvent déguisées, imitant souvent des sites connus.

## Spam

Il s'agit en général d'envois de grandes quantités de mail publicitaires. Certains pirates utilisent le spam afin d'envoyer des mails contenant des liens malveillants. 

De plus, si le hacker a réussi à obtenir l'accès à une boite mail d'une entreprise, il peut utiliser cette adresse afin de faire croire à un courrier légitime. 

## Attaque par repli / modification de certificat

Lors d'une communication, un hacker va modifier la réponse du serveur destinataire en indiquant que le serveur destinataire ne permet qu’une communication non sécurisée. Le hacker peut également indiquer un autre certificat, correspondant à un autre serveur.

Celui-ci peut donc modifier et lire les emails envoyés par la victime.


Lors d'une communication SMTP, 

# Contre-mesures contrant les risques identifiés
Afin de réduire les risques liés aux attaques, différentes options s'offrent à vous : 

## Se protéger de l'email bombing : 

La meilleure solution est de mettre en place un filtrage qui protègera toutes les adresses mails du nom de domaine.

## Se protéger du vol de mots de passe : 

Il faut crypter les communications POP et IMAP : 

* Utiliser le protocole TLS
* Utiliser le protocole SSL

Le cryptage TLS est un peu moins répandu, cependant la sécurité entre les deux protocoles est identique.

## Se protéger des attaques par repli / modification de certificat

* Utiliser le protocole DANE. Cela permet d’indiquer par l’intermédiaire d’un enregistrement DNS dédié qu’un serveur utilise bien le chiffrement TLS.
* Utiliser le protocole MTA-STS. Il permet d’annoncer aux serveurs émetteurs si un serveur destinataire impose le chiffrement TLS.
* Utiliser le protocole DMARC. Il permet à l'expéditeur de recevoir les résultats de l'authentification de ses messages par tout destinataire qui implémente DMARC

## Se protéger du spam : 

* Ne pas publier votre adresse en ligne 
* Utiliser un filtre anti spam
* Ne pas ouvrir un mail susceptible d’être un spam 
* Bloquer les adresses mails envoyant des emails de spam

## Se protéger du phishing

* Ne pas cliquer sur les pièces jointes ou sur les liens d'un email douteux
* Ne pas communiquer d'informations confidentielles par mail
* Vérifier l'adresse de l'expéditeur
* Utiliser le protocole SPF afin de vérifier si l'adresse mail de l'expéditeur lui appartient réellement.


# Choix des contre-mesures et justification.

Nous avons décidé de mettre en place différentes solutions : 


## Utilisation de DMARC
Afin d'utiliser DMARC, il faut rajouter cette clé dans le fichier de zone comme ceci : 

      _dmarc      IN        TXT        ("v=DMARC1;p=reject;sp=reject;pct=10;"
       "adkim=r;aspf=r;fo=1;ri=86400")


## Utilisation de DKIM
Afin d'utiliser DKIM, il faut générer une clé avec ce site : https://dmarcly.com/tools/dkim-record-generator

Il faut ensuite rajouter cette clé dans le fichier de zone 

      mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa;  " "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAntTIjD/iDHtiTyXMIEKbBkb7W/KmvA0P9oZqfVrhp2Rpnqwg6W/+X1ZTSdW+2SIUMO1YobARP1hhwbAnfgBmO04XPh1Ytq4sMZSclMC/MdfrRntyugVtjucQlJACeXQRMxZIkKmPQpqBsEv8JP5v4PLiguNF2CPZ53bGS9SHHK0dX2JQPldtMdEbmCZAAjzsZ848Pl0WaBZORh" "j7OiGLW8Wdr3mzEOhj76Hwy9VD433ui37CuIbHL1lShkFUSE6ZbvO6ryqba4Bk/DMGdlMsEF2624KnXr5HUHrMfM+wCkFWbntLNkkLEniRIeIx3AIdP5c1UI44Sh/DNy/MK/uwHQIDAQAB" ) ; ----- DKIM key mail for l1-6.ephec-ti.be

## Utilisation de SPF

Afin de vérifier si l'adresse mail de l'expéditeur lui appartient réellement il faut implémenter SPF. 
Pour ce faire, rajouter ceci dans le fichier de zone : 

      @           IN        TXT     "v=spf1 a mx ip4:135.125.101.227 include:_spf.google.com ~all"

## Cryptage SSL


Afin de sécuriser nos mails, il faut crypter l'envoi de ceux-ci. Pour ce faire, il faut rajouter cette commande dans le dockerfile : 

      RUN openssl req -new -x509 -days 3650 -nodes -newkey rsa:4096 -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem -subj "/C=BE/ST=Braban-wallon/L=Glabais/O=Ephec/OU=IT/CN=mail.l1-6.ephec-ti.be"


## SpamAssassin

Il s'agit d'un logiciel anti spam libre développé par les auteurs du serveur web Apache.
Il est adaptable sur de nombreux serveurs de courriels dont Postfix

### Fonctionnement  

Le logiciel fait passer un certain nombre de tests au message. En fonction du résultat de ces tests, il attribue un score au message.
Si le score dépasse une certaine note, celui-ci est automatiquement considéré comme du spam. Dans ce cas, l'entête du mail est modifié et nous y retrouvons "***** SPAM *****" 

Plusieurs critères sont utilisés afin de tester les messages : 

* Regarde si l'email est sur une liste noire
* Inspection de l'en-tête
* Analyse du message 

### Installation : 

Afin d'installer le filtre antispamm il faut utiliser cette commande : 

      apt-get install -y spamassassin spamc

Il faut ensuite indiquer à Postfix qu’on utilise SpamAssassin. Il faut modifier le fichier "/etc/postfix/master.cf"

On cherche la ligne :

       smtp      inet  n       -       -       -       -       smtpd

On ajoute juste en dessous : 

       -o content_filter=spamassassin


À la fin de ce même fichier, il faut ajouter les lignes :

       spamassassin unix -     n       n       -       -       pipe
       user=spamd argv=/usr/bin/spamc -f -e /usr/sbin/sendmail -oi -f ${sender} ${recipient}

Enfin, il faut démarrer les services : 

       systemctl start spamassassin
       postfix reload


# Test des mesures mise en place


## DKIM, DMARC, SPF
Afin de tester si les mesures ont bien été mise en place, Il faut utiliser l'outil [mxtoolbox](https://mxtoolbox.com/SuperTool.aspx).

Celui-ci permet de tester la mise en place de DKIM, DMARC et SPF.
