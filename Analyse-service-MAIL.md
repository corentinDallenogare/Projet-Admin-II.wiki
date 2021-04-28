## Cahier des charges 
L'entreprise à besoin d'un **service mail** permettant d'avoir : 

    * - Une adresse email par employé au format nom.prenom@woodytoys.be 
    * - Une adresse email générique permettant aux clients de contacter le magasin au format contact@woodytoys.be
    * - Une adresse email permettant aux clients de contacter les commerciaux au format b2b@woodytoys.be

Et chaque employé peut consulté son adresse email même en **déplacement ou à domicile** et ainsi **envoyer** des messages via un **client mail classique** (ex : gmail, outlook,..)

***

##  Besoins techniques

* Implémenter un serveur SMTP , IMAP et POP
* Configurer le SOA externe pour qu'il puisse indiquer le serveur mail responsable des mails 
* Configurer le firewall pour qu'il redirige l'accès aux mails vers le serveur mail utilisé
* Configurer des adresses email pour tout les employés de l'entreprise et des adresse mail générique.

***
## Solutions possible 
Pour une raison budgétaire les propositions suivantes sont des solutions gratuites.

### Citadel
> Citadel/UX (généralement appelé simplement "Citadel") est une suite de collaboration (messagerie et groupware) qui descend de la famille de programmes Citadel, devenue populaire dans les années 1980 et 1990 en tant que plate-forme de système de chat électronique. Il est conçu pour fonctionner sur des systèmes d'exploitation open source tels que Linux ou BSD. Bien qu'il soit utilisé pour de nombreux systèmes de babillards électroniques, en 1998, les développeurs ont commencé à étendre ses fonctionnalités à une plate-forme de collecticiel à usage général. Afin de moderniser la plate-forme Citadel pour Internet, les développeurs de Citadel/UX ont ajouté des fonctionnalités telles que les calendriers partagés, la messagerie instantanée et des implémentations intégrées de protocoles Internet tels que SMTP, IMAP, Sieve, POP3, GroupDAV et XMPP. Tous les protocoles offrent un cryptage OpenSSL pour une sécurité supplémentaire. Les utilisateurs des systèmes Citadel/UX ont également à leur disposition une interface utilisateur basée sur le Web qui utilise des fonctionnalités de type Ajax pour permettre une interaction avec le système semblable à celle d'une application. Citadel utilise la base de données Berkeley DB pour tous ses magasins de données, y compris la base de messages. Citadel/UX est devenu un logiciel libre et gratuit soumis aux termes de la licence publique générale GNU (GPLv2) en 1999[2]. En 2007, Citadel a fait l'objet d'une nouvelle licence GPLv3[3].

###  Axigen
> Axigen est un serveur de messagerie Linux, Windows et Docker doté de fonctionnalités de groupware et de collaboration. Il prend en charge les services SMTP, IMAP, POP3 et webmail, et comprend des fonctionnalités telles qu'un serveur de listes de diffusion intégré, des options d'intégration Antivirus et Antispam, et diverses capacités mobiles, notamment un webmail convivial et la prise en charge d'Exchange ActiveSync. Axigen peut être hébergé dans des centres de données, sur des supports nus ou des clouds privés ou publics de votre choix.
Une version gratuite du serveur de messagerie est disponible, ainsi que le serveur de messagerie pour entreprises et le serveur de messagerie MSP pour les fournisseurs de services gérés, comprenant des fonctionnalités telles qu'un organiseur personnel et des politiques de sécurité avancées. La solution de serveur de messagerie ISP de classe opérateur complète la gamme de produits Axigen, avec le support du clustering et l'administration déléguée.
La dernière version, Axigen 10.3.2, ajoute de nouvelles couches de sécurité telles que la vérification en deux étapes, la gestion des certificats SSL, la recherche par calendrier, un nouveau flux d'installation et une prise en charge accrue des derniers systèmes d'exploitation tels que Red Hat Enterprise 8 ou Windows Server 2019.

###  Kolab 
> Kolab est une suite de groupware gratuite et open source. Elle se compose du serveur Kolab et d'une grande variété de clients Kolab, dont KDE PIM-Suite Kontact, Roundcube web frontend, Mozilla Thunderbird et Mozilla Lightning avec l'extension SyncKolab et Microsoft Outlook avec les PlugIns Kolab-Connector propriétaires.

###  Zentyal

> Zentyal (précédemment connu sous le nom de eBox Platform[2]) est une solution de messagerie et de groupware open source basée sur Ubuntu Linux[3][4][5][6].
Zentyal avait l'habitude d'implémenter les protocoles de Microsoft Exchange Server au dessus de composants open source standards (tels que Dovecot, Postfix, Samba, etc.) afin de fournir une compatibilité native avec les clients Microsoft Outlook. Depuis la version 5, Zentyal a abandonné la compatibilité native avec Microsoft Outlook utilisant le protocole MAPI via OpenChange, en raison de problèmes non spécifiés[7] Le projet OpenChange a été abandonné en décembre 2015.
Les protocoles de messagerie et de groupware supportés par Zentyal sont ActiveSync, SMTP, POP, IMAP, CalDAV, CardDAV et Active Directory.
Zentyal est distribué en deux packages : Zentyal Server pour les PME et Zentyal Cloud pour les hébergeurs. Zentyal Server a une édition de développement qui est librement téléchargeable et son code source est disponible sous les termes de la licence publique générale GNU.

### Postfix

> Postfix est un serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques (courriels) et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.
Postfix permet de gérer presque tous les cas d'une utilisation professionnelle. Utilisé avec les expressions rationnelles dans un fichier junk et une liste publique anti-spam, il permet d'éviter bon nombre de spams sans même devoir scanner les contenus de message.
On trouve quelques howtos sur le site officiel de Postfix. Afin d'optimiser l'analyse de courriels, Postfix permet de déléguer la gestion de ceux-ci à un processus externe, qui se chargera de déterminer si le courriel est accepté ou refusé (très utile dans les systèmes anti-pourriel).

***
## Comparatif des solutions proposées
<table role="table">
	<tbody><tr>
		<th></th>
		<th>Citadel</th>
		<th>Axigen</th>
		<th>Zentyal</th>
		<th>Kolab</th>
                <th>postfix</th>
	</tr>
	<tr>
		<th>OS</th>
		<td>Linux, macOS</td>
		<td>Linux, Windows</td>
		<td>Linux</td>
		<td>Linux</td>
                <td>Linux / macOs </td>
	</tr>
	<tr>
		<th>SMTP</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui</td>
	</tr>
	<tr>
		<th>POP3</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui mais via dovecot</td>
	</tr>
	<tr>
		<th>IMAP</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui mais via dovecot</td>
	</tr>
        <tr>
		<th>SMTP over TLS</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui</td>
	</tr>
        <tr>
		<th>POP over TLS</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>non</td>
	</tr>
        <tr>
		<th>SSL</th>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui</td>
	</tr>
        <tr>
		<th>Webmail service</th>
		<td>oui</td>
		<td>Ajax, basic & mobile </td>
		<td>oui</td>
		<td>oui</td>
                <td>non</td>
	</tr>
        <tr>
		<th>Base de donnée</th>
		<td>oui</td>
		<td>Intégrée et optimisée pour les e-mails et les logiciels de groupes</td>
		<td>oui</td>
		<td>oui</td>
                <td>oui</td>
	</tr>
	<tr>
		<th>IPv6</th>
		<td>oui</td>
		<td>oui</td>
		<td>Non</td>
		<td>oui</td>
                <td>oui</td>
	</tr>
	<tr>
		<th>Support/documentation</th>
		<td>Complète</td>
		<td>Très complète</td>
		<td>Très complète</td>
		<td>Un peu faible</td>
                <td>Semble complète</td>
	</tr>
	<tr>
		<th>License</th>
		<td>GPLv3</td>
		<td>Propriétaire - gratuit pour 5 domaines, 5 utilisateurs, 5 groupes</td>
		<td>GPLv2</td>
		<td>GPLv3</td>
                <td>IBM liscence</td>
	</tr>
</tbody></table>

[Source des informations du tableau](https://en.wikipedia.org/wiki/Comparison_of_mail_servers)
***
## Choix, description et justification de la solution

Nous avons choisi **Postfix ** car il possède une énorme documentation et il est gratuit à vie (liscence IBM). L'implémentation de ce serveur web est rendue plus facile grâce à sa documentation ainsi qu'a l'énorme communauté utilisant postfix. Postfix permet aussi une forte sécurisation des mails ce qui est très important dans n'importe quel entreprise.
L'utilisation de Postfix requiert l'utilisation d'un autre serveur mail pour les protocoles IMAP et POP, j'ai choisi d'utiliser Dovecot qui est le meilleur choix pour fonctionné avec postFix.
Il est open-source (gratuit), complet et facile à mettre en place.
Vous pouvez voir un apercu de la configuration sur [notre schéma réseau](https://github.com/corentinDallenogare/Projet-Admin-II/wiki/Analyse-et-sch%C3%A9ma#sch%C3%A9ma-du-prototype)

***
## Etape de configuration 

* Installer Postfix et l’implémenter (en tant que serveur SMTP, POP et IMAP)
* Implémenter et configurer un webmail (pour pour gérer l'accès aux mails de l'extérieur)
* Installer Dovecot et l'implémenter
* Chaque employé doit possèder une adresse mail
* Créer l'adresse 'contact@wtX.ephec.be'
* Rediriger les mails depuis contact@woodytoys.be vers b2b@woodytoys.be
* bonus Implémenter un annuaire afin de lier les boites mail à une gestion centralisée des identités
* Possibilité d'envoyer un mail depuis une adresse de l'entreprise vers l'extérieur ,  depuis n'importe quelle adresse vers une adresse de l'entreprise et entre personnes de l'entreprise
* Le service mail fonctionne également en IPv6
* Préciser le MX dans le SOA externe
* configurer le serveur mail pour que les boites mails soient consultable (depuis le fichier serveur, dans l'entreprise et en déplacement)
* Configurer le serveur mail afin qu'il soit possible d'envoyer un mail (depuis le fichier serveur, dans l'entreprise et en déplacement)
* Dans le firewall, préciser un port forward afin de rediriger l'accès aux mails vers le servermail !


