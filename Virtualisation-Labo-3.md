Photos:


Contenu:
# Labo 2

## 1. Désactiver DRS et HA sur le cluster
Pour faire ceci, nous avons cliqué sur le cluster puis dans Configure et puis nous avons dû aller dans DRS et HA et entrer en mode d'édition pour les désactiver.
## 2. Création du Volume
On s'est rendu sur trunas.ephec-ti.be et nous nous sommes connectés.  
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
