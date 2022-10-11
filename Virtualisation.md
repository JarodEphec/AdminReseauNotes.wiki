# Labo 1
## Installation des deux machines virtuelles
![image](https://user-images.githubusercontent.com/93135833/192105915-faaa00d5-4c8b-4947-bf05-998681040dac.png)
## Configurer le vswitch de l'hyperviseur afin d’avoir deux ports groups (VLANs)
Pour cela, nous allons dans l'onglet "Networking" -> "Add port group".  
![image](https://user-images.githubusercontent.com/93135833/192368579-b7af9a4f-bc33-488d-8834-0b8fe272f7be.png)  
Là, on a créé 2 VLANS: 
- "serveurs" avec comme ID 10 contenant le serveur WEB  
![image](https://user-images.githubusercontent.com/93135833/192369324-f659e9f0-b516-45bd-abeb-8ae00b0dd62b.png)
- "ordinateurs" avec comme ID 20 contenant l'ordinateur de l'utilisateur  
![image](https://user-images.githubusercontent.com/93135833/192369398-7c7fa898-b773-438d-9bbf-391b497460b3.png)

ATTENTION: Sur les captures, c'est en rouge car nous les avons déjà créé.
## Créer une troisième machine virtuelle qui servira de routeur entre ces deux ports groups
Même procédure que pour les deux d'en haut pour créer la machine virtuelle. Une fois que c'est fait, on va pouvoir tout configurer.  
Tout d'abord, on met les commandes suivantes pour pouvoir activer le routage sur la machine:
```
net.ipv4.ip_forward = 1 dans le fichier se trouvant "/etc/sysctl.conf"
```  
```
sysctl -p /etc/sysctl.conf
```   
```
service network restart
```   

Une fois arrivé ici, le routage est actif, ce qui veut dire que la machine peut fonctionner "comme un routeur".

## Déplacer la machine client dans un des port group
Pour cela, il suffit d'aller dans les paramètres de la machine client et de spécifier dans quel VLAN se trouve la machine:  
- ![image](https://user-images.githubusercontent.com/93135833/192370335-41341b0d-5829-417a-804e-884f55975e82.png)
- ![image](https://user-images.githubusercontent.com/93135833/192370375-f518c16e-e325-4bb4-811d-57bab48ae318.png)
## Déplacer la machine serveur web dans l’autre port group
Pour cela, il suffit d'aller dans les paramètres de la machine serveur web et de spécifier dans quel VLAN se trouve la machine:  
- ![image](https://user-images.githubusercontent.com/93135833/192370108-1df7a86e-7ec4-4929-873e-6a5ab76d0a5f.png)
- ![image](https://user-images.githubusercontent.com/93135833/192370171-8377870a-6d0f-4c50-9d4f-e9223b658580.png)  

## Adresser des adresses IP 
Nous avons adressé des IP fixe pour les 2 machines ainsi que pour les 2 interfaces du routeur (nous avons rajouté une deuxième pour en mettre une dans chaque VLAN). Pour cela, il faut taper la commande suivante dans les terminales de chaque machine:  
```
sudo nmtui
```  
Nous atterrissons sur ce menu:  
![image](https://user-images.githubusercontent.com/93135833/192372856-3c3583fd-d966-4663-96d6-387ad3f5487d.png)  
Là, nous sélectionnons l'interface réseau:  
![image](https://user-images.githubusercontent.com/93135833/192372974-8b24c343-9065-4597-8c4c-ca68a6762102.png)  
Pour finir, nous adressons des IPs fixes ainsi qu'une passerelle:  
![image](https://user-images.githubusercontent.com/93135833/192373144-41674be8-f24b-440f-980b-96296dfbb754.png)   

ATTENTION: Il ne faut pas oublier d'ouvrir le port 80 du serveur web (fermé de base à cause du firewall):  
```
firewall-cmd --zone=public --add-port=80/tcp --permanent
```

## S'assurer qu'on puisse afficher la page web du serveur depuis le client
![image](https://user-images.githubusercontent.com/93135833/192371645-78dbdd39-cb25-4d4e-988c-edd4b94a044f.png)  
ATTENTION: À la fin de tout, il faut tout redémarrer.


***

_Jarod Boulanger-Flémal et Kevin Keurvels_

# Labo 2
## Créer une machine virtuelle
Tout d'abord, il faut faire un clic droit sur l'onglet "Labo".  

Ensuite cliquer sur "créer une machine virtuelle".  

Mettre ensuite le folder sur "student".  

On va mettre le "disque dur" de la machine virtuelle dans le dossier "vsaDataStore".  

On fait "Next" puis on nous montre plusieurs paramètres. On va mettre chercher l'image dans "Other" puis on choisit "VmWare 7.0 or later".  

On va lui mettre 4 coeurs, 4GB de mémoire, "Infrastructure" comme nouveau réseau et on va choisir l'ISO en allant dans "Datastore/Vsan/ISO/Vmare".  
ATTENTION: il ne faut pas oublier de cocher sur "connected" pour le hard drive.

Et finalement on clique sur "Finish".

## Allumer la machine virtuelle
On fait un clic droit sur la machine virtuelle, puis on va dans "Action" puis dans "Power".  

## Mettre les paramètres IP

## Créer le cluster
On fait un clique droit sur et on clique sur "créer un cluster".  

On active vSphere DRS et vSphere HA.

## Installer les 2 hôtes
On fait un clic droit sur le cluster et puis on clique sur "Ajouter un hôte".

_Jarod Boulanger-Flémal, Alexandre Doneux, Ikram A. et Kevin Keurvels_
