# Analyse
## Besoins Techniques
L'entreprise WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), une pour la secrétaire(contact@woodytoys.be) et une redirigée vers les commerciaux(b2b@woodytoys.be). Cette adresse mail sera accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise.

il faut donc : 
* du POP ou de L'IMAP
* un server SMTP
* Configurer le SOA externe 

## Solutions possibles 
 
Postfix : un serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.

Sendmail : un serveur de messagerie électronique dont le code source est ouvert. Il se charge de la livraison et de l'envoi de courriers électroniques.

Apache James : alias Java Apache Mail Enterprise Server ou une variante de celui-ci, est un agent de transfert de messagerie SMTP et POP3 open source et un serveur de nouvelles NNTP écrit entièrement en Java.

|  | Postfix | Sendmail | Apache James|
| ------------- | ------------- |------------- |------------- |
|  Avantages| Orientation sécurité, Facile à configurer, Vitesse de mise en file d'attente élevée  | Portabilité, Flexibilité, Configurabilité | Peu tout faire| Support technique en ligne, Gratuit au début  |
| Inconvénients  | Personnalisation presque impossible de par sa complexité | Peu de sécurité, est sur le point de mourir |Payant si on veut allez plus loin|
| Documentation | Excellente| Bonne et complète| Excellente|
## solutions choisies 

Postfix : 
 * Documentation accessible 
 * Grande sécurité
 * logiciel libre 
 * supporte ipv6 dans sa dernière version
 * Peut faire pop/IMAP avec dovecot 

## Etapes de configuration
1. Charger et installer l'image docker `mailserver/docker-mailserver:edge`
2. Mettre à jour le fichier docker-compose.yml
3. mettre à jour le fichier db.woodytoys.domaineprojetadmin.ovh

# Configuration
Les fonctionnalités fonctionnelles : 
* Les fonctionnalités de base sont installés avec l'image docker.
* Mise en place des adresses : `contact@woodytoys.domaineprojetadmin.ovh`,`b2b@woodytoys.domaineprojetadmin.ovh` et `admin@woodytoys.domaineprojetadmin.ovh`

# Documentation
 /  
└── mail  
       ├── mailserver.env
Dans le fichier mailserver.env, nous trouvons tous ce qu'il faut afin de paramétrer au mieux notre serveur mail. De plus, au vu de la quantité importante de commentaire dans ce fichier il est aisé de comprendre comment celui-ci fonctionne.

### Procédure pour mettre à jour le(s) logiciel(s) serveur
` sudo apt-get update`
### Procédure en cas d'ajout d'un nouvel utilisateur
`./setup.sh email add <EMAIL ADDRESS> [<PASSWORD>]`
### Procédure en cas de départ d'un employé
`./setup.sh email del [ OPTIONS... ] <EMAIL ADDRESS> [ <EMAIL ADDRESS>... ]` 
### Procédure en cas d'ajout d'une nouvelle page web
None

## Troubleshooting
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 
* Regarder en console l'erreur donné. 
* Vérifier le port pour le courrier entrant et sortant
* Vérifier la méthode de chiffrement (STARTTLS) pour le courrier entrant et sortant
* Vérifier que vous êtes bien en IMAP
* Sinon allez vérifier dans la configuration global dans le fichier : `mail/mailserver.env`

### Erreur fréquentes
Tape de la mauvaise commande lorsque je veux rajouter un utilisateur.
Je ne suis pas dans le répertoire du projet sur le vps.
Les courriers reçu de ces adresses se trouvent dans les spams

# Sécurité

