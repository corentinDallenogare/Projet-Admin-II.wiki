# Identification des risques :  

Pour établir les risques possible d'un site web j'ai trouvé le [TOP 10 OWASP](https://owasp.org/www-project-top-ten/)(Open Web Application Security Projet) qui reprend les failles les plus connues pour un site web. Sorti en 2017 il est toujours d'application même si le [TOP10 de 2021](https://www.owasptopten.org/thedata) est en cours d'élaboration.

Voici le top 10 : 


1. Injection:

Les failles d'injection, telles que l'injection SQL, NoSQL, OS et LDAP, se produisent lorsque des données non fiables sont envoyées à un interpréteur dans le cadre d'une commande ou d'une requête. Les données hostiles de l'attaquant peuvent inciter l'interpréteur à exécuter des commandes non souhaitées ou à accéder à des données sans autorisation appropriée.

2. Broken Authentication:

Les fonctions d'application liées à l'authentification et à la gestion des sessions sont souvent mises en œuvre de manière incorrecte, ce qui permet aux attaquants de compromettre les mots de passe, les clés ou les jetons de session, ou d'exploiter d'autres défauts de mise en œuvre pour prendre l'identité d'autres utilisateurs de manière temporaire ou permanente.

3. Sensitive Data Exposure:

De nombreuses applications Web et API ne protègent pas correctement les données sensibles, telles que les données financières, les données de santé et les informations nominatives. Les attaquants peuvent voler ou modifier ces données faiblement protégées pour commettre des fraudes à la carte de crédit, des vols d'identité ou d'autres délits. Les données sensibles peuvent être compromises sans protection supplémentaire, comme le cryptage au repos ou en transit, et nécessitent des précautions particulières lorsqu'elles sont échangées avec le navigateur.

4. XML External Entities (XXE):

De nombreux processeurs XML anciens ou mal configurés évaluent les références à des entités externes dans les documents XML. Les entités externes peuvent être utilisées pour divulguer des fichiers internes à l'aide du gestionnaire URI de fichiers, des partages de fichiers internes, l'analyse de ports internes, l'exécution de code à distance et des attaques par déni de service.

5. Broken Access Control: 

Les restrictions sur ce que les utilisateurs authentifiés sont autorisés à faire ne sont souvent pas correctement appliquées. Les attaquants peuvent exploiter ces failles pour accéder à des fonctionnalités et/ou des données non autorisées, telles que l'accès aux comptes d'autres utilisateurs, la consultation de fichiers sensibles, la modification des données d'autres utilisateurs, la modification des droits d'accès, etc.

6. Security Misconfiguration:

La mauvaise configuration de la sécurité est le problème le plus fréquemment rencontré. Cela résulte généralement de configurations par défaut non sécurisées, de configurations incomplètes ou ad hoc, de stockage en nuage ouvert, d'en-têtes HTTP mal configurés et de messages d'erreur verbeux contenant des informations sensibles. Non seulement tous les systèmes d'exploitation, les frameworks, les bibliothèques et les applications doivent être configurés de manière sécurisée, mais ils doivent également être corrigés/mises à niveau en temps opportun.

7. Cross-Site Scripting XSS:

Les failles XSS se produisent lorsqu'une application inclut des données non fiables dans une nouvelle page Web sans validation ni échappement appropriés, ou met à jour une page Web existante avec des données fournies par l'utilisateur en utilisant une API de navigateur capable de créer du HTML ou du JavaScript. Le XSS permet aux attaquants d'exécuter des scripts dans le navigateur de la victime, ce qui peut détourner les sessions de l'utilisateur, défigurer les sites Web ou rediriger l'utilisateur vers des sites malveillants.


8. Insecure Deserialization

Une désérialisation non sécurisée conduit souvent à l'exécution de code à distance. Même si les défauts de désérialisation n'entraînent pas l'exécution de code à distance, ils peuvent être utilisés pour réaliser des attaques, notamment des attaques par rejeu, des attaques par injection et des attaques par élévation de privilèges.

9. Using Components with Known Vulnerabilities:

Les composants, tels que les bibliothèques, les frameworks et autres modules logiciels, s'exécutent avec les mêmes privilèges que l'application. Si un composant vulnérable est exploité, une telle attaque peut faciliter de graves pertes de données ou la prise de contrôle du serveur. Les applications et les API utilisant des composants présentant des vulnérabilités connues peuvent miner les défenses des applications et permettre diverses attaques et incidences.

10. Insufficient Logging & Monitoring:

L'insuffisance de la journalisation et de la surveillance, associée à l'absence ou à l'inefficacité de l'intégration avec la réponse aux incidents, permet aux attaquants de poursuivre leurs attaques sur les systèmes, de maintenir la persistance, de passer à d'autres systèmes et d'altérer, d'extraire ou de détruire des données. La plupart des études sur les brèches montrent que le temps de détection d'une brèche est supérieur à 200 jours, généralement détecté par des parties externes plutôt que par des processus ou une surveillance internes.



# Contre mesure mise en place pour contrer les risques


<table role="table">
<thead>
<tr>
<th>Contre mesure</th>
<th>Faille couvertes</th>
<th>Explications de la contre mesure</th>
</tr>
</thead>
<tbody>
<tr>
<td>Maintenance de la sécurité serveur</td>
<td>A9, A10</td>
<td>Se tenir au courant des mise à jour et des nouvelles technologie de protection du serveurs et des services et les implémentés. Vérifier régulièrement si de nouvelles mise à jours systèmes t logicielles sortent afin de maintenir une sécurité constante. </td>
</tr>
<tr>
</tr>
<tr>
<td>Vérification des droits des utilisateurs de la db</td>
<td>A5</td>
<td>Il faut faire attention à ne pas accorder des droits trop élevés aux utilisateurs de la DB car si une personne malveillante prend possession de l'ordinateur de cet utilisateur il pourrait utiliser ces droits de façon irréversible. Même par erreur tout peut arriver donc il faut bien faire gaffe quand on donne des droits sur la db à un utilisateur.
</td>
</tr>
<tr>
<td>UFW</td>
<td>A6</td>
<td>C'est un pare-feu simple visant à bloquer l'accès aux ports soit de l'extérieur soit de l'intérieur. Ici on bloque certains port du serveur pour qu'ils ne soient pas accessible de l'extérieur.</td>
</tr>
<tr>
<td>protection HTTPS avec certificat valide</td>
<td>A2, A1, A6, A8</td>
<td>Il est très important de fournir une protection HTTPS au serveur web pour qu'aucun pirate ne puisse intercepté de données lors d'échange sur un site web, en créant le canal HTTPS sécurisé l'intégrité des données est établie.</td>
</tr>
<td>Changer le certificat SSL en certificat TSL</td>
<td>A2, A1, A6, A8</td>
<td>Il est très important de fournir une protection HTTPS non obsolète et la protection SSL est obsolète depuis plusieurs années, il faut changer le certificat pour être à jour.</td>
</tr>
<tr>
<td>Anti DDOS</td>
<td>A4, A8, A9</td>
<td>Une protection anti-ddos est fournie gratuitement pour n'importe quel VPS OVH ce qui fourni une protection en plus pour ce genre d'attaque </td>
</tr>
<tr>
<td>Sécurisation PHP </td>
<td>A3</td>
<td>Nous avons ajouter une fonction PHP : htmlentities pour empécher le XSS et le cross-scripting, cela vas permettre de résoudre la faille de sécurité injection </td>
</tr>
<td>Sécurisation SQLI </td>
<td>A1 A5 A6</td>
<td>Utilisation d'une fonction sqli pour empêcher le SQLI avec une fonction spéciale "real_escape_string"</td>
</tr>
</tbody>
</table>


# Solutions mises en place 

###  UFW(firewall) : 

Voici les commandes permettant l'installation du firewall : 

`sudo apt-get install ufw`

Ensuite il faut autorisé l'accès au ports 22(accès ssh), 80 (http) et 443 (https) : `sudo ufw allow [22, 80, 443]`

Ne pas oublier d'activer les nouvelles règles : `sudo ufw enable`

Quelques commandes utiles : 
* Désactiver le firewall :  `sudo ufw disable` 
* Voir les règles actives :  `sudo ufw status`


### OpenSSL 

OpenSSL est utilisé pour créer un certificat https et rediriger le port 80(http) vers le port 443

* Génération des clés via la cette commande : `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt`
* Modifier le fichier apache2.conf pour faire une redirection vers le https au niveau des Virtualhost en y ajoutant la ligne suivante : Redirect permanent / https://...
* On ajoute deux Virtualhost vers le port 443 dans le fichier default.ssl se trouvant dans /ect/apache2/site-available/
* On modifie les configuration des virtualhost pour le port 445 Virtualhost le ServerName, DocumentRoot, on active le SSL et on spécifie le chemin vers les clés précédemment générées
* On active le SSL via les commandes : `a2enmod ssl` et `a2ensite default-ssl`
* On vérifie que dans le fichier ports.conf se trouvant dans /ect/apache2/ on écoute bien sur les ports 80 et 443 ! 
* On redémarre le service apache via la commande suivante : `sudo service apache2 restart`


### Sécurisation des formulaires contre les injection XSS et SQLI

Il est important de modifié le fichier index.php pour que lorsque l'ont récupère les valeurs de champ de formulaire, deux vérifications de sécurité supplémentaire sont ajouter via ces deux fonctions.

`$connexion -> real_escape_string( htmlentities($_POST['jouet']) )`