# Analyse
## Besoins Techniques
L'entreprise WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), une pour la secrétaire(contact@woodytoys.be) et une redirigée vers les commerciaux(b2b@woodytoys.be). Cette adresse mail sera accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise.

il faut donc : 
* POP ou IMAP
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

## Etapes de configuration
1. Installer Postfix
2. Configurer le serveur
3. Créer les mails pour chaque personne.

# Configuration

# Documentation

# Sécurité

