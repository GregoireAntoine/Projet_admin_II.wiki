# Analyse
## Besoins techniques
Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web de la société. Le client demande aussi à ce que ces employés aient accès à leurs boite mail professionnel de n'importe où et par le biais de n'importe quel client mail. Afin de satisfaire le client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone woodytoys.domaineprojetadmin.ovh. Ce serveur devra être accessible depuis internet.

## Solutions Possibles
| Solutions possibles  | Prix | DNSSEC | Serveur Récursif | Serveur Autoritaire | Popularité  | Documentation| 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Unbound | Gratuit  | OUI | OUI | Partiel | Populaire mais recommandé pour des projets spéciaux |Riche| 
| PowerDNS  | Gratuit  | OUI | OUI | OUI |  Populaire| Moins riche | 
| Bind9 | Gratuit  | OUI | OUI | OUI | Le plus populaire| Riche | 
|pdnsd| Gratuit |NON| OUI | Partiel | Moyenne | Peu lisible |
## Solution Retenue
Bind9 

* Technologie la plus utilisée dans le monde actuellement contrairement à PowerDNS.
* Gratuit.
* On dispose de d'un SOA ou d'un resolveur DNS.
* Libre.
* Stable.
* Mature.
* plus de documentation disponible que pour PowerDNS
* fournit différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.

## Chronologie de la configuration du DNS

1. Définition du schéma du réseaux ainsi que des adresses IPs de chaques machines présentes sur le réseaux
2. Installation de Bind9
3. Mise en place des délégations ovh
4. Modifier les fichiers de configuration afin qu'il écoute sur la bonne interface
5. Créer un fichier de zone 

# Configuration
La configuration du serveur DNS est divisé en 3 dossiers :

Internal, public et resolveur.

### Dans le dossiers Internal : 
* dossier `zones` contenant le fichier `db.woodytoys.internal` 

* `named.conf ` : Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone.

* `named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones. la zone que ce fichier traite à l'heure actuelle est "woodytoys.internal". `


* `named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes

### Dans le dossier public : 
* dossier `zones` contenant le fichier `db.woodytoys.domaineprojetadmin.ovh` fichier de zone contenant tous les enregistrements nécessaires pour le domaine "woodytoys.domaineprojetadmin.ovh".
* `named.conf ` : Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone.

* `named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones. la zone que ce fichier traite à l'heure actuelle est "woodytoys.domaineprojetadmin.ovh". `


* `named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes

### Dans le dossier resolver :

* `named.conf ` : Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone.

* `named.conf.default` : un fichier contenant les zones par défaut forward, reverse, et broadcast. 

* `named.conf ` : Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone.

* `named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones. la zone que ce fichier traite à l'heure actuelle est "woodytoys.internal". `

* `named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes


# Documentation
### Organisations des configurations
Les configurations du DNS se trouvent dans le répertoire /etc/bind/ Dont voici la liste des fichiers : 

projet_admin_ii/

    | _ dns/
	| _ internal /
                | _ zones/
                       | _ db.woodytoys.internal
                | _ named.conf
                | _ named.conf.local
                | _ named.conf.options
        | _ public /
                | _ zones/
                       | _ db.woodytoys.domaineprojetadmin.ovh
                | _ named.conf
                | _ named.conf.local
                | _ named.conf.options
        
        | _ resolver /
                | _ named.conf
                | _ named.conf.default_zones
                | _ named.conf.local
                | _ named.conf.options

### Explication fichiers
* `internal/zones/db.woodytoys.internal` : c'est le fichier de zone du SOA interne.
* `internal/named.conf` : reprends les fichiers `internal/named.conf.local` et  `internal/named.conf.options`
* `internal/named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.
* `internal/named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS.


***


* `public/zones/db.woodytoys.internal` : c'est le fichier de zone du SOA externe.
* `public/named.conf` : reprends les fichiers `public/named.conf.local` et  `public/named.conf.options`
* `public/named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.
* `public/named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS.


***


* `resolver/named.conf.default_zones` : c'est le fichier de zone du SOA interne.
* `resolver/named.conf` : reprends les fichiers `internal/named.conf.local` et  `internal/named.conf.options`
* `resolver/named.conf.local` : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.
* `resolver/named.conf.options` : Ce fichier contient l'ensemble des options de configuration du serveur DNS.

## Maintenance
### Procédure pour mettre à jour le(s) logiciel(s) serveur
`systemctl stop named
apt update
apt-get install --only-upgrade bind9
systemctl start named`

### Procédure en cas d'ajout d'un nouvel utilisateur
None
### Procédure en cas de départ d'un employé
None
### Procédure en cas d'ajout d'une nouvelle page web
* Se rendre dans le fichier `dns/internal/zones/db.woodytoys.internal` et y rajouter le nom du fichier dans lequel il se trouve ainsi que sont adresse ip

## Troubleshooting
### Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :
* Installer l'outils dnsutils :  `apt install dnsutils`
* Entrer la commande : `dig [domaine]` si il y a n'a pas de réponse c'est que le nom rentrer n'est pas resolvable. Il faut donc vous rendre dans le fichier `db.woodtoys.internal` si c'est dans un nom interne sinon dans `db.woodytoys.domaineprojetadmin.ovh`

### Erreurs fréquentes 
* oubli du point après les noms dans les fichiers db. ...
* Mauvaise adresse ip renseignée dans les fichiers db. ...


# Sécurité

Mettre en place dnssec dans les fichiers `named.conf.options` contenus dans les dossiers public, internal et zones
