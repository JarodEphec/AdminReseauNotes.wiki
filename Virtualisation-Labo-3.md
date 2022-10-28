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

 

  

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


 

 

 

 

 

 

 

 

 

 

 

 

 

 
 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 


