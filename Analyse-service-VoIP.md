# Besoins techniques

L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter et les appels doivent aboutir sur le poste de la secrétaire. Le client a besoin que ses ouvriers aient un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements
internes. La secrétaire doit disposer d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.  Le service comptable réparti dans deux bureaux doit disposer d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur. Les commerciaux réunis dans un même bureau doivent pouvoir joindre l’extérieur et tout le monde en interne à l’exception du directeur et disposent de smartphones avec lesquels ils peuvent téléphoner en déplacement. La direction doit avoir un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint
directement, les appels devant transiter préalablement par la secrétaire. Les employés doivent pouvoir disposer d’une boîte vocale. L’entreprise est en outre engagée dans le rachat d’une entreprise concurrente donc les deux plans d’adressage doivent être fusionnés et les deux serveurs de téléphonie doivent être configurés pour que les deux sites puissent se contacter en utilisant le nouveau plan d’adressage interne.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles

1. Asterisk:

Asterisk est un autocommutateur téléphonique privé open source pour systèmes UNIX. Il est la solution VoIP la plus courante en entreprise et est utilisé depuis 1999. Il permet, entre autres, la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente, les mises en garde d'appels et la distribution des appels.

2. 3CX:

3CX est un PBX IP à normes ouvertes basé sur logiciel qui offre des communications unifiées complètes, prêtes à l'emploi. Il peut être exécuté sur Windows, Linux et smartphones.

3. SIP Foundry:



4. OpenBPX:


5. Elastix:


6. FreeSwitch:


7. FreeBPX:


8. PBXInAFlash:


9. OpenSIPs:


10. Kamailio:

`<div class="table-wrap  reveal_indicator-right"><div class="table-scrollwrap"><table style="height: 302px;" width="316">
<tbody>
<tr>
<td></td>
<td>Asterisk</td>
<td>SIP Foundry</td>
<td>Elastix</td>
<td>FreeSWITCH</td>
<td>OpenPBX</td>
<td>PBXInAFlash</td>
<td>FreePBX</td>
<td>OpenSIPs</td>
<td>Kamailio</td>
<td>3CX</td>
</tr>
<tr>
<td>Free To Use</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes (Advanced available for purchase)</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Web-based GUI/Config</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No (Third-party add-ons)</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No (Third-party add-ons)</td>
<td>Yes</td>
</tr>
<tr>
<td>Video Support</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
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
<td>No</td>
<td>Yes</td>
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
<td>No</td>
<td>No</td>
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
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
</tr>
<tr>
<td>Integration Support</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Mobile Apps</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
</tr>
<tr>
<td>WebRTC Support</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</tbody>
</table></div><div class="table-scroll_indicator direction-right"></div><div class="table-scroll_indicator direction-left"></div></div>`


## Choix, description justification de la solution



Sources : https://open-source-guide.com/Solutions/Infrastructure/Voip-telephonie/Asterisk
https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/
https://fr.wikipedia.org/wiki/Asterisk_(logiciel)
https://www.voip-info.org/asterisk-alternatives/
https://alternativeto.net/software/3cxphone/about/
