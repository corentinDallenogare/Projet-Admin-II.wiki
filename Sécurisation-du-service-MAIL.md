# Identification des risques
Nous rencontrons différents types d'attaques sur les serveurs mails.

##  Email bombing : 

Il s'agit d'une attaque qui consiste a envoyer un grand nombre de mails à une adresse électronique pour tenter de saturer sa boîte de réception ou bien de submerger le serveur où l'adresse électronique est hébergée.

## Vol de mots de passes : 

Les personnes se connectant à une borne WiFi publique, ne sont pas protégé par une clé d’accès. Leurs données ne sont donc pas cryptées et celles-ci circulent en clair, y compris les mots de passe de comptes e-mail. 
Une personne disposant d’un logiciel de « reniflage » de trafic réseau peut donc récupèrer ces informations très facilement.

## Phishing

Cette attaque consiste à tromper une personne afin qu'elle transmette volontairement des informations personnelles. Les cybercriminels envoient généralement des messages de spam contenant un lien vers des sites malveillants. Ces attaques de phishing trompent les utilisateurs en les incitant à donner volontairement des informations sensibles ou à télécharger des programmes malveillants qui volent des données.
Ces attaques sont souvent déguisées, imitant souvent des sites connus.

## Spam

Il s'agit en général d'envois de grande quantité de mailpublicitaires. Certains pirates utilisent le spam afin d'envoyer des mails contenant des liens malveillants. 

De plus, si le hacker a réussi a obtenir l'accès a une boite mail d'une entreprise, il peut utiliser cette addresse afin de faire croire a un courrier légitime. 

## Attaque par repli / modification de certificat

Lors d'une communication, un hacker va modifier la réponse du serveur destinataire en indiquant que le serveur destinataire ne permet qu’une communication non sécurisée. Le hacker peut également indiquer un autre certificat, correspondant à un autre serveur.

Celui-ci peut donc modifier et lire les emails envoyés par la victimes


Lors d'une communication SMTP, 

# Contre-mesures contrant les risques identifiés
Afin de réduire les risques liées aux attaques, différentes options s'offrent à vous : 

## Se protéger de l'email bombing : 

La meilleure solution est de mettre en place un filtrage qui protègera toutes les addresses mails du nom de domaine.

## Se protéger du vol de mots de passes : 

Il faut crypter les communication POP et IMAP : 

* Utiliser le protocole TLS
* Utiliser le protocole SSL

Le cryptage TLS est un peu moins répandu, cependant la sécurité entre les deux protocoles est identique.

## Se protéger des attaques par repli / modification de certificat

* Utiliser le protocole DANE. Cela permetd’indiquer par l’intermédiaire d’un enregistrement DNS dédié qu’un serveur utilise bien le chiffrement TLS.
* Utiliser le protocole MTA-STS. Il permet d’annoncer aux serveurs émetteurs si un serveur destinataire impose le chiffrement TLS.
* Utiliser le protocole DMARC. Il permet a l'expéditeur de recevoir les résultats de l'authentification de ses messages par tout destinataire qui implémente DMARC

## Se protéger du spam : 

* Ne pas publier votre adresse en ligne 
* Utiliser un filtre anti spam
* Ne pas ouvrir un mail susceptible d’être un spam 
* Bloquer les addresses mails envoyant des emails de spam

## Se protéger du phishing

* Ne pas cliquer sur les pièces jointes ou sur les liens d'un email douteux
* Ne pas communiquer d'informations confidentielles par mail
* Vérifier l'addresse de l'expéditeur
* Utiliser le protocole SPF afin de vérifier si l'adresse mail de l'expéditeur lui appartient réellement.


# Choix des contre-mesures et justification.

Nous avons décidé de mettre en place différentes solutions : 

## Utilisation de DMARC

Afin d'uiliser DMARC, il faut génerer une clé avec ce site : https://dmarcly.com/tools/dkim-record-generator


