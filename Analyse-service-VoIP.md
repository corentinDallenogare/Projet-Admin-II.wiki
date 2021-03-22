# Besoins techniques

L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter et les appels doivent aboutir sur le poste de la secrétaire. Le client a besoin que ses ouvriers aient un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements
internes. La secrétaire doit disposer d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.  Le service comptable réparti dans deux bureaux doit disposer d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur. Les commerciaux réunis dans un même bureau doivent pouvoir joindre l’extérieur et tout le monde en interne à l’exception du directeur et disposent de smartphones avec lesquels ils peuvent téléphoner en déplacement. La direction doit avoir un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint
directement, les appels devant transiter préalablement par la secrétaire. Les employés doivent pouvoir disposer d’une boîte vocale. L’entreprise est en outre engagée dans le rachat d’une entreprise concurrente donc les deux plans d’adressage doivent être fusionnés et les deux serveurs de téléphonie doivent être configurés pour que les deux sites puissent se contacter en utilisant le nouveau plan d’adressage interne.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles

1. Asterisk:

Asterisk est un autocommutateur téléphonique privé open source pour systèmes UNIX. Il est l'étalon-or des VoIP et dispose d'énormément de fonctionnalités très utiles en entreprise.

2. 3CX:

3CX est un PBX IP à normes ouvertes basé sur logiciel qui offre des communications unifiées complètes, prêtes à l'emploi. Il peut être exécuté sur Windows, Linux et smartphones.

3. Elastix:

Elastix est basé sur la plate-forme Asterisk et propose un logiciel de serveur de communications unifiées open source comprenant un PBX IP, une messagerie électronique, une messagerie instantanée, une télécopie et même des fonctionnalités de collaboration.

4. FreeBPX:

FreePBX est une application Web basée sur Asterisk. Ce qui différencie FreePBX, c'est qu'il simplifie la configuration d'Asterisk avec des fonctionnalités préprogrammées. L'interface conviviale facilite la modification du système et offre plus ou moins un PBX entièrement fonctionnel prêt à l'emploi.

`<div class="table-wrap  reveal_indicator-right"><div class="table-scrollwrap"><table style="height: 302px;" width="316">
<tbody>
<tr>
<td></td>
<td>Asterisk</td>
<td>Elastix</td>
<td>FreePBX</td>
<td>3CX</td>
</tr>
<tr>
<td>Free To Use</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Web-based GUI/Config</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Video Support</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>IM/Chat</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Presence</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Auto Attendant/IVR</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Integration Support</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Mobile Apps</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</tbody>
</table></div><div class="table-scroll_indicator direction-right"></div><div class="table-scroll_indicator direction-left"></div></div>`


## Choix, description justification de la solution

Après avoir parcouru les solutions VoIP les plus classiques, nous avons choisi d'utiliser Asterisk car c'est la plate-forme de téléphonie open source la plus répendue et permet une liste massive de fonctionnalités qui ne fait qu'augmenter avec le temps. Asterisk fournit à la fois des fonctionnalités PBX classiques et des fonctionnalités avancées telles que l'enregistrement des appels, le transfert des appels, la surveillance des appels, la mise en attente des appels, le blocage de l'identité des appelants, des listes noires, l'authentification et des ponts de conférence. Les autres fonctionnalités offertes par Asterisk incluent une messagerie SMS, la liaison, le transcodage, la conversion de synthèse vocale, un serveur vocal interactif, la logique d'extension flexible et la recherche sur haut-parleur. Asterisk permet notamment de faire des passerelles VoIP, des systèmes téléphoniques, des serveurs de messagerie vocale, des ponts de conférence et des serveurs SVI. Donc après analyse de cette plate-forme, tout ce qui est demandé par le client au niveau du VoIP est faisable avec Asterisk.



Sources : https://open-source-guide.com/Solutions/Infrastructure/Voip-telephonie/Asterisk
https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/
https://fr.wikipedia.org/wiki/Asterisk_(logiciel)
https://www.voip-info.org/asterisk-alternatives/
https://alternativeto.net/software/3cxphone/about/
