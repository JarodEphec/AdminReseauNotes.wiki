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
snmpwalk -v2c -c public 10.0.0.201 | grep -o 'Power Supply' | wc -l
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
Tout d'abord, il faut installer les dépendences (hors php car expliquer ci-dessus):

```
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap rrdtool snmp snmpd whois unzip python3-pymysql python3-dotenv python3-redis python3-setuptools python3-systemd python3-pip
```

Ajouter un utilisateur qui pourra accéder à LibreNMS:  
```
useradd librenms -d /opt/librenms -M -r -s "$bash"
```  
Téléchargé LibreNMS:
```
cd /opt
git clone https://github.com/librenms/librenms.git
```
Donner a l'utilisateur librenms les permissions de lectures, d'écritures et d'execution requis pour le fonctionnement de LibreNMS:
```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```
Il faut aussi mettre le bon fuseau horaire. Pour cela, il faut le changer dans les fichiers de PHP:  
```  
nano /etc/php/8.1/fpm/php.ini
nano /etc/php/8.1/cli/php.ini
```  
Dans notre cas, nous allons mettre **Europe/Brussels**.  
![image](https://user-images.githubusercontent.com/93135833/208248289-e9479b94-bdc5-47f5-89cb-99bcf121ec2b.png)   
Il faut aussi s'assurer que le fuseau horaire est le bon sur notre le system Ubuntu, excécutée cette commande:
```  
timedatectl set-timezone Europe/Brussels
``` 
![image](https://user-images.githubusercontent.com/93135833/208248520-3288ac6f-f0c3-4e60-8c08-e388d97775fd.png)  

#### MariaDB
Veuiller à présent éditer le fichier `50-server.cnf`:
```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
Dans la section `[mysql]` ajouté les lignes:
```
innodb_file_per_table=1
lower_case_table_names=0
``` 
![image](https://user-images.githubusercontent.com/93135833/208248606-ba05322c-996a-4829-b684-028d0d21cd2f.png)  

Nous devons ensuite créer la base de données qui va contenir les informations concernant les rapports le LibreNMS. Pour cela, nous utilisons mariadb.

Activer et lancer mariaDB:
```
systemctl enable mariadb
systemctl restart mariadb
```

Lancer le shell mariaDB pour y créer la base de donnée et l'utilisateur requis pour le fonctionnement de LibreNMS: 

```
mysql -u root
```
Creer la base de donnée:
```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
Creer l'utilisateur librenms pour la base de donnée en remplacant bien **password** par votre mot de passe:
```
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
```
Donner lui les bons privilèges et quitter le shell mariaDB:
```
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
exit
```
![image](https://user-images.githubusercontent.com/93135833/208248669-d96c6c1e-b8c1-4561-bfdb-54ba6c77c126.png)  
#### PHP
Copier le fichier PHP `www.conf` pour créer le fichier `librenms.conf`:
```
cp /etc/php/8.1/fpm/pool.d/www.conf /etc/php/8.1/fpm/pool.d/librenms.conf
vi /etc/php/8.1/fpm/pool.d/librenms.conf
```
Dans ce fichier:
* Changer `[www]` par `[librenms]`.
* Changer la valeur de `user` et `groupe` pour `librenms`.
* Mettre un nom unique pour `listen`:
```
listen = /run/php-fpm-librenms.sock
``` 
![image](https://user-images.githubusercontent.com/93135833/208250494-68f899e1-f4b7-4928-b8b9-f1a93e4a2886.png)  
![image](https://user-images.githubusercontent.com/93135833/208248871-2630e455-eaa5-48b7-9e13-0a0a4abaaefe.png)  

#### NGINX
Éditer le fichier `librenms.conf`:
```
nano /etc/nginx/conf.d/librenms.conf
```
Coller cette configuration en changeant bien le `server_name` avec l'ip du serveur:
```
server {
 listen      80;
 server_name *changer moi*;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
```
Enfin, supprimer la page par défaut de NGNIX pour qu'elle ne fasse pas d'interférance avec la page LibreNMS et redémarrer NGNIX et PHP:
```
rm /etc/nginx/sites-enabled/default
systemctl restart nginx
systemctl restart php8.1-fpm
```
###  Configuration
Nous allons sur l'interface web:  
![image](https://user-images.githubusercontent.com/93135833/208250617-d45f3296-82d1-43e1-9f51-6441ff6977b2.png)  
Nous configurons les quelques options pour la base de données:  
![image](https://user-images.githubusercontent.com/93135833/208250734-2535cff8-724a-41bb-8cc3-a8742722987d.png)  
Nous créons l'utilisateur admin:   
![image](https://user-images.githubusercontent.com/93135833/208250814-16ba0253-56d2-4525-8189-aa9b12732eff.png)  
Finalement, LibreNMS nous propose quelques dernières préférences:  
![image](https://user-images.githubusercontent.com/93135833/208250848-a0c24955-0051-4edd-84ce-d1f9893798ab.png)  
![image](https://user-images.githubusercontent.com/93135833/208250878-fb0b01a1-ed9b-490b-a6e0-886554c5c788.png)  
Nous pouvons donc ensuite nous connecter avec l'utilisateur que l'on vient de créer
![image](https://user-images.githubusercontent.com/93135833/208250930-41b7dd24-f42f-49d9-9989-33ff78cb37b5.png)  
Maintenant, nous allons pouvoir ajouter une machine à monitorer. Pour ce faire, on va dans **Devices>Add Device**.    
![image](https://user-images.githubusercontent.com/93135833/208251055-238a3066-6557-4b61-a2c0-c0ee4cc525bd.png)  
Nous pouvons indiquer les différents paramètres:  
![image](https://user-images.githubusercontent.com/93135833/208251179-9aaf66b2-6f72-4983-b9a6-34172525d087.png) 
![Capture d’écran du 2023-01-07 13-23-15](https://user-images.githubusercontent.com/92374656/211150931-92c568bc-398e-46de-8049-e5fb949de001.png)  
Et voilà, l'appareil a été enregistré.  
![image](https://user-images.githubusercontent.com/93135833/208251194-0b2e498f-fddc-4673-bba9-27f7afaaaa37.png) 

**ATTENTION:** Nous avons eu un problème. Quand on changeait de page, NGINX nous redirigeait avec **librenms.example.com** ce qui ne fonctionnait pas:  
Fonctionne pas  
![image](https://user-images.githubusercontent.com/93135833/208251304-df1496a4-7eee-488f-b073-864f8c4c2a10.png)     
Fonctionne  
![image](https://user-images.githubusercontent.com/93135833/208251288-f3326571-c5de-406e-bbb8-da9f726e3efb.png)  
Pour régler ce soucis, il faut aller ici:  
```  
nano /etc/nginx/conf.d/librenms.conf 
```  
et changer le server-name en mettant l'IP:  
 
```
server_name *changer moi*;
```

## Installation avec docker

Pendant le blocus, notre serveur ubuntu a rencontré des problèmes critiques qui ont rendu des paquets comme `nginx` et `php` inutilisable.

Nous avons dus de ce fait réinstaller librenms mais ne voulions plus retomber dans des problèmes de dépendances, c'est pourquoi nous avons opté pour la méthode `docker`.  
Pour ce faire, nous avons installer `docker` avec la commande : 
```
snap install docker
```
Nous avons créer un dossier librenms dans lequel nous allons placer les fichiers de LibreNMS:  
```  
mkdir librenms  
cd librenms  
``` 
Ensuite, nous allons télécharger les fichiers de configuration docker et le décompresser:  
```  
wget https://github.com/librenms/docker/archive/refs/heads/master.zip  
unzip master.zip  
``` 
![Capture d’écran du 2023-01-07 12-50-31](https://user-images.githubusercontent.com/92374656/211150873-7e5c4a22-6e1d-4953-9e2b-bd1d6e39f9a3.png)  
Nous pouvons donc voir que nous avons bien les bons fichiers: 
```  
cd ./docker-master/examples/compose  
ls -a  
``` 
![Capture d’écran du 2023-01-07 12-55-17](https://user-images.githubusercontent.com/92374656/211150885-55d6162d-feef-4949-b05d-9210eb86780b.png)  
**ATTENTION:** n'oubliez pas de changer le mot de passe de MYSQL dans le `.env`.  
![Capture d’écran du 2023-01-07 13-37-51](https://user-images.githubusercontent.com/92374656/211151038-278dee1a-18e4-49a6-9d26-34c8af4a3e87.png)  
**ATTENTION:** nous avons eu un problème. La version de Docker que nous utilisons n'était pas la même version que celle attendue par LibreNMS. Nous avons  dû donc adapter certaines choses.  
![Capture d’écran du 2023-01-07 13-01-04](https://user-images.githubusercontent.com/92374656/211150896-c656f506-e842-4d7e-9f29-5b4e43dffa40.png)  
Tout d'abord, nous avons dû exporter le nom du projet:   
```  
export COMPOSE_PROJECT_NAME=librenms  
``` 
![Capture d’écran du 2023-01-07 13-31-54](https://user-images.githubusercontent.com/92374656/211150918-7f741916-4f3e-43c7-8c78-1fb16f0ddb6e.png)  
Nous avons dû renommer le dossier dans lequel ce trouve le docker-compose:  
```  
mv compose librenms  
```   
![Capture d’écran du 2023-01-07 13-32-57](https://user-images.githubusercontent.com/92374656/211150922-41199dba-ad19-4de5-95d1-2052a9c88822.png)  
Nous avons dû enlever la première ligne du `docker-compose.yml` qui était `name: librenms` :  
![Capture d’écran du 2023-01-07 13-33-27](https://user-images.githubusercontent.com/92374656/211150925-c13937b3-d0ec-42e2-836d-bd3abed315f3.png)  
Finalement, nous avons lancé le Docker:  
``` 
docker-compose up -d  
``` 
![Capture d’écran du 2023-01-07 13-33-49](https://user-images.githubusercontent.com/92374656/211150928-5fe3d887-523d-4b8a-9062-d7c09e6bd32f.png)  
Une fois tout ceci fait, nous allons sur l'interface web de la machine (http://10.128.3.21:8000/). Contrairement à la façon de le faire à la main, ici, nous devons juste configurer l'utilisateur.  
![Capture d’écran du 2023-01-07 13-24-31](https://user-images.githubusercontent.com/92374656/211150934-5e2d2a78-acb6-40e7-9e07-6353ecc58609.png)  

# Mise en place d'une alerte vérifiant la mémoire vive
Pour configurer une alerte, allez sur l'appareil voulu et appuyez sur le petit engrenage:  
![image](https://user-images.githubusercontent.com/93135833/208251323-499ac9bf-1478-415d-a7a3-7941c35bbb75.png)  
Cliquez ici sur **Alert Rules**
![image](https://user-images.githubusercontent.com/93135833/208251341-2dd87a62-d636-4ed2-8486-6022bb6fa675.png)  

On nous demande d'envoyer une alerte quand la mémoire vive dépasse 60% de la mémoire vive totale, et ce pendant au moins une minute. Nous utilisons `mempools.mempool_perc` pour mesurer le pourcentage de mémoire utilisée. On met "1m" dans le Delay pour vérifier que cette règle reste vraie pendant une minute. "Interval" permets de mettre en place un délai entre les alertes.

<img width="908" alt="Capture d’écran 2022-12-17 à 18 01 55" src="https://user-images.githubusercontent.com/94830560/208253466-85163181-f3f9-432f-b6e2-a96358606210.png">

# Bibliographie
## snmp
* https://www.ionos.com/digitalguide/server/know-how/snmp-tutorial/
* https://www.dpstele.com/snmp/what-does-oid-network-elements.php
* https://docs.oracle.com/cd/E19201-01/820-6413-13/SNMP_commands_reference_appendix.html
* https://ubuntu.pkgs.org/20.04/ubuntu-multiverse-amd64/snmp-mibs-downloader_1.2_all.deb.html
## LibreNMS
* https://docs.librenms.org/Installation/Install-LibreNMS/#install-required-packages
* https://docs.librenms.org/Installation/Install-LibreNMS/
* https://docs.librenms.org/Installation/Docker/
* https://community.librenms.org/t/alert-for-cpu-and-memory-usage/12582/2


















