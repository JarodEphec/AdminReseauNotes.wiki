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

## Questions 

1. Quelle est la différence entre le clone de machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisé dans ce cas?


2. Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux
fonctions dépendent de vMotion, de quoi s'agit il?


_A. Ikram, B. Jarod, D. Alexandre et K. Kevin_

