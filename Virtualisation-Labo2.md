# Labo 2

## 1. Accès à vCenter

On va pour la suite des labos créer nos ESXi et machines virtuelles sur un serveur se trouvant à l'EPHEC. On doit dans un premier temps démarrer une connexion OpenVPN. Vous pouvez trouver la manière dont la mettre en place [ici](https://moodle.ephec.be/pluginfile.php/440755/mod_resource/content/0/Configuration%20accès%20labo.pdf). Après avoir activé cette connexion, vous pouvez accéder à vCenter en allant sur l'url [https://vcenter.ephec-ti.lab](https://vcenter.ephec-ti.lab). Vous devez ensuite lancer le client HTML5 et vous connecter avec le login adéquat. 

---
### ⚠️ Problèmes de résolution DNS avec Mac

Si vous utilisez un Mac, il est possible que vous ayez des problèmes de résolution DNS pour accéder à vCenter. Pour résoudre cela, vous devez aller modifier les fichiers `/etc/hosts` et ajouter une entrée DNS statique.

<img width="368" alt="Capture d’écran 2022-10-25 à 11 41 57" src="https://user-images.githubusercontent.com/94830560/197740481-38fc4afa-d2ef-4565-a97e-c515e3f6d29f.png">

Vous pouvez ensuite accéder au site vCenter depuis l'url sans devoir utiliser l'adresse IP.

---

## 2. Créer une machine virtuelle
Tout d'abord, il faut faire un clic droit sur l'onglet "Infra-Stu" dans "Labo Stu" et cliquer sur "Nouvelle machine virtuelle".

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

## 3. Créer une deuxième machine virtuelle

La procédure est la même que précédemment 

## 4. Mettre les paramètres IP
Quand on a démarré sur ESX, on appuie sur F2 et on fait ceci: 

On a sélectionné dans le menu: Configure Managment Network > IPv4 Configuration > Set static IPv4 address and network configuration.

Ensuite, on a entré l'IPv4, le masque de sous-réseaux, et la passerelle par défaut dans les champs prévus à ces effets.

![image](https://user-images.githubusercontent.com/93135833/195141019-4206ed96-5d38-422f-813f-cc7be8cfc1eb.png)
![image](https://user-images.githubusercontent.com/93135833/195141088-2b8adf34-c586-4223-8b1b-a138571e7769.png)
![image](https://user-images.githubusercontent.com/93135833/195141103-9f7352ce-6f91-4ccc-86e1-3b688dd93f99.png)



## 5. Créer le cluster
On fait un clique droit sur "DC-Stu" et on clique sur "créer un cluster". 
 
![image](https://user-images.githubusercontent.com/93135833/195141213-49779b61-46a4-4320-a0b7-ed577776e2fe.png)  

On active vSphere DRS et vSphere HA.  
vSphere HA: S'il détecte qu'un hôte est tombé, il va prendre les machines virtuelles qui étaient dessus et il va les allumer sur d'autres hôtes.  
vSphere DRS: C'est le même but que vSphere HA sauf qu'il va lancer les hôtes sur d'autres machines virtuelles pour faire du load balancing.  

## Installer les 2 hôtes
On fait un clic droit sur le cluster et puis on clique sur "Ajouter un hôte".
![image](https://user-images.githubusercontent.com/93135833/195141275-ddb5c1b1-91e7-4533-b782-e5ff658ae24d.png)  
Pour finir, il faut juste mettre les adresses IP des machines virtuelles qu'on a mis plus haut.

# Quelques questions supplémentaires

## 1. Quelle est la différence entre le clone de machines et les templates dans vCenter?
Pourquoi les templates n'ont pas été utilisés dans ce cas ?


Le clone est une copie conforme au moment du processus de clonage, tandis que le template est un modèle, une image de référence avec des configurations prédéfinies qu'il faut ensuite adapter aux besoins de chacun.
L'utilisation du clone est plus utilisée pour les usages personnels tandis que le template est plus professionnel du fait de son évolution possible.

[https://vmarena.com/difference-clone-template-vmware/](https://vmarena.com/difference-clone-template-vmware/)

## 2. Qu'est-ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux
fonctions dépendent de vMotion, de quoi s'agit-il ?  

- vSphere HA ou "High Availability" : Permets de mettre différents hôtes physiques dans un même pool appelé Cluster. Si des VM sont interrompues dû à un problème, vSphere HA va les redémarrer sur un autre hôte physique du même cluster.

- vSphere DRS ou "Distributed Resource Scheduler" : Gère le partage de ressources à travers un cluster. Il fait du load balancing d'hôtes en déplaçant les VM vers de nouveaux hôtes. Son but est d'avoir un équilibre entre l'utilisation des hôtes pour améliorer le fonctionnement de toutes les VM.

Les deux déplacent des VM d'un hôte vers un autre mais HA le fait pour remettre en fonctionnement une VM plus opérationnelle et DRS le fait pour améliorer le fonctionnement global de toutes les VM en faisant du load balancing.


# Bibliographie

| N°  | Auteur | Date de rédaction | Date de consultation | Titre | Lien | 
|---|---|---|---|---|---|
| 1 |Nick Martin| Décembre 2017| 25 Octobre 2022 | vSphere HA (VMware High Availability) | https://www.techtarget.com/searchvmware/definition/VMware-HA |
| 2 |VMware| Octobre 2016 | 25 Octobre 2022 | Understanding vSphere DRS performance | https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/vsphere6-drs-perf.pdf |
| 3 |VMware | - | 25 Octobre 2022 | Distributed Resource Scheduler, Distributed Power Management | https://www.vmware.com/be/products/vsphere/drs-dpm.html |

_A. Ikram, B. Jarod, D. Alexandre et K. Kevin_


