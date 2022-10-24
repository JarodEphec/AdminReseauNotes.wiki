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
Tout d'abord, il faut faire un clic droit sur l'onglet "Labo" et cliquer sur "Nouvelle machine virtuelle".
![image](https://user-images.githubusercontent.com/93135833/195136685-cad25a76-dcc7-42e0-aa8d-fa05597b1dc8.png)
Il faut dire dans quel dossier on va mettre la machine virtuelle. Nous l'avons mis dans le dossier "Students". 
![image](https://user-images.githubusercontent.com/93135833/195139595-5bc22e60-404b-4153-b406-54eb71cba446.png)
Ensuite, il faut choisir le "disque dur" de la machine virtuelle en prenant le disque "vsaDatastore".  
![image](https://user-images.githubusercontent.com/93135833/195139790-85ff76c2-349c-4b8a-a507-e7013d9bc6bc.png)

On fait "Next" et puis il nous demande où se trouve l'image ISO. On va choisir l'ISO en allant dans "Datastore/Vsan/ISO
![image](https://user-images.githubusercontent.com/93135833/195139916-98192f61-df64-4cca-9102-f535dac6fe12.png)

Après cela, on nous montre plusieurs paramètres. On va lui mettre 4 coeurs, 4GB de mémoire, "Infrastructure" comme nouveau réseau on laisse "Infrastructure" et on dit qu'on veut une image "VMWare 7.0 or later".  
ATTENTION: il ne faut pas oublier de cocher sur "connected" pour le CD/DVD.
![image](https://user-images.githubusercontent.com/93135833/195140035-2d731712-7822-48a4-bb2a-0d4c5cc39dfb.png)
Et finalement on clique sur "Finish".

Enfin, on peut lancer la machine virtuelle.  
![image](https://user-images.githubusercontent.com/93135833/195140637-af62e3a5-26c2-460b-a037-023e8c394806.png)
 
## Mettre les paramètres IP
Quand on a démarré sur ESX, on appuie sur F2 et on fait ceci: 

On a sélectionné dans le menu: Configure Managment Network > IPv4 Configuration > Set static IPv4 address and network configuration.

Ensuite, on a entré l'IPv4, le masque de sous-réseaux, et la passerelle par défaut dans les champs prévus à ces effets.
![image](https://user-images.githubusercontent.com/93135833/195141019-4206ed96-5d38-422f-813f-cc7be8cfc1eb.png)
![image](https://user-images.githubusercontent.com/93135833/195141088-2b8adf34-c586-4223-8b1b-a138571e7769.png)
![image](https://user-images.githubusercontent.com/93135833/195141103-9f7352ce-6f91-4ccc-86e1-3b688dd93f99.png)


## Créer le cluster
On fait un clique droit sur et on clique sur "créer un cluster".  
![image](https://user-images.githubusercontent.com/93135833/195141213-49779b61-46a4-4320-a0b7-ed577776e2fe.png)  

On active vSphere DRS et vSphere HA.  
vSphere HA: si il détecte qu'un hôte est tombé, il va prendre les machines virtuelles qui étaient dessus et il va les allumer sur d'autres hôtes.  
vSphere DRS: C'est le même but que vSphere HA sauf qu'il va lancer les hôtes sur d'autres machines virtuelles pour faire du load balancing.  

## Installer les 2 hôtes
On fait un clic droit sur le cluster et puis on clique sur "Ajouter un hôte".
![image](https://user-images.githubusercontent.com/93135833/195141275-ddb5c1b1-91e7-4533-b782-e5ff658ae24d.png)  
Pour finir, il faut juste mettre les adresses IP des machines virtuelles qu'on a mit plus haut.


_Jarod Boulanger-Flémal et Kevin Keurvels_

