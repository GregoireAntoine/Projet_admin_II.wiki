# Analyse
## Besoins techniques
Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web de la société. Le client demande aussi à ce que ces employés aient accès à leurs boite mail professionnel de n'importe où et par le biais de n'importe quel client mail. Afin de satisfaire le client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone woodytoys.domaineprojetadmin.ovh. Ce serveur devra être accessible depuis internet.

## Solutions Possibles
| Solutions possibles  | Prix | Sécurité | Serveur Récursif | Serveur Autoritaire | Popularité  | Documentation| DNSSEC|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- |
| Unbound | Gratuit  | DNSSEC | OUI | Partiel | Populaire mais recommandé pour des projets spéciaux |Riche| OUI|
| PowerDNS  | Gratuit  | DNSSEC | OUI | OUI |  Populaire| Moins riche | OUI|
| Bind9 | Gratuit  | DNSSEC | OUI | OUI | Le plus populaire| Riche | OUI|
|pdnsd| Gratuit | OUI | Partiel | Moyenne | Peu lisible |NON|
## Solution Retenue
Bind9 

* Technologie la plus utilisée dans le monde actuellement contrairement à PowerDNS.
* Gratuit.
* On dispose de d'un SOA ou d'un resolveur DNS.
* Stable.
* Mature.
* plus de documentation disponible que pour PowerDNS


## Chronologie de la configuration du DNS

1. Définition du schéma du réseaux ainsi que des adresses IPs de chaques machines présentes sur le réseaux
2. Installation de Bind
