Photos:

Contenu:
# Labo 3

## 1. Désactiver DRS et HA sur le cluster
Pour faire ceci, nous avons cliqué sur le cluster puis dans Configure et puis nous avons dû aller dans DRS et HA et entrer en mode d'édition pour les désactiver.
<img width="1440" alt="Capture d’écran 2022-10-25 à 17 17 56" src="https://user-images.githubusercontent.com/92374656/198550530-1fe35cd3-9508-4bd0-8699-5c1126d01b28.png">
<img width="863" alt="Capture d’écran 2022-10-25 à 17 18 23" src="https://user-images.githubusercontent.com/92374656/198550483-47bd7ee5-48c8-430b-a6aa-ee7ff7d79b1e.png">
<img width="861" alt="Capture d’écran 2022-10-25 à 17 19 02" src="https://user-images.githubusercontent.com/92374656/198550418-7f38f662-4714-43cf-af3d-4539e52341b3.png">

## 2. Création du Volume
On s'est rendu sur **truenas.ephec-ti.labo** et nous nous sommes connectés.  
Une fois dans TrueNAS, on a été dans Storage>Pools et puis on clique sur les 3 petits points à droite du SAN_Students et finalement on clique sur **Ajouter un Zvol**.  
On indique le nom de la datastore et on dit qu'on veut 250Go. On laisse le reste par défaut.

## 3. Configurer les paramètres d’authentification CHAP
On clique sur **Sharing>Block Shares (iSCSI)**.  
On va dans les **Authorized Access**. On clique dessus et on fait ADD.  
Là on note le **GROUP ID** ainsi que le **USER ID** et on choisi un mot de passe.

## 4. Lier les paramètre d’authentification avec les objets commun aux autres groupes
On va dans **Sharing>Block Shares (iSCSI)>Targets** et on clique sur ADD.  
On indique le nom de la target, le GROUP ID (qui est le même qu'avant) et on choisit la méthode d’authentification qui est CHAP.  

## 5. Ajoutez le Volume à partager
On va dans **Sharing>Block Shares (iSCSI)>Extents** et on clique sur ADD.
On le configure ainsi:  

En disant que le RPM est de 10 000 et comme **Device** on crée celui qu'on a crée plus tôt.

## 6. Lier ce volume au point d’entrée et paramètres d’authentification via votre target
Finalement, on va dans **Sharing>Block Shares (iSCSI)>Associated Targets** et on clique sur ADD.  
On indique tout ce qu'on a fait précédemment comme suit:  

## 7. Configurer les hôtes dans vCenter
On a été sur le vCenter: https://vcenter.ephec-ti.lab  
On va dans les hôtes (un par un) et on va dans **Configure>Storage>Storage Adapter** et on ajoute un nouvel adaptateur iSCI en cliquant sur **ADD SOFTWARE ADAPTER**  

Ensuite, on va dans l'onglet **Properties** et on configre le tout pour le connecté avec le TrueNAS.  

Puis, on passe à l'onglet suivant qui se nomme **Dynamic discovery** et on ajoute le serveur en inscrivant le FQDN suivant : **truenas.san.ephec-ti.labo**. On regarde aussi si le port est bien le **3260**.  


![image](https://user-images.githubusercontent.com/71373221/198557694-0ab03bd0-5fd7-4fc5-8889-eb86581fb082.png)
![image](https://user-images.githubusercontent.com/71373221/198557749-381fd940-4e0b-404a-80cb-d8907e969937.png)
![image](https://user-images.githubusercontent.com/71373221/198557789-a6e5ede9-de6a-44cf-860b-14ffdfbf88b6.png)
![image](https://user-images.githubusercontent.com/71373221/198557849-1d1c68fe-c336-415b-bd64-f8d5abcb6bdd.png)
![image](https://user-images.githubusercontent.com/71373221/198558007-a6f5adc1-5857-4d76-92f7-814ddbb93192.png)

![image](https://user-images.githubusercontent.com/71373221/198558074-82569d4c-96e0-4e98-acb3-7c57991ef422.png)
![image](https://user-images.githubusercontent.com/71373221/198558116-549adf67-f768-429e-b9ef-26f43fd5fdf1.png)
![image](https://user-images.githubusercontent.com/71373221/198558148-cc6b7ddd-4ab5-43a3-8f04-81f788f75788.png)

  
![image](https://user-images.githubusercontent.com/71373221/198558193-fdc5cd62-56d9-45a3-9d3f-0bb7f0bdae58.png)
![image](https://user-images.githubusercontent.com/71373221/198558250-2eceeb6f-f4a8-4011-b61c-3bc822e7c09a.png)
![image](https://user-images.githubusercontent.com/71373221/198558314-8ecd60a7-5b6f-44a5-b81b-c88d725317bb.png)
![image](https://user-images.githubusercontent.com/71373221/198558374-b39822b4-6af5-45ae-ac2b-cf4779cc76af.png)
![image](https://user-images.githubusercontent.com/71373221/198558411-c7f5a2cf-a276-4a19-b172-318d2d6e3306.png)
![image](https://user-images.githubusercontent.com/71373221/198558448-397a7359-bb47-47b1-b6de-e131bfb14938.png)
![image](https://user-images.githubusercontent.com/71373221/198558482-65ea59ca-45c3-4957-bbad-a4b94a77a89d.png)
![image](https://user-images.githubusercontent.com/71373221/198558508-e6ea02eb-4ffc-4e4d-81cb-262e269d6c1f.png)


![image](https://user-images.githubusercontent.com/71373221/198558552-9602070d-6140-4643-90e4-548c73fb7bfc.png)





 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


 

 

 

 

 

 

 

 

 

 

 

 

 

 
 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


