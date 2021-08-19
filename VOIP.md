# Analyse
Il faut concevoir un plan d’adressage en téléphonie IP reprenant les besoins suivant :

* L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter. L’adresse de contact est contact@woodytoys.be. Les appels doivent aboutir sur le poste de la secrétaire.

* Les employés de l’entreprise doivent pouvoir communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux qui sont souvent en déplacement. Les communications identifiées sont les suivantes :

* Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements internes.
* La secrétaire : Elle dispose d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.
* Le service comptable : Réparti dans deux bureaux, il dispose d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un * numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.
* Les commerciaux : Réunis dans un même bureau, ils peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur. Ils disposent de smartphones avec lesquels ils peuvent téléphoner en déplacement.
* La direction : Un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint directement, les appels devant transiter préalablement par la secrétaire.
* Les employés doivent pouvoir disposer d’une boîte vocale. 

Pour la fusion des deux entreprises :

Les deux plans d’adressage doivent être fusionnés en minimisant les changements nécessaires
Les deux serveurs de téléphonie doivent être configurés pour que les deux sites puissent se contacter en utilisant le nouveau plan d’adressage interne. Enfin, de manière secondaire, il vous est demandé d’explorer des fonctionnalités supplémentaires, comme par exemple la visio-conférence ou l’utilisation de téléphones ou de passerelles SIP vers la téléphonie classique.

###  solutions possibles
* Elastix : logiciel de serveur de communications unifiées qui regroupe les fonctionnalités PBX IP, messagerie électronique, messagerie instantanée, télécopie et collaboration. Il possède une interface Web et comprend des fonctionnalités telles qu'un logiciel de centre d'appels avec numérotation prédictive.

* Asterisk : autocommutateur téléphonique privé libre et propriétaire pour systèmes GNU/Linux. Il permet, entre autres, la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente et les mises en garde d'appels, la distribution des appels.

Mumble : C'est un logiciel libre de voix sur IP (VoIP), dont le principal usage est la communication. Mumble fonctionne sur Windows, Mac OS X, GNU/Linux, iOS et Android. 

||Elastisk|Asterisk|Mumble|
| ------------- | ------------- | ------------- | ------------- |
|Prix|Payant|Gratuit|Gratuit|
| Taille|Ajustable|Ajustable|Petit|
|Documentation|peu de documentation satisfaisante |Très riche|Riche|
|Chiffrement|STRP,TLS|SRTP,TLS|TLS|
|System |Linux|MacOs, Linux, Solaris, BSD|M acOs, Linux, Windows, BSD|

### Solutions retenue
Asterisk
* Logiciel libre donc gratuit.
* L'un des logiciels de VOIP le plus utilisés au monde.
* Extensible par des scripts ou des modules en langage Perl, C, Python, PHP, et Ruby.
* Documentation très riche.
* Excellente stabilité.

### Eléments de configuration
Chaque groupe/departements est séparés et a donc des numéro différents. Comme prévu dans le cahier des charges, les commerciaux auront des smartphone et non des téléphone fixe.


|Position|Type|adresse|Boite vocale|
| ------------- | ------------- | ------------- | ------------- | 
|Directeur |fixe|200|20099|
|Secrétaire|softphone|201|20199|
|Hangar|fixe|400|40099|
|comptables|fixe|300|30099|
|comptable1|fixe|301|30199|
|comptable2|fixe|302|30299|
|comptableN|fixe|30N|30N99|
|commerciaux|portable|100|199|


### Etapes de configuration
 * Mettre à jour le systeme
 * installer l'image ´tiredofit/freepbx´
 * Modifier le fichier ´docker-compose.yml´
 

# Configuration
 Voici les fonctionnalités qui fonctionnent : 
 * appel d'un poste à un autre en interne 
la redirection d'appel de la secrétaire au directeur ne fonctionne pas car j'ai manqué de temps.
la boite voicemail ne fonctionne pas car j'ai manqué de temps.
les numéro pour smartphone ne fonctionne pas car j'ai manqué de temps.

# Documentation
 * Tout les utilisateurs sont repris dans l'interface de connection ´http://voip.woodytoys.domaineprojetadmin.ovh:81/´
 * Pour la configuration du server en lui même, il faut se référer au fichier ´docker-compose.yml´
### Plan d'adressage 

|Position|Type|adresse|Boite vocale|
| ------------- | ------------- | ------------- | ------------- | 
|Directeur |fixe|200|20099|
|Secrétaire|softphone|201|20199|
|Hangar|fixe|400|40099|
|comptables|fixe|300|30099|
|comptable1|fixe|301|30199|
|comptable2|fixe|302|30299|
|comptableN|fixe|30N|30N99|
|commerciaux|portable|100|199|
# Sécurité