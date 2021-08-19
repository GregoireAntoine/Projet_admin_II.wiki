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
 [Maintenance DNS](https://github.com/GregoireAntoine/Projet_admin_II/wiki/PROTOTYPE)

[Maintenance mail](https://github.com/GregoireAntoine/Projet_admin_II/wiki/MAIL#configuration)

[Maintenance VoIP](https://github.com/GregoireAntoine/Projet_admin_II/wiki/VOIP#configuration)

[Maintenance Web](https://github.com/GregoireAntoine/Projet_admin_II/wiki/WEB#documentation)

## Guide de déploiement



# Sécurité