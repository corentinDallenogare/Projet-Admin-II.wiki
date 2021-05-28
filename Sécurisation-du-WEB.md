# Identification des risques :  

Pour établir les risques possible d'un site web j'ai trouvé le [TOP 10 OWASP](https://owasp.org/www-project-top-ten/)(Open Web Application Security Projet) qui reprend les failles les plus connues pour un site web. Sorti en 2017 il est toujours d'application même si le [TOP10 de 2021](https://www.owasptopten.org/thedata) est en cours d'élaboration.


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
<th>Solution</th>
<th>Faille</th>
<th>Explications</th>
</tr>
</thead>
<tbody>
<tr>
<td>Surveillance des logs et maintenance du serveur</td>
<td>A9, A10</td>
<td>Tenir à jour son serveur est le meilleur moyen de prévenir des fails et de minimiser les risques</td>
</tr>
<tr>
<td>ESAPI</td>
<td>A1, A2, A4, A7</td>
<td>API développée par OWASP permettant aux développeurs de tester la sécurité de leurs codes en protégeant par exemple les formulaires des injections</td>
</tr>
<tr>
<td>ModSecurity</td>
<td>La plupart des fails du top 10 OWASP</td>
<td>Est un WAF ( Web Application Firewall) qui permet de protéger un serveur Apache/Ngnix de nombreuses attaques reprises dans le top 10 OWASP</td>
</tr>
<tr>
<td>Fail2Ban</td>
<td>A2, A6</td>
<td>Fail2Ban permet de d'analyser les logs et en cas de flood de bloquer une adresse IP. Il protège donc des attaques de type force brut</td>
</tr>
<tr>
<td>Certbot</td>
<td>A2, A3, A6, A8</td>
<td>Certbot est une entité de certification qui permet de chiffré les communications au seins du serveur afin de protéger les données sensibles</td>
</tr>
<tr>
<td>Anti DDOS</td>
<td>A4, A8, A9</td>
<td>Notre VPS est hébergé chez OVH qui propose par défaut une protection anti DDOS</td>
</tr>
<tr>
<td>Protection des ports</td>
<td>A6 mais engendrer un accès vers d'autres failles</td>
<td>Il faut faire attention à ne pas exposer des ports sensibles car l'exploitation de ports non sécurisés peut entrainer une faille et ouvrir une porte au pirate vers un accès administrateur par exemple</td>
</tr>
<tr>
<td>Sauvegarde de backups</td>
<td>Toutes les failles</td>
<td>Faire des backups est le meilleur moyen d'assurer une intégrité des données en cas de problèmes</td>
</tr>
<tr>
<td>Verification des droits des utilisateurs</td>
<td>A5</td>
<td>Il faut faire attention à ne pas accorder des droits trop puissants aux utilisateurs afin que ceux-ci ne les utilisent pas de manière malveillante</td>
</tr>
<tr>
<td>UFW</td>
<td>A6</td>
<td>Uncomplicated Firewall est un firewall permettant notamment de protéger les ports des serveurs</td>
</tr>
</tbody>
</table>


> Pare-feu UFW : 
C'est un pare-feu simple visant à bloquer l'accès aux ports soit de l'extérieur soit de l'intérieur. Ici on bloque certains port du serveur pour qu'ils ne soient pas accessible de l'extérieur.
Faille résolue : n°6





