# 1. vMotion

# 2. HA : High Availability

# 3. DRS : Distributed Ressource Scheduler

# 4. SAN (Storage Area Network)

Un SAN est un réseau spécialisé dans la mise en relation de ressources de stockage et des serveurs. Contrairement aux NAS les machines ont un accès bas niveau aux ressources leur faisant croire que le stockage est directement attaché en local. Un SAN permets à plusieurs serveurs de partager le même espace de stockage.

En général une machine directement connectés aux disques physiques gère les grappes RAID et partage celles-ci sur le réseau sous forme de LUN (Logical Unit Number).

# 5. TrueNAS

TrueNAS est un logiciel OpenSource offrant des fonctionnalités NAS et SAN que nous utilisons dans nos laboratoires. Il permet de gérer sur un serveur physique l'accès aux disques durs. Il agrégera les disques en grappes RAID appelés pool qu'il découpera en volumes. Il rends les volumes disponibles au moyen de différent protocoles (CIFS, NFS, rsync, AFP, iSCSI). Dans nos labos nous utiliserons iSCSI.

// à développer

# 6. iSCSI

iSCSI est un protocole de stockage en réseau qui permets de relier des stockages de données. C'est un protocole SAN permettant de représenter un ensemble de disque physiques distant comme étant un disque directement connecté à une machine. 

iSCSI fonctionne directement au-dessus de TCP pour permettre de communiquer des commandes SCSI (Small Computer System Interface), un standard de bus informatique, sur des réseaux LAN, WAN ou via internet. Il transporte des blocs de données entre un initiateur et une cible. Dans le cas de nos labos, les initiateurs sont nos ESX et la cible est la TrueNAS sur lesquels on a mis en place des LUNs. 

## Paramétrer une communication iSCSI dans TrueNAS

Pour configurer iSCSI dans TrueNAS on va paramètres plusieurs choses : 
- l'IP/port sur lequel TrueNAS écoute des requêtes entrantes
- l'accès en fonction : des id et IP des hôtes et des logins user/mot de passe
- le/les volumes utilisés

Ce paramètre se fait au moyens de plusieurs objets : 
- **pool** : ensemble des disques physiques agrégés
- **plusieurs volumes** : découpages d'un pool
- **Portal** : l'IP et le port d'écoute
- **Initiator Group** : défini les hôtes autorisés en fonction des IP et ID (IQN)
- **Authorized Access** : définit une authentification CHAP 
- **Target** : fait le lien entre le Portal, l'Initiation Group et l'Authorized Access
- **Extent** : indique quel volume utiliser et quel paramètres y sont associés
- **Associated Target** : lie un Target et un Extent, attribue au groupement un LUN ID.

### CHAP

/// expliquer

## Pendant le Labo

Pendant le [labo 3](https://moodle.ephec.be/pluginfile.php/458088/mod_resource/content/0/vCenter%20clusters%20et%20iSCSi.pdf) nous avons créé et paramètré un LUN et l'avons attaché à nos deux ESX. Lors de la création nous avons paramètré les différents objets. Nous avons créé un nouveau volume (Zvol) dans un pool "SAN Students" (point 2). Nous avons paramètré une authentification CHAP et l'avons lié avec un Portal et un Initiator Group déjà présent en un Target (point 3 et 4). Nous avons créé un Extent et l'avons lié à un Target pour créer un Associated Target et lui avons donné un LUN ID (point 5 et 6).

Documentation TrueNAS sur lacérations de partages iSCSI : https://www.truenas.com/docs/core/coretutorials/sharing/iscsi/addingiscsishare/

# 7. vSAN


# Bibliographie (à mettre en forme)


https://moodle.ephec.be/pluginfile.php/458088/mod_resource/content/0/vCenter%20clusters%20et%20iSCSi.pdf
https://fr.wikipedia.org/w/index.php?title=TrueNas&oldid=187517015

https://www.lemagit.fr/definition/iSCSI
https://fr.wikipedia.org/w/index.php?title=ISCSI&oldid=173954908
https://fr.wikipedia.org/w/index.php?title=Small_Computer_System_Interface&oldid=195734580
