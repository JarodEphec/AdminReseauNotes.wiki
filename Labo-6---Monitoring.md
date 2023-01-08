# Prérequis
Pour faire ce labo, il faut avoir une VM Ubuntu 20.04 lts server.
# Informations générales 
Avant de commencer, petit note par rapport à l'exécution des commandes.

* Nous supposons que l'utilisateur est `root` quand celui-ci n'est pas spécifié. Pour changer d'utilisateur vous pouvez : 
 1. Utiliser la commande `sudo` avant chaque commande si votre utilisateur actuel fait partie du groupe `wheel` et que la commande `sudo` est installée.
 2. Faire la commande `su` pour se connecter en tant que `root`.
```
su
```

* Nous supposons que l'utilisateur utilise `ubuntu 20.04 lts server`, ceci peut-être vérifié avec la commande : 
```
uname -a
```

* Nous supposons que l'utilisateur a son cache `apt` à jour grâce à la commande : 
```
apt update
``` 
# Installation des packages nécessaires 
Nous allons tout d'abord installer SNMP
```
apt install snmpd snmp libsnmp-dev
```

Installer les librairies pour bien faire fonctionner SNMP
```
apt install snmp-mibs-downloader
```  
# Visualiser des informations grâce à SNMP
snmpwalk ne diffère pas beaucoup de snmpget pour ce qui est de l’interrogation des données. La différence réside principalement dans l’exécution des commandes : alors que snmpget renvoie uniquement une valeur concernant l’Obect-ID demandé ou affiche un message d’erreur lorsqu’aucun objet n’est disponible pour le numéro d’identification, snmpwalk passe également par l’ensemble des sous-nœuds. Ceci permet notamment d’afficher une liste détaillée des informations système pertinentes lorsque le numéro d’identification est connu de la base MIB correspondante.    
**Exemples:**  
* Avec snmpwalk  
![image](https://user-images.githubusercontent.com/93135833/208247129-9caeb9ba-e7f4-4eb8-ac73-93f841986676.png)  
* Avec snmpget  
![image](https://user-images.githubusercontent.com/93135833/208246405-747adc8f-d3e8-4a4f-b57a-90527b904ee9.png)  

Voici quelques commandes pour avoir des informations précises sur l’hôte 10.0.0.201:  

* Type de device
```
snmpget -v2c -c public -O fT 10.0.0.201 sysDescr.0
```
* Modèle
```
snmpget -v2c -c public -O fT 10.0.0.201 sysDescr.0
```
* Personne de contact
```
snmpget -v2c -c public -O fT 10.0.0.201 sysContact.0
```
* Emplacement
```
snmpget -v2c -c public -O fT 10.0.0.201 sysLocation.0
```
* Nombre de PSU (Power Supply Unit)
```
snmpget -v2c -c public -O fT 10.0.0.201 sysContact.0
```
# LibreNMS
## Installation à la main  
### Problème version PHP 
**ATTENTION:** Nous avons eu un problème. Durant toute l'installation, nous avons utilisé PHP 8.2 . C'est seulement à la fin que nous avons réalisé que PHP 8.2 n'est pas supporté par LibreNMS.  
![image](https://user-images.githubusercontent.com/93135833/208249604-f2fd0119-e203-40a9-8656-d52c14c5aac9.png)  
Nous avons donc dû installer PHP 8.1. Pour ce faire, nous avons installé tout les paquets requis de PHP mais en spécifiant la version 8.1:  
```
apt install php8.1
apt install php8.1-mysql php8.1-mbstring php8.1-xml php8.1-curl php8.1-gd php8.1-cli php8.1-curl php8.1-fpm php8.1-gd php8.1-gmp php8.1-json php8.1-mbstring php8.1-mysql php8.1-snmp php8.1-xml php8.1-zip php8.1-cgi php8.1-fpm php8.1-phpdbg libapache2-mod-php8.1 libphp8.1-embed
```
Une fois ceci fait, on a dû changer la version de PHP qu'on utilisait:  
```
sudo a2enmod php8.1  
sudo update-alternatives --set php /usr/bin/php8.1   
```
Source: https://fedingo.com/how-to-change-php-version-in-ubuntu/  
Durant toute l'installation, il faudra donc comprendre qu'il faut écrire PHP8.1 au lieu de PHP8.2
### Installation
Tout d'abord, il faut ajouter un utilisateur qui pourra accéder à LibreNMS:  
```
useradd librenms -d /opt/librenms -M -r -s "$bash"
```  

Il faut aussi mettre le bon fuseau horaire. Pour cela, il faut le changer dans les fichiers de PHP:  
```  
nano /etc/php/8.1/fpm/php.ini
nano /etc/php/8.1/cli/php.ini
```  
Dans notre cas, nous allons mettre **Europe/Brussels**.  
![image](https://user-images.githubusercontent.com/93135833/208248289-e9479b94-bdc5-47f5-89cb-99bcf121ec2b.png)   
Il faut aussi taper une commande:
```  
timedatectl set-timezone Europe/Brussels
``` 
![image](https://user-images.githubusercontent.com/93135833/208248520-3288ac6f-f0c3-4e60-8c08-e388d97775fd.png)  
Veillez à bien avoir votre fichier 50-server.cnf configuré comme le nôtre:  
![image](https://user-images.githubusercontent.com/93135833/208248606-ba05322c-996a-4829-b684-028d0d21cd2f.png)  
Nous devons ensuite créer la base de données qui va contenir les informations concernant les rapports le LibreNMS. Pour cela, nous utilisons mariadb:  
![image](https://user-images.githubusercontent.com/93135833/208248669-d96c6c1e-b8c1-4561-bfdb-54ba6c77c126.png)  
Finalement, dans le fichier **librenms.conf**, il faut enlever le commentaire devant le **listen** et il faut aussi bien le configurer car sinon LibreNMS n'écoutera jamais au bon endroit:  
![image](https://user-images.githubusercontent.com/93135833/208250494-68f899e1-f4b7-4928-b8b9-f1a93e4a2886.png)  
![image](https://user-images.githubusercontent.com/93135833/208248871-2630e455-eaa5-48b7-9e13-0a0a4abaaefe.png)  

## Installation avec docker

Pendant le blocus, notre serveur ubuntu à rencontrer des problèmes critique qui a rendu des paquets comme `nginx` et `php` inutilisable.

Nous devions de ce fait réinstaller librenms mais ne voulions plus retomber dans l'enfer des dépendences, c'est pourquoi nous avons opter pour la méthode `docker`.


![Capture d’écran du 2023-01-07 12-50-31](https://user-images.githubusercontent.com/92374656/211150873-7e5c4a22-6e1d-4953-9e2b-bd1d6e39f9a3.png)
![Capture d’écran du 2023-01-07 12-55-17](https://user-images.githubusercontent.com/92374656/211150885-55d6162d-feef-4949-b05d-9210eb86780b.png)
![Capture d’écran du 2023-01-07 13-37-51](https://user-images.githubusercontent.com/92374656/211151038-278dee1a-18e4-49a6-9d26-34c8af4a3e87.png)
![Capture d’écran du 2023-01-07 13-01-04](https://user-images.githubusercontent.com/92374656/211150896-c656f506-e842-4d7e-9f29-5b4e43dffa40.png)
![Capture d’écran du 2023-01-07 13-31-54](https://user-images.githubusercontent.com/92374656/211150918-7f741916-4f3e-43c7-8c78-1fb16f0ddb6e.png)
![Capture d’écran du 2023-01-07 13-32-57](https://user-images.githubusercontent.com/92374656/211150922-41199dba-ad19-4de5-95d1-2052a9c88822.png)
![Capture d’écran du 2023-01-07 13-33-27](https://user-images.githubusercontent.com/92374656/211150925-c13937b3-d0ec-42e2-836d-bd3abed315f3.png)
![Capture d’écran du 2023-01-07 13-33-49](https://user-images.githubusercontent.com/92374656/211150928-5fe3d887-523d-4b8a-9062-d7c09e6bd32f.png)
![Capture d’écran du 2023-01-07 13-23-15](https://user-images.githubusercontent.com/92374656/211150931-92c568bc-398e-46de-8049-e5fb949de001.png)
![Capture d’écran du 2023-01-07 13-24-31](https://user-images.githubusercontent.com/92374656/211150934-5e2d2a78-acb6-40e7-9e07-6353ecc58609.png)




## Interface web LibreNMS 
![image](https://user-images.githubusercontent.com/93135833/208250617-d45f3296-82d1-43e1-9f51-6441ff6977b2.png)  
![image](https://user-images.githubusercontent.com/93135833/208250734-2535cff8-724a-41bb-8cc3-a8742722987d.png)  
![image](https://user-images.githubusercontent.com/93135833/208250770-657f0e88-813e-4ffd-9037-e443a8c4288f.png)  
![image](https://user-images.githubusercontent.com/93135833/208250814-16ba0253-56d2-4525-8189-aa9b12732eff.png)  
![image](https://user-images.githubusercontent.com/93135833/208250848-a0c24955-0051-4edd-84ce-d1f9893798ab.png)  
![image](https://user-images.githubusercontent.com/93135833/208250878-fb0b01a1-ed9b-490b-a6e0-886554c5c788.png)  
![image](https://user-images.githubusercontent.com/93135833/208250930-41b7dd24-f42f-49d9-9989-33ff78cb37b5.png)  
![image](https://user-images.githubusercontent.com/93135833/208251004-cbc65fbe-5637-4338-9e2a-11bed248beab.png)  
![image](https://user-images.githubusercontent.com/93135833/208251055-238a3066-6557-4b61-a2c0-c0ee4cc525bd.png)  
![image](https://user-images.githubusercontent.com/93135833/208251179-9aaf66b2-6f72-4983-b9a6-34172525d087.png)  
![image](https://user-images.githubusercontent.com/93135833/208251194-0b2e498f-fddc-4673-bba9-27f7afaaaa37.png) 



![image](https://user-images.githubusercontent.com/93135833/208251323-499ac9bf-1478-415d-a7a3-7941c35bbb75.png)  
![image](https://user-images.githubusercontent.com/93135833/208251341-2dd87a62-d636-4ed2-8486-6022bb6fa675.png)  

Problème
![image](https://user-images.githubusercontent.com/93135833/208251304-df1496a4-7eee-488f-b073-864f8c4c2a10.png)   
![image](https://user-images.githubusercontent.com/93135833/208251288-f3326571-c5de-406e-bbb8-da9f726e3efb.png)  

![image](https://user-images.githubusercontent.com/93135833/208251279-8811f09e-ace9-4a96-9416-67b36282eedf.png)   
[Pour les alertes](http://10.128.3.21/device/device=1/tab=edit/section=alert-rules/)





## Mise en place d'une alerte vérifiant la mémoire vive

On nous demande de d'envoyer une alerte si on vérifie que la mémoire vive dépasse 60% de la mémoire vive totale, et ce pendant au moins une minute. Nous utilisons `mempools.mempool_perc` pour mesurer le pourcentage de mémoire utilisée. On mets "1m" dans le Delay pour vérifier que cette règle reste vraie pendant pendant une minute. "Interval" permets de mettre en place un délai entre les alertes.

<img width="908" alt="Capture d’écran 2022-12-17 à 18 01 55" src="https://user-images.githubusercontent.com/94830560/208253466-85163181-f3f9-432f-b6e2-a96358606210.png">

















