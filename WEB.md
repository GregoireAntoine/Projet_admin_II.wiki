# Analyse


La société Woodytoys souhaite avoir un site vitrine sur l'adresse www.woodytoys.be visitable par tout le monde. Mais aussi un site connecté avec une base de donnée pour ces clients. Celui-ci sera accessible sur l'adresse b2b.woodytoys.be.

### Pour réussir à mettre en place tout cela il nous faut : 
* Un logiciel pouvant gérer une base de donnée.
* Un logiciel permettant de contenir deux sites web.
* un serveur connecté à internet, et accessible depuis internet.
* que l'adresse des sites web soit connus des DNS.

## Solutions possibles
Nginx ou Apache2

Apache2 : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde. Le nom officiel est Serveur Apache HTTP et il est maintenu et développé par Apache Software Foundation.

Nginx : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse écrit par Igor Sysoev, dont le développement a débuté en 2002 pour les besoins d'un site russe à très fort trafic.

|| Apache2 | Nginx |
| ------------- | ------------- | ------------- |
|System supporté | TOUS | Windows, macos, Linux|
|Popularité | Popularité++, considéré comme la solutions de base| Popularité++, considéré comme la solutions standard en devenir|
|Prix | Gratuit |Gratuit|
|Documentation| Très complète | Complète |
|Configuration| Facile à configurer même en profondeur | Simple au début mais plus complexe pour les modules|
|Authentification accès base| OUI | OUI |
|SSL/TLS| OUI | OUI |

## Choix : Apache2
* Le plus utilisé au monde.
* Stable.
* Gratuit et facile à installer
* Facilité de pousser son utilisation 



## Configuration


### installer apache2

Image docker : `FROM httpd:2.4`

Commande : `sudo apt-get install apache2`

### Configuration Apache2 : 

### Commande lancement : 

* Démmarer : `sudo systemctl start apache2`
* Arrêter : `sudo systemctl stop apache2`
* Recharger : `sudo service apache2 reload`
* Mise à jour : `sudo apt-get update && sudo apt-get upgrade && sudo apt install apache2`

# Configuration 

* le fichier woodytoys.domaoneprojetadmin.conf contient la configuration virtualhost du chaque site html.
* le fichier b2b.woodytoys.domaoneprojetadmin.conf contient la configuration virtualhost du chaque site php.
* le fichier default-ssl.conf contient la configuration de Apache.
* le fichier index.html contient le html du site www.
* le fichier index.php contient le html et le php du site b2b.
* La base de donnée est configuré dans l'intranet.

# Documentation 
## maintenance
### Procédure pour mettre à jour les logiciel serveurs
  * update le system ´sudo apt update´

 * update apache2 ´sudo add-apt-repository ppa:ondrej/apache2´

  *relancer apache ´sudo systemctl restart apache2´

### Procédure d'ajout d'une nouvelle page web
 1. La rajouter dans le fichier www
 2. La renseigner dans les fichiers internal/named.conf.options (et) public/named.conf.options
 3.  allez dans web/conf\site-available et y créer un fichier ´domaine_de_la_pageweb.conf´ et y renseigner les bonnes informations de VirtualHost
## Organisation

### Organisations des configurations
* Le fichier de configuration est /usr/local/apache2/conf/httpd.conf 
* Les fichier des sites se trouvent dans /usr/local/apache2/htdocs/
### Modification service 
 * Une fois dans le fichier désiré, il faut supprimer/ajouter/modifier le VirtualHost de votre site en bas du fichier. Et ajouter/modifier/supprimer des fichier de votre site dans le répertoire de votre site.

### Trouver une erreur
Logs : `/usr/local/apache2/error/error.log`
Pour voir les logs en direct : `tail -f /usr/local/apache2/error/error.log`

### Erreur fréquente
* Mauvaise configuration des fichiers .conf. La solutions était donc de reparcourir ces fichiers calmement afin de vérifier que toutes les informations reprisent étaient correctes.

# Sécurité 
L'entreprise WoodyToys dispose de plusieurs sites web :

Un site de vente en ligne réservé aux revendeurs B2B ainsi que d'un site public www .
Un site sur le réseau interne de l'entreprise pour gérer la gestion des contacts clients, des commandes,etc.
Deux sites sont dans la DMZ ( www et b2b ) et donc accessibles via internet et un sur le réseau interne de l'entreprise. La base de données devras être accessible du réseau interne vers le site de vente externe B2B.

## Identification des risques

### Communications db -> serveur

Lors des requêtes entre le serveur web pour la page b2b et la db, les informations peuvent être espionnés par des personnes malveillantes. Ou bien même intercepté et modifier. 

Pour palier à ce problème il faut utiliser des certificat SSL/TLS.

### Ddos

Ce type d'attaque fonctionne sur le principe de saturation de la capacité du serveur à gérer les requêtes et donc bloquer son fonctionnement. Si cela venait à se produire ce produire, c'est l'entreprise entière qui serait paralysée. 

Pour palier à se problème, il faut installer un par feu entre la dmz et le réseau interne où se trouve la base de donnée.

### Vol et modifications informations
La base de donnée contient un ensemble d'informations qui ne doivent pas être modifiées par qui conque le désir. 

Pour éviter cela, il faut sécuriser l'accès à cette base de données par des mot de passe et des users spécifiques, classés les données des moins sensibles au plus sensible et enregistrer toute modification


## En  règle  général 

Il faut : 
* Mettre à jour ces logiciel.
* Effectuer des sauvegardes de façon régulière.

## Mise en place de la sécurité