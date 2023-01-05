# Labo 3

Le but du labo est de créer et paramétrer un répertoire partagé sur un SAN à l'aide du logiciel TrueNAS et d'ensuite lier nos ESX à ce répertoire partagé. Si certains principes vous sont étranges n'hésitez pas à consultez les rapports des labos précédents et la page des synthèses. Une autre rapport du labo 1 est disponible [ici](https://github.com/AlexandreDoneux/Wiki-TP-Admin3/wiki/TP1-:-Installation-et-découverte-de-l'hyperviseur-ESXi). Il est plus complet et explique également certains principes en plus.  La page des [synthèses](https://github.com/JarodEphec/AdminReseauNotes/wiki/Synthèses) sera complété petit à petit par chaque membre.

## 1. Désactiver DRS et HA sur le cluster
Pour faire ceci, nous avons cliqué sur le cluster puis dans Configure et puis nous avons dû aller dans DRS et HA et entrer en mode d'édition pour les désactiver.
<img width="1440" alt="Capture d’écran 2022-10-25 à 17 17 56" src="https://user-images.githubusercontent.com/92374656/198550530-1fe35cd3-9508-4bd0-8699-5c1126d01b28.png">
<img width="863" alt="Capture d’écran 2022-10-25 à 17 18 23" src="https://user-images.githubusercontent.com/92374656/198550483-47bd7ee5-48c8-430b-a6aa-ee7ff7d79b1e.png">
<img width="861" alt="Capture d’écran 2022-10-25 à 17 19 02" src="https://user-images.githubusercontent.com/92374656/198550418-7f38f662-4714-43cf-af3d-4539e52341b3.png">

## 2. Création du Volume
On s'est rendu sur **truenas.ephec-ti.labo** et nous nous sommes connectés.  
Une fois dans TrueNAS, on a été dans Storage>Pools et puis on clique sur les 3 petits points à droite du SAN_Students et finalement on clique sur **Ajouter un Zvol**.  
On indique le nom de la datastore et on dit qu'on veut 250Go. On laisse le reste par défaut.
![image](https://user-images.githubusercontent.com/71373221/198557694-0ab03bd0-5fd7-4fc5-8889-eb86581fb082.png)

## 3. Configurer les paramètres d’authentification CHAP
On clique sur **Sharing>Block Shares (iSCSI)**.   
![image](https://user-images.githubusercontent.com/71373221/198557789-a6e5ede9-de6a-44cf-860b-14ffdfbf88b6.png)  
On va dans les **Authorized Access**. On clique dessus et on fait ADD.  
Là on note le **GROUP ID** ainsi que le **USER ID** et on choisi un mot de passe.  
![image](https://user-images.githubusercontent.com/71373221/198557749-381fd940-4e0b-404a-80cb-d8907e969937.png)

## 4. Lier les paramètre d’authentification avec les objets commun aux autres groupes
On va dans **Sharing>Block Shares (iSCSI)>Targets** et on clique sur ADD.  
On indique le nom de la target, le GROUP ID (qui est le même qu'avant) et on choisit la méthode d’authentification qui est CHAP.  
![image](https://user-images.githubusercontent.com/71373221/198557849-1d1c68fe-c336-415b-bd64-f8d5abcb6bdd.png)
## 5. Ajoutez le Volume à partager
On va dans **Sharing>Block Shares (iSCSI)>Extents** et on clique sur ADD.
On le configure ainsi:  
![image](https://user-images.githubusercontent.com/71373221/198558007-a6f5adc1-5857-4d76-92f7-814ddbb93192.png)  
![image](https://user-images.githubusercontent.com/71373221/198558074-82569d4c-96e0-4e98-acb3-7c57991ef422.png)  
En disant que le RPM est de 10 000 et comme **Device** on crée celui qu'on a crée plus tôt.

## 6. Lier ce volume au point d’entrée et paramètres d’authentification via votre target
Finalement, on va dans **Sharing>Block Shares (iSCSI)>Associated Targets** et on clique sur ADD.  
On indique tout ce qu'on a fait précédemment comme suit:  
![image](https://user-images.githubusercontent.com/71373221/198558116-549adf67-f768-429e-b9ef-26f43fd5fdf1.png)  

## 7. Configurer les hôtes dans vCenter
On a été sur le vCenter: https://vcenter.ephec-ti.lab  
On va dans les hôtes (un par un) et on va dans **Configure>Storage>Storage Adapter** et on ajoute un nouvel adaptateur iSCI en cliquant sur **ADD SOFTWARE ADAPTER**  
![image](https://user-images.githubusercontent.com/71373221/198558193-fdc5cd62-56d9-45a3-9d3f-0bb7f0bdae58.png)  
![image](https://user-images.githubusercontent.com/71373221/198558250-2eceeb6f-f4a8-4011-b61c-3bc822e7c09a.png)  
Ensuite, on va dans l'onglet **Properties** et on configure le tout pour le connecté avec le TrueNAS.  
![image](https://user-images.githubusercontent.com/71373221/198558448-397a7359-bb47-47b1-b6de-e131bfb14938.png)  
Puis, on passe à l'onglet suivant qui se nomme **Dynamic discovery** et on ajoute le serveur en inscrivant le FQDN suivant : **truenas.san.ephec-ti.labo**. On regarde aussi si le port est bien le **3260**.   

![image](https://user-images.githubusercontent.com/71373221/198558508-e6ea02eb-4ffc-4e4d-81cb-262e269d6c1f.png)  

**ATTENTION:** Nous avons eu un problème à cause de la **Dynamic Discovery**. Nous avons dû l'ajouter manuellement car sinon la connexion à truenas ne s'effectuait pas.  
![image](https://user-images.githubusercontent.com/93135833/201533659-d10a63de-41e2-47ae-9e9c-300334abe09f.png)

![image](https://user-images.githubusercontent.com/93135833/200171920-c046a08d-99b3-43dd-93ce-943232634ed5.png)
![image](https://user-images.githubusercontent.com/93135833/200171928-bf9a0350-bbb5-4601-a287-5cb1dc8cd6e6.png)

Pour nous créons la base de données pour le premier hôte. On va du coup sur l'hôte, puis dans **Actions>Storage>New Datastore**.   
![image](https://user-images.githubusercontent.com/71373221/198750472-db900d4d-7386-4adc-a415-d7e30aeca39d.png)
Pour la configuration, on choisi juste le type VMFS et on choisi le disque qu'on a créé juste avant. Pour le LUN ID, on a choisi LUN13 vu qu'on est l'équipe L1-3. Pour le reste, on laisse les options par défaut.
![image](https://user-images.githubusercontent.com/71373221/198750511-cfd4c78c-c0c5-4150-a63a-6e128fda0d68.png)

Finalement, il faut configurer le vMotion. Cela va permettre de pouvoir partager des disques durs en réseau. Pour faire cela, on va sur l'hôte, puis dans **Configure>Networking VMkernel adapters**.  

![image](https://user-images.githubusercontent.com/71373221/198750683-b3a6b350-bdb6-4329-b226-00a908cf83ce.png)

![image](https://user-images.githubusercontent.com/71373221/198750727-bbb5713f-643d-47a0-aa05-6ef6dc7e9a3f.png)  
On fait pareil avec le deuxième hôte.
![image](https://user-images.githubusercontent.com/71373221/198750833-db0ec8d3-777f-4319-bc06-e43f4dc08c92.png)

Pour tester la migration, on va créer une nouvelle VM comme vu dans le labo 1. 

![image](https://user-images.githubusercontent.com/71373221/198752332-0e56d86b-ee4c-4c21-96b2-e9753b2d0fa8.png)

![image](https://user-images.githubusercontent.com/71373221/198752290-5681fbaa-00cd-4e2e-9e03-c82ddff23de4.png)

Installer ensuite centOS sur la VM (cf labo 1)

Finalement, on peut procéder à la migration. On fait un clic droit donc sur la VM qu'on vient de créer et on va dans l'option **Migrate**.  

![image](https://user-images.githubusercontent.com/71373221/200161193-897045cf-5ca7-48e6-a283-1703188d4a4d.png)  
On choisit l'option **Change compute resource only**. Cela veut dire qu'on va migrer la VM de place d'un hôte vers un autre hôte.  
![image](https://user-images.githubusercontent.com/71373221/200161198-cadee03d-fc18-403b-9ca1-344218fde21e.png)  
On sélectionne l'autre machine.  
![image](https://user-images.githubusercontent.com/71373221/200161202-567c9b85-ca6a-4e3b-b813-862b0313d2ba.png)  
Pour le reste, nous  laissons par défaut.  
![image](https://user-images.githubusercontent.com/71373221/200161206-720f19db-e4b5-4037-a341-230a33b9c635.png)

![image](https://user-images.githubusercontent.com/71373221/200161212-fef3e4dc-e31d-4442-82c4-1a082a853558.png)

![image](https://user-images.githubusercontent.com/71373221/200161219-658de9ac-df3a-40b0-aa08-1c3c368c17f4.png)  
Pour comprendre ce que nous faisons, vous pouvez voir ceci comme étant un camion avec une remorque et ce que nous venons de faire va changer, pour la remorque, de camion.  
![image](https://user-images.githubusercontent.com/71373221/200161270-e89fcae0-dc03-46b6-899b-9b4324eab230.png)  

On voit ici que la VM est déplacée sans interruption.  

_A. Ikram, B. Jarod, D. Alexandre et K. Kevin_











 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


 

 

 

 

 

 

 

 

 

 

 

 

 

 
 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


