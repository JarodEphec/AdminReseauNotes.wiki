# TrueNAS

TrueNAS est un logiciel OpenSource offrant des fonctionnalités NAS et SAN que nous utilisons dans nos laboratoires. Il permet de gérer sur un serveur physique l'accès aux disques durs. Il agrégera les disques en grappes RAID appelés pool qu'il découpera en volumes. Il rends les volumes disponibles au moyen de différent protocoles (CIFS, NFS, rsync, AFP, iSCSI). Dans notre cas on utilisera iSCSI.

// à développer

# iSCSI

iSCSI est un protocole de stockage en réseau qui permets de relier des stockages de données. C'est un protocole SAN permettant de représenter un ensemble de disque physiques distant comme étant un disque directement connecté à une machine. 

iSCSI fonctionne directement au-dessus de TCP pour permettre de communiquer des commandes SCSI (Small Computer System Interface), un standard de bus informatique, sur des réseaux LAN, WAN ou via internet. Il transporte des blocs de données entre un initiateur et une cible. Dans le cas de nos labos, les initiateurs sont nos ESX et la cible est la TrueNAS sur lesquels on a mis en place des LUNS. 


// à terminer : explication des différents objets (portal, initiation Group, Target, entends, ...)




https://moodle.ephec.be/pluginfile.php/458088/mod_resource/content/0/vCenter%20clusters%20et%20iSCSi.pdf
https://fr.wikipedia.org/w/index.php?title=TrueNas&oldid=187517015

https://www.lemagit.fr/definition/iSCSI
https://fr.wikipedia.org/w/index.php?title=ISCSI&oldid=173954908
https://fr.wikipedia.org/w/index.php?title=Small_Computer_System_Interface&oldid=195734580
