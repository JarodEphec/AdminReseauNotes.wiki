# TrueNAS

TrueNAS est un logiciel OpenSource offrant des fonctionnalités NAS et SAN que nous utilisons dans nos laboratoires. Il permet de gérer sur un serveur physique l'accès aux disques durs. Il agrégera les disques en grappes RAID appelés pool qu'il découpera en volumes. Il rends les volumes disponibles au moyen de différent protocoles (CIFS, NFS, rsync, AFP, iSCSI). Dans notre cas on utilisera iSCSI.

// à développer

# iSCSI

iSCSI est un protocole de stockage en réseau qui permets de relier des stockages de données. C'est un protocole SAN permettant de représenter un ensemble de disque physiques distant comme étant un disque directement connecté à une machine. 

iSCSI fonctionne directement au-dessus de TCP pour permettre de communiquer des commandes SCSI (Small Computer System Interface), un standard de bus informatique, sur des réseaux LAN, WAN ou via internet. Il transporte des blocs de données entre un initiateur et une cible. Dans le cas de nos labos, les initiateurs sont nos ESX et la cible est la TrueNAS sur lesquels on a mis en place des LUNS. 

Pour configurer iSCSI dans TrueNAS on va paramètres plusieurs choses : 
- l'IP/port sur lequel TrueNAS écoute des requêtes entrantes
- l'accès en fonction : des id et IP des hôtes et des logins user/mot de passe
- le/les volumes utilisés

Ce paramètre se fait au moyens de plusieurs objets : 
- **pool** : ensemble des disques physiques agrégés
- **plusieurs volumes** : découpages d'un pool
- **Portal** : l'IP et le port d'écoute
- **Initiator Group** : défini les hôtes autorisés en fonction des IP et id (IQN)
- **Authorized Access** : définit une authentification CHAP 
- **Target** : fait le lien entre le Portal, l'Initiation Group et l'Authorized Access
- **Extent** : indique quel volume utiliser et quel paramètres y sont associés
- **Associated Target** : lie un Target et un Extent, attribue au groupement un LUN id.




https://moodle.ephec.be/pluginfile.php/458088/mod_resource/content/0/vCenter%20clusters%20et%20iSCSi.pdf
https://fr.wikipedia.org/w/index.php?title=TrueNas&oldid=187517015

https://www.lemagit.fr/definition/iSCSI
https://fr.wikipedia.org/w/index.php?title=ISCSI&oldid=173954908
https://fr.wikipedia.org/w/index.php?title=Small_Computer_System_Interface&oldid=195734580
