
# But du labo

Le but de ce labo est de créer un Domain Contrôler (DC) et d'y installer un Active Directory (AD). Nous ferons cette installation sur un Windows server et mettrons en place plusieurs fonctionnalités sur cet AD : DNS, HTTP, ... Nous testerons ensuite si l'AD est fonctionnel en se connectant sur une VM avec un compte utilisateur administrateur stocké dans celui-ci.

Si certains termes vous sont inconnus ou que vous avez besoin d'explications concernant certaines manipulations n'hésitez pas à parcourir les rapports des labos précédents ou la [page des synthèses](https://github.com/JarodEphec/AdminReseauNotes/wiki/Synthèses) qui regroupe différentes explications.

Les explications sont la plupart du temps accompagnées de captures d'écran explicatives. Elles ont très souvent été dissimulées pour ne pas encombrer le document. Pour les consulter, cliquez sur l'appareil photo (📷).

# Prérequis

Sur l'ESX du prof il y a toutes les VM contenant les ESX des différents groupes. Ces VM ont un accès au port groups en mode accès. Cela va poser problème car on utilisera deux port groups : 
- port group 101 pour le management network
- port Group 103 pour les différentes machines virtuelles sur notre ESX

Il faut donc changer le mode d'accès en mode trunk et configurer le vswitch pour permettre la communication vers et depuis l'extérieur à l'AD et aux différentes machines virtuelles.

Voici un schéma reprenant la structure de l'ESX du prof et un de nos ESX : 

// Schéma à faire


## 1. Changer le mode d'accès en mode trunk.

1) Dans vcenter, aller sur les machines virtuelles hébergent les ESX. 
2) Cliquer sur "Actions", ensuite "Modifier les paramètres". 
3) Au niveau de "Adaptateur virtuel" dérouler les choix et cliquer sur "Parcourir".
4) Sélectionner le réseau "EsxStudents". C'est un Port Group  déjà configuré en trunk par le prof.

<details>
<summary>  <h1>📷</h1> </summary>
<br>
<img width="945" alt="Capture d’écran 2022-11-08 à 17 30 17" src="https://user-images.githubusercontent.com/94830560/200626099-20e74e13-7a29-455c-b8f4-20c13fe66e27.png">
<br>
<img width="964" alt="Capture d’écran 2022-11-08 à 17 30 29" src="https://user-images.githubusercontent.com/94830560/200626456-a72cd4c1-b388-40d1-888e-19f0ba5c6acf.png">
<br>
<img width="931" alt="Capture d’écran 2022-11-08 à 17 30 52" src="https://user-images.githubusercontent.com/94830560/200626120-9fd81e94-ad17-420f-8590-8e692a043313.png"> 
<br>
</details> 

## 2. Mettre le Management Network des hôtes ESX dans le Port Group 101.

C'est normalement déjà le cas par défaut. Mais si ça ne l'est pas, sur l'ESX : 

1) Aller dans le menu "Mise en réseau" dans le menu à droite.
2) Cliquer sur "Management Network" dans la liste des Port Groups.
3) Cliquer sur "Actions", puis "Modifier les paramètres".
4) Modifier l'ID du VLAN et y mettre 101.


<details>
<summary>  <h1>📷</h1> </summary>
<br>
<img width="1531" alt="Capture d’écran 2022-11-29 à 00 44 02" src="https://user-images.githubusercontent.com/94830560/204403993-3416d36e-0392-45da-8574-b9f91f625562.png">
<br>
<img width="555" alt="Capture d’écran 2022-11-29 à 00 44 47" src="https://user-images.githubusercontent.com/94830560/204404084-950d06b1-a08a-45d9-aa9f-1f9d6c114fa0.png">
<br>
<img width="792" alt="Capture d’écran 2022-11-29 à 00 45 17" src="https://user-images.githubusercontent.com/94830560/204404132-895b880e-7493-4413-a1dd-e64f06013bba.png">
<br>
</details> 

## 3. Créer un Port Group "ServersStudents" sur les hôtes ESX pour accueillir les VM. Il aura comme VLAN ID 103.

1) Aller dans le menu "Mise en réseau" dans le menu à droite.
2) Soit on supprimes le Port Group "VM network" et on recrée un Port Group "ServerStudents". Soit on modifie juste le nom et l'ID du VLAN. Pour la deuxième options, faites comme pour le point 2 et modifier le nom en plus de l'ID du VLAN.
 


## 4. Configurer le vswitch.

Nous devons dans les vswitch des ESX autoriser les trois stratégies de sécurité : 
- Mode Promiscuité
- Transmissons forgées
- Modifications MAC

// EXPLIQUER MODES ?

Pour cela, sur l'ESX : 

1) Aller dans le menu "Mise en réseau" dans le menu à droite.
2) Aller dans l'onglet "Commutateurs virtuels" et sélectionner le vswitch déjà présent de base.
3) Cliquer sur "Modifier les paramètres" et cliquer sur "Sécurité" pour dérouler les choix.
4) Accepter les trois (toutes) stratégies. Enregistrer les modifications.


<details>
<summary>  <h1>📷</h1> </summary>
<br>
<img width="1533" alt="Capture d’écran 2022-11-29 à 00 41 34" src="https://user-images.githubusercontent.com/94830560/204403741-5043e32f-c044-4435-8cc1-3c35d5995bae.png">
<br>
![204386591-8d460ae6-a4ff-4193-8dd1-c75044b1c7fa](https://user-images.githubusercontent.com/94830560/204404421-c64822ed-18a8-447d-abd0-fe8acbba26f0.png)
<br>
![204386719-cc739158-1217-4585-bd0a-f55c82a4caf1](https://user-images.githubusercontent.com/94830560/204404444-c7b2195d-e368-418e-a706-6228cc727410.png)
</details> 





# Installation d'un Domain contrôler sur un Windows Server

## Installation de la machine Windows server

On va installer notre AD sur une machine virtuelle Windows Server 2022. Pour cela : 

1) Créer une nouvelle machine virtuelle sur notre ESX. Aller dans le menu "Machines virtuelles" et cliquer sur "créer/Enregistrer une machine virtuelle".
2) Indiquer comme :
 - compatibilité : Machine virtuelle ESXi 7.0 U2
 - Famille d'OS invité : Windows
 - Version de l'OS : Microsoft Windows Server 2022 (64 bits)
3) Au suivant panel, sélectionner le datastore 3 (que nous avons créé dans un précédent labo).
4) Sélectionner ensuite le fichier .iso "SERVER_EVAL_x64FRE_en-us.iso" qui se trouve dans le datastore ISO.
5) Mettre comme paramètres de matériel virtuel : 2 CPU, 2Go de Mémoire et 60 Go de stockage. Veillez également à mettre la VM dans le réseau correct (Port Group 103).

Après avoir vérifié les paramètres vous pouvez terminer la création. Lancez la VM et fournissez-lui la langue d'installation, le format de temps et de monnaie et la disposition du clavier. Démarrez ensuite l'installation.

6) Sélectionnez l'OS Windows server 2022 standard avec "Desktop experience". Desktop experiencee nous permets d'avoir une interface graphique pour configurer notre machine.

![Capture d'écran_20221109_133810](https://user-images.githubusercontent.com/92374656/200833432-a535706a-cf41-4a3e-b78e-d28500638e55.png)

7) Lisez et acceptez les conditions d'utilisations. Choisissez "Upgrade" et sélectionnez l'emplacement d'installation de l'OS.
8) Après avoir attendu le temps d'installation, fournissez un mot de passe pour le compte administrateur de la machine.

<details>
<summary>  <h1>📷</h1> </summary>
<br>


![Capture d'écran_20221109_134814](https://user-images.githubusercontent.com/92374656/200834520-b77ee612-bab8-4e13-93b9-6e76637684dd.png)  

![Capture d'écran_20221109_132900](https://user-images.githubusercontent.com/92374656/200833413-5a53f966-b527-4373-8fe3-5d2897cf98de.png)   
**ATTENTION:**  Dans la capture c'est noté "WinClient" mais le nom est "DC-13". Ceci est une faute de notre part.  

  
![Capture d'écran_20221109_133022](https://user-images.githubusercontent.com/92374656/200833416-f30e2368-0f15-4990-b7df-3d18c6da9b2c.png)  

![Capture d'écran_20221109_133435](https://user-images.githubusercontent.com/92374656/200833417-56ad97a7-d507-4551-be21-7c36ec99181f.png)  

![Capture d'écran_20221109_133539](https://user-images.githubusercontent.com/92374656/200833419-6194a75d-bf85-4376-8ca8-37a4a17a3043.png)  

![Capture d'écran_20221109_133547](https://user-images.githubusercontent.com/92374656/200833421-eb56c203-317e-40a4-be88-f77031af5d98.png)  
  
![Capture d'écran_20221109_133615](https://user-images.githubusercontent.com/92374656/200833422-a0ecd260-5019-453e-b7dd-6aab5ee41592.png)  
  
![Capture d'écran_20221109_133658](https://user-images.githubusercontent.com/92374656/200833427-3c9bab87-f246-458c-b769-ff1eecf35cf6.png)  

![Capture d'écran_20221109_133704](https://user-images.githubusercontent.com/92374656/200833429-efa43371-e93c-4bd5-9334-f2924b147840.png)  

![Capture d'écran_20221109_133718](https://user-images.githubusercontent.com/92374656/200833430-72a6f455-ef5c-409a-a3af-c8e12278ad3f.png)  
  
![Capture d'écran_20221109_133832](https://user-images.githubusercontent.com/92374656/200833435-4901500b-c3fd-4142-b243-33820fc8462f.png)

![Capture d'écran_20221109_133844](https://user-images.githubusercontent.com/92374656/200833438-069d3ac4-09b8-4673-ad7f-d0cb8e4d57ab.png)  
 
![Capture d'écran_20221109_133902](https://user-images.githubusercontent.com/92374656/200833441-1cf8f8b5-00f3-4c26-b138-053355e1138d.png)  

![Capture d'écran_20221109_133913](https://user-images.githubusercontent.com/92374656/200833443-05bd1935-e3ff-42a2-b55f-9f63e3da7f24.png)  
  
![Capture d'écran_20221109_133920](https://user-images.githubusercontent.com/92374656/200833444-f0687ef2-3463-497a-90f0-53a535355d39.png)  

![Capture d'écran_20221109_133926](https://user-images.githubusercontent.com/92374656/200833446-41f50254-6b05-4387-9dab-c1aac89480b2.png)   

![Capture d'écran_20221109_135207](https://user-images.githubusercontent.com/92374656/200845995-5a51e272-dd9c-4740-aa99-e2f7acf5e411.png)  

![Capture d'écran_20221109_135322](https://user-images.githubusercontent.com/92374656/200845997-70cd655f-58a0-46c6-a878-17351e476e55.png)

![Capture d'écran_20221109_135654](https://user-images.githubusercontent.com/92374656/200846001-d44fd2de-67fe-4711-a6c9-c69ce4f46241.png) 

</details> 


## Configuration de la machine Windows server

Une fois l'installation terminée nous devons : 
- Changer le nom de la machine
- Modifier la date et l'heure
- Configurer l'adresse IPv4, la passerelle par défaut et le serveur DNS
- Installer VMWare Tools

### 1. Changer le nom de la machine

1) Se connecter à la machine.
2) Faire un clique-droit sur la barre de tâches et cliquer sur "System".
3) Dans "About", cliquer sur "Rename this PC"
4) Mettre le nom voulu (__rem__ : Les points ne sont pas autorisés dans les noms de PC).

<details>
<summary>  <h1>📷</h1> </summary>
<br>

</details> 

### 2. Modifier la date et l'heure

Cette étape est très importante et peut poser de gros problèmes si pas fait correctement. L'AD utilise un système de communication sécurisée avec Kerberos. Ce système utilise un "Ticket Granting Server" (TGS) qui utilise un timeout pour jeter les demandes trop anciennes (environs 5 minutes). En configurant l'heure et la date de manière différente sur les différentes machines les requêtes seront directement jetées. 

1) Dans les paramètres Windows, aller dans "Date & time".
2) Modifier le fuseau horaire selon notre choix. On devra utiliser ce même fuseau horaire pour les autres machines.

<details>
<summary>  <h1>📷</h1> </summary>
<br>

</details> 

### 3. Configurer l'adresse IPv4, la passerelle par défaut et le serveur DNS.

1) Dans les paramètres Windows, aller dans "Network and Internet".
2) Cliquer sur "Show available Networks".
3) Faire un clique-droit sur la connexion Ethernet disponible et cliquer sur "Properties".
4) Sélectionner "Internet Protocole Version 4" et cliquer sur "Properties".
// image non cachée
5) Introduire l'adresse IP en respectant le document d'adressage qui nous a été fourni.
6) Mettre comme passerelle par défaut 10.128.3.1.
7) Mettre comme premier choix de serveur DNS l'adresse localhost (127.0.0.1). On fait ça car l'AD servira de DNS pour le domaine qu'il gère.
// image non cachée

<details>
<summary>  <h1>📷</h1> </summary>
<br>
accéder aux Properties de la connexion Ethernet

</details> 

### 4. Installer VMware Tools

Nous installons VMware Tools pour améliorer les performances de la machine virtuelle.

Sur notre panneau de configuration de la VM sur l'ESX on a un message nous avertissant que les Tools e sont pas installés.
// image non cachée.

1) Cliquer sur "Actions" de ce message et cliquer sur "SE invité" et ensuite "Installer VMware Tools".
2) Sur la machine Windows server, se rendre dans l'explorateur de fichier, dans "this PC". 
3) Double-cliquer sur le drive DVD VMware Tools. Ça lancera l'installation.
4) Continuer dans l'installation et sélectionner le type d'installation **Typique**.
5) Après avoir attendu la fin de l'installation et un message de configuration, redémarrer la machine.

<details>
<summary>  <h1>📷</h1> </summary>
<br>


</details> 

# Configuration du Domain Controller


# Installation d'un Domain contrôler sur un Windows server
## Installation de la machine Windows Server
Tout d'abord, il faut créer la nouvelle VM dans laquelle il y aura Windows Server 2022 (qui servira comme AD). Pour cela, on va dans un des deux ESXi. Une fois dedans, on fait un clic droit sur **Machine virtuelle** et on clique sur **Créer/Enregistrer une VM**.
![Capture d'écran_20221109_134814](https://user-images.githubusercontent.com/92374656/200834520-b77ee612-bab8-4e13-93b9-6e76637684dd.png)  
Ensuite, on met différentes informations.
![Capture d'écran_20221109_132900](https://user-images.githubusercontent.com/92374656/200833413-5a53f966-b527-4373-8fe3-5d2897cf98de.png)   
**ATTENTION:**  Dans la capture c'est noté "WinClient" mais le nom est "DC". Ceci est une faute de notre part.  

Ensuite, quand nous devons sélectionner le stockage, on sélectionne le **Datastore 3** qui est notre espace de stockage.  
![Capture d'écran_20221109_133022](https://user-images.githubusercontent.com/92374656/200833416-f30e2368-0f15-4990-b7df-3d18c6da9b2c.png)  
Après, nous sélectionnions l'ISO du serveur. 
![Capture d'écran_20221109_133435](https://user-images.githubusercontent.com/92374656/200833417-56ad97a7-d507-4551-be21-7c36ec99181f.png)  
Nous configurons aussi les paramètres pour mettre 2CP, 2Go de mémoire et 60 Go de stockage.  
![Capture d'écran_20221109_133539](https://user-images.githubusercontent.com/92374656/200833419-6194a75d-bf85-4376-8ca8-37a4a17a3043.png)  
Pour finir, nous regardons le résumé pour voir que tout est bon. Une fois la vérification faite, nous cliquons sur **Terminer**. 
![Capture d'écran_20221109_133547](https://user-images.githubusercontent.com/92374656/200833421-eb56c203-317e-40a4-be88-f77031af5d98.png)  
La machine virtuelle se lance.  
![Capture d'écran_20221109_133615](https://user-images.githubusercontent.com/92374656/200833422-a0ecd260-5019-453e-b7dd-6aab5ee41592.png)  
Elle nous demande quelques informations de base.  
![Capture d'écran_20221109_133658](https://user-images.githubusercontent.com/92374656/200833427-3c9bab87-f246-458c-b769-ff1eecf35cf6.png)  

![Capture d'écran_20221109_133704](https://user-images.githubusercontent.com/92374656/200833429-efa43371-e93c-4bd5-9334-f2924b147840.png)  

![Capture d'écran_20221109_133718](https://user-images.githubusercontent.com/92374656/200833430-72a6f455-ef5c-409a-a3af-c8e12278ad3f.png)  
Nous sélectionnons la bonne version à installer.   
![Capture d'écran_20221109_133810](https://user-images.githubusercontent.com/92374656/200833432-a535706a-cf41-4a3e-b78e-d28500638e55.png)
Nous lisons et acceptons les conditions d'utilisation.
![Capture d'écran_20221109_133832](https://user-images.githubusercontent.com/92374656/200833435-4901500b-c3fd-4142-b243-33820fc8462f.png)

![Capture d'écran_20221109_133844](https://user-images.githubusercontent.com/92374656/200833438-069d3ac4-09b8-4673-ad7f-d0cb8e4d57ab.png)  
On choisit l'option **Upgrade**.  
![Capture d'écran_20221109_133902](https://user-images.githubusercontent.com/92374656/200833441-1cf8f8b5-00f3-4c26-b138-053355e1138d.png)  
On sélectionne l'endroit où l'on va installer l'OS.  
![Capture d'écran_20221109_133913](https://user-images.githubusercontent.com/92374656/200833443-05bd1935-e3ff-42a2-b55f-9f63e3da7f24.png)  
Puis l'installation se fait.  
![Capture d'écran_20221109_133920](https://user-images.githubusercontent.com/92374656/200833444-f0687ef2-3463-497a-90f0-53a535355d39.png)  

![Capture d'écran_20221109_133926](https://user-images.githubusercontent.com/92374656/200833446-41f50254-6b05-4387-9dab-c1aac89480b2.png)   

![Capture d'écran_20221109_135207](https://user-images.githubusercontent.com/92374656/200845995-5a51e272-dd9c-4740-aa99-e2f7acf5e411.png)  
Il nous demande de créer un utilisateur. Ici nous créons l'utilisateur **Administrator**. 
![Capture d'écran_20221109_135322](https://user-images.githubusercontent.com/92374656/200845997-70cd655f-58a0-46c6-a878-17351e476e55.png)
![Capture d'écran_20221109_135654](https://user-images.githubusercontent.com/92374656/200846001-d44fd2de-67fe-4711-a6c9-c69ce4f46241.png)  
Une fois que tout est installé, nous allons changer le nom du PC. Pour cela, nous faisons un clic droit sur la barre de tâches et nous cliquons sur **System**.  
![Capture d'écran_20221109_141221](https://user-images.githubusercontent.com/92374656/200845954-213c4399-6fdf-4aa5-a195-2aeb1526458c.png)   

Là, nous cliquons sur **Rename this PC**.  
![Capture d'écran_20221109_141231](https://user-images.githubusercontent.com/92374656/200845959-87c13c13-b1b3-438f-a76f-4174f7e354cb.png)  

![Capture d'écran_20221109_141237](https://user-images.githubusercontent.com/92374656/200845962-7c291b6c-7941-4411-92f6-3ae55c3c9d74.png)  
Là, nous changeons le nom. **ATTENTION:** nous pouvons voir ici que le nom que nous voulions mettre n'est pas valable. Pour finir, on l'a appelé DC-13.    
![Capture d'écran_20221109_141259](https://user-images.githubusercontent.com/92374656/200845965-78b9f8f0-4607-489f-8b80-cc6767dd84bf.png)

![Capture d'écran_20221109_141323](https://user-images.githubusercontent.com/92374656/200845967-bd0fa8ea-63be-47a6-841e-375c7b8d5f5c.png)  
Maintenant, nous allons changer la date et l'heure. Cette étape est importante car sans ça, les requêtes avec les TGS ne vont pas fonctionner car elles seront time out directement.  
![Capture d'écran_20221109_142043](https://user-images.githubusercontent.com/92374656/200845971-8e6a25f4-3a48-4689-9f98-1da243388410.png)

![Capture d'écran_20221109_142101](https://user-images.githubusercontent.com/92374656/200845975-4756d696-d1b4-4159-a58c-168835fd2762.png)

![Capture d'écran_20221109_142119](https://user-images.githubusercontent.com/92374656/200845977-9f157902-7611-4999-9fb6-d95fb339c0e3.png) 
Ensuite, nous allons mettre une adresse IP sur la machine. Pour cela, on va dans les paramètres et dans l'onglet **Network and Internet**.   
![image](https://user-images.githubusercontent.com/93135833/204387566-3530abc8-276e-4946-ba62-0e71cf55fb3a.png)  
On clique sur **Show available networks** et on arrive sur cette fenêtre: 
![image](https://user-images.githubusercontent.com/93135833/204387842-7191f07f-66fd-4bee-b41d-d00a028ba867.png)  
On fait un clic droit et on va dans **Properties**.  
![image](https://user-images.githubusercontent.com/93135833/204387958-21611cac-534e-4f02-985b-df08eb1276c5.png)  
Puis ici, on sélectionne le **Internet Protocol Version 4** et on clique sur **Properties**.  
![image](https://user-images.githubusercontent.com/93135833/204388155-b8fdae71-7063-4839-99fc-4caff484f8b8.png)  
Finalement, nous entrons les bonnes valeurs pour l'ip statique.  
![image](https://user-images.githubusercontent.com/93135833/204388262-52fc4484-665f-4e95-b98c-a6525604beaa.png)  
 
Maintenant, nous allons installer les VMWare Tools pour améliorer les performances de la machine virtuelle.  
![Capture d'écran_20221109_140113](https://user-images.githubusercontent.com/92374656/200846006-a98d9738-c98b-4e04-ae11-e95f24d8928c.png)  
Pour ce faire, nous avons cliqué sur la boite de dialogue en bleu disant que les VMware Tools ne sont pas installés sur cette machine.  
Sur le menu déroulant qui apparait, nous avons cliqué sur **SE invité** puis **Installer VMware Tools**.  
![Capture d'écran_20221109_140127](https://user-images.githubusercontent.com/92374656/200846007-184bdf7e-90dc-4085-ac27-77e607688f7a.png)  
Ensuite, nous retournons dans le Windows Server. Dans l'explorateur Windows, nous pouvons à présent voir que le lecteur DVD contient les VMWare Tools. Nous double cliquons sur le lecteur DVD et l'installation se lance.  

![Capture d'écran_20221109_140147](https://user-images.githubusercontent.com/92374656/200846008-4c6b9e95-3e3f-4dd1-a771-8410c147d3a8.png)  
Une boite de dialogue s'ouvre, nous souhaitant la bienvenue. Nous cliquons sur **Suivant**.  

![Capture d'écran_20221109_140232](https://user-images.githubusercontent.com/92374656/200846011-ff2cd7aa-d69e-4161-8e7f-426ccd2eecb2.png)  
Nous sélectionnons l'installation **typique** car c'est celle qui est conseillé. Puis, nous cliquons sur **Suivant**.  

![Capture d'écran_20221109_140308](https://user-images.githubusercontent.com/92374656/200846012-f52bfb9b-6027-4bb5-b154-ece9a163bdc3.png)  
L'installation se fait.  

![Capture d'écran_20221109_140331](https://user-images.githubusercontent.com/92374656/200846015-b0a36645-e656-419e-8348-1f5571a37425.png)  
Et avec de la chance, tout se passe bien et l'installation se termine.  
![Capture d'écran_20221109_140436](https://user-images.githubusercontent.com/92374656/200846016-18c693aa-76af-4877-a580-83e99d005def.png)  
Pour finir, nous redémarrons le système pour que les modifications puissent s'appliquer.  
![Capture d'écran_20221109_140443](https://user-images.githubusercontent.com/92374656/200846018-58a0ceb0-5b5b-488e-b20e-564ad0386dd1.png)

## 3. Configuration d’un Domain Controller sur Windows Server

Après l'installation du serveur Windows, nous devons configurer le contrôleur de domaine.  

![image](https://user-images.githubusercontent.com/71373221/204136610-d918ec4c-a12b-4d66-a609-07ce5fe89af7.png)

2

![image](https://user-images.githubusercontent.com/71373221/204136676-0ae88007-d07f-404b-bbe8-f2567eb4bafb.png)

3

![image](https://user-images.githubusercontent.com/71373221/204136692-acb078b6-d1e5-47ce-a5da-7b09bb455d6e.png)

4

![image](https://user-images.githubusercontent.com/71373221/204136707-b91cce7e-f0e4-4b17-ac68-8ee08a985ef5.png)

5

![image](https://user-images.githubusercontent.com/71373221/204136712-0d8e2e31-0aaf-446b-9bcf-42c19d8cf432.png)

6

![image](https://user-images.githubusercontent.com/71373221/204136723-1a6d8563-a052-46d9-b4b1-aa6b778cc1f2.png)

7

![image](https://user-images.githubusercontent.com/71373221/204136736-7076a015-88fd-4e5f-915b-df70e7cbd55c.png)

8

![image](https://user-images.githubusercontent.com/71373221/204136749-9ec639ae-cf05-402b-a326-7328e351aed2.png)

9

![image](https://user-images.githubusercontent.com/71373221/204136753-ed32585f-9216-4fe3-a924-e87eecab6077.png)

Promouvoir le serveur en tant que domain controller :

![image](https://user-images.githubusercontent.com/71373221/204136764-1d3ab927-5d47-409b-8df7-73c4a6994a9d.png)

11

![image](https://user-images.githubusercontent.com/71373221/204136777-ec38568e-485a-4729-8eeb-3d8126e3bce2.png)

12

![image](https://user-images.githubusercontent.com/71373221/204136813-41b51d64-68a0-46d9-88e2-ae448e229dc1.png)

Redemarrer le serveur


13. Testez pour vérifier l'installation du contrôleur de domaine. On peut voir que les tests sont passés et que donc, tout est bien configuré.


![image](https://user-images.githubusercontent.com/71373221/204136822-ecffaefe-32b6-44aa-a9e3-39a0bed63331.png)

14

![image](https://user-images.githubusercontent.com/71373221/204136834-2bb1f21a-81b3-4e12-8fbd-61c44b703477.png)

15.
## 4. Gestion de l'AD avec la console ADUC
 Gestion de l'AD, ajout des nouvelles OU (utilisateurs, groupes, ordinateurs)

![image](https://user-images.githubusercontent.com/71373221/204136841-36670706-64d1-46df-b202-18fdecfade2f.png)

16

![image](https://user-images.githubusercontent.com/71373221/204136857-bf204572-a307-4e7a-89cc-11d7702d6f61.png)

17

![image](https://user-images.githubusercontent.com/71373221/204136869-66994b97-0a48-4379-9a4b-06cad60aa931.png)

18

![image](https://user-images.githubusercontent.com/71373221/204136875-a0b685c3-e02a-4aa1-b8a8-f0dbd961f60e.png)

19

![image](https://user-images.githubusercontent.com/71373221/204136882-8162295a-266e-43d1-8c0a-5a69b6b4642d.png)

20. Création d'un utilisateur dans l'OU

![image](https://user-images.githubusercontent.com/71373221/204136886-f57b2670-117f-4672-a705-a31471aae8d6.png)

21

![image](https://user-images.githubusercontent.com/71373221/204136894-8fcb310b-244f-49a2-ace5-f28f5adaa1d2.png)

22.Création d'un groupe

![image](https://user-images.githubusercontent.com/71373221/204136904-53df71ae-8a2c-435c-961c-69ac6f818678.png)

23

![image](https://user-images.githubusercontent.com/71373221/204136910-681c4d0f-9ea1-47f3-8870-6701af928557.png)

24. Ajout de notre utilisateur dans le groupe 

![image](https://user-images.githubusercontent.com/71373221/204136917-330c8676-eb33-4cc5-b829-87560dcc2e2f.png)

25

![image](https://user-images.githubusercontent.com/71373221/204136938-bd267111-8aa1-4ba1-88d2-61742e581c0a.png)

26

![image](https://user-images.githubusercontent.com/71373221/204136949-737f0a5f-0c76-417d-9a46-63d83d8e464a.png)

_A. Ikram, B. Jarod, D. Alexandre et K. Kevin_