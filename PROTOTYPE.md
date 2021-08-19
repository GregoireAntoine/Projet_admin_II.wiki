# Analyse
Tous les services se trouvent sur mon vps étant donné que j'étais seul pour faire ce projet.

J'ai décidé de séparer la dmz du réseau interne car ils n'ont pas besoin de la même sécurité. De plus ils sont composé de choses différentes. La DMZ, qui contient le serveur web externe, le SOA externe, le VOIP et le mail, doit être accessible depuis l'extérieur du réseau de l'entreprise.
 La zone interne est inaccessible de l'extérieur et doit se protéger des attaques internes au réseau car elle contient entre autre la bdd contenant toutes les données nécessaire au bon fonctionnement de la société. 
  
### réseau interne 
dns : ´172.18.1.3´
resolveur : ´172.18.1.5´
serveurweb : ´172.18.1.2´
bdd : ´172.18.1.4´

### réseau externe (DMZ)
VoIP : ´172.18.3.3 81:80´
WebServer : ´172.18.3.4 80:80´
SMTP : ´172.18.3.5 25:25 143:143´
SOA : ´172.18.3.2 53:53´

# Configuration
## Conventions et bonnes pratiques pour le repository
[ Conventions et bonnes pratiques](https://github.com/GregoireAntoine/Projet_admin_II/wiki/Bonnes-pratiques)

### Etat d'avancement
* Le service mail est fonctionnel. 
* Le service web est fonctionnel.
* Le service DNS est fonctionnel.
* Le service VoIP est prêt mais n'a pas encore d'utilisateur rajouter.

### Organisation du travail

Je doit tout faire pour le jeudi 19 Aout 10h.

 # Documentation
## Maintenance du VPS
###  Architecture des fichiers 
projet_admin_ii/
	| _ config/
                | _ check-for-changes.sh.lock
                | _ dovecot-quotas.cf
	        | _ postfix-accounts.cf
                | _ postfix-aliases.cf

        | _ database/
                | _ db-internal.sql
                      
        | _ dns/
                | _ internal/
                       | _ zones/
                             | _ db.woodytoys.internal
                       | _ named.conf
                       | _ named.conf.local
                       | _ named.conf.options
                | _ public/
                       | _ zones/
                             | _ db.woodytoys.domaineprojetadmin.ovh
                       | _ named.conf
                       | _ named.conf.local
                       | _ named.conf.options
                | _ resolver/
                       | _ named.conf
                       | _ named.conf.default_zones
                       | _ named.conf.local
                       | _ named.conf.options
        | _ mail/
                | _ mailserver.env
        | _ voip/
        | _ web/
                | _ conf\sites-available/
                       | _ 000-default.conf
                       | _ b2b.woodytoys.domaineprojetadmin.ovh.conf
                       | _ default-ssl.conf
                       | _ woodytoys.domaineprojetadmin.ovh.conf
                | _ www/
                       | _ b2b/
                               | _ index.php
                       | _ index.html
                | _ dockerfile
        | _ docker-compose.yml

                       
### Nouveau utilisateurs
´sudo adduser utilistauer sudo´

### Mise à jour 
´apt-get update
´

 [Maintenance DNS](https://github.com/GregoireAntoine/Projet_admin_II/wiki/PROTOTYPE)

[Maintenance mail](https://github.com/GregoireAntoine/Projet_admin_II/wiki/MAIL#configuration)

[Maintenance VoIP](https://github.com/GregoireAntoine/Projet_admin_II/wiki/VOIP#configuration)

[Maintenance Web](https://github.com/GregoireAntoine/Projet_admin_II/wiki/WEB#documentation)

## Guide de déploiement

### Installer docker-compose
´sudo curl -L "https://github.com/docker/compose/releases/download/1.29.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose´

### gestion des droits
´sudo chmod +x /usr/local/bin/docker-compose
sudo chmod750 /var/run/docker.sock´

### ajout utilisateur 
´sudo usermod -aG docker monUtilisateur´

### fichier docker compose exemple
´
version: "3.9"
services:
  dns-dmz:
    image: "internetsystemsconsortium/bind9:9.16"
    hostname: "dns"
    domainname: "woodytoys.domaineprojetadmin.ovh"
    volumes: 
      - "./dns/public/named.conf:/etc/bind/named.conf"
      - "./dns/public/zones/:/etc/bind/zones/"
      - "./dns/public/named.conf.local:/etc/bind/named.conf.local"
      - "./dns/public/named.conf.options:/etc/bind/named.conf.options"
    ports: 
      - "53:53"
      - "53:53/udp"
    networks: 
      dmz: 
        ipv4_address: "172.18.3.2"
 ...
´

/!\ L'indentation dans se fichier est très importante /!\
## utilisation fichier docker-compose
* Avec la commande cd , rendez vous dans le dossier de votre fichier
* Effectuez la commande "docker-compose up -d" afin de lancer la lecture du fichier

Grâce à la commande ´docker ps -a´ vous pouvez voir les processus docker en marche.

Pour voir les images utilisées taper ´docker images´

## transfert de fichier
J'ai décidé d'éditer mes fichiers sur un IDE dans ma machine. De les mettre sur git et ensuite de les récupérer sur ma machine distante

1. installer git ´sudo apt-get install git´

1.2 donner l'accès  ´sudo git config --global user.email "hernantaa@gmail.com"´

1.3 renseigner la repository et la cloner ´ sudo git clone https://github.com/hernantaa/git-tutorial.git´

1.4 en cas de modification sur le repository effectuer un ´git pull´ suivis d'un ´docker-compose up -d´ pour relancer avec les nouveaux paramètres.

2. Commit et push sur mon repository depuis mon pc



# Sécurité

## Les différents risques : 
### Brut force
* L'attaque par force brute est une méthode utilisée en cryptanalyse pour trouver un mot de passe ou une clé. Il s'agit de tester, une à une, toutes les combinaisons possibles. Cette méthode est en général considérée comme la plus simple concevable.

* défence : mot de passe robuste sans mots commun avec des caractères spéciaux.
           Si possible utiliser une authentification par clé
### Usurpation d'identité (ou spoofing) 
* cyberattaque qui se produit lorsqu'un escroc fait semblant d'être une source de confiance pour accéder à des données ou des informations importantes.

* défence : désactiver authentification grâce au mot de passe et utiliser une connexion SSH. 

### Attaque Ddos 
* Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

* défence : mettre un pare-feux qui contiendra l'attaque.


De manière générale il faut aussi veiller à grader tous ces logiciel ainsi que son matériel à jour.

## Contre-mesure 
* Eviter d'utiliser root qui est une cible de choix car il a accès à tout 
* Utiliser une connexion SSH entre l'utilisateur et le vps
* Consulter régulièrement les logs qui vont permettre de savoir si il y a eu des attaques et de quelles types sont ces attaques
* Mettre en place un fail2ban celui-ci permet d'interdire l'accès à une ip qui aurait tenter des choses frauduleuses durant un temps défini et configurable.