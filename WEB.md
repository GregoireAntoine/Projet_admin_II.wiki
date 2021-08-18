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


# Configuration 

* le fichier woodytoys.domaoneprojetadmin.conf contient la configuration virtualhost du chaque site html.
* le fichier b2b.woodytoys.domaoneprojetadmin.conf contient la configuration virtualhost du chaque site php.
* le fichier default-ssl.conf contient la configuration de Apache.
* le fichier index.html contient le html du site www.
* le fichier index.php contient le html et le php du site b2b.
* La base de donnée est configuré dans l'intranet.
