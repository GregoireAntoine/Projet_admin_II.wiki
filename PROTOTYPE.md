# Analyse
Tous les services se trouvent sur mon vps étant donné que j'étais seul pour faire ce projet.

J'ai décidé de séparer la dmz du réseau interne car ils n'ont pas besoin de la même sécurité. De plus ils sont composé de choses différentes. La DMZ, qui contient le serveur web externe, le SOA externe, le VOIP et le mail, doit être accessible depuis l'extérieur du réseau de l'entreprise
 La zone interne est inaccessible de l'extérieur et doit se protéger que des attaques interne au réseau car elle contient entre autre la bdd contenant toutes les données nécéssaire au bon fonctionnement de la société. 

## Subnet  
### réseau interne 
soa
resolveur
serveurweb
bdd

### réseau externe (DMZ)
VoIP
WebServer
SMTP
SOA

# Configuration
# Documentation
# Sécurité