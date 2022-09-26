# Installation des deux machines virtuelles
![image](https://user-images.githubusercontent.com/93135833/192105915-faaa00d5-4c8b-4947-bf05-998681040dac.png)
# Configurez le vswitch de votre hyperviseur afin d’avoir deux ports groups (VLANs)
Pour cela, nous allons dans l'onglet "Networking" -> "Add port group".  
![image](https://user-images.githubusercontent.com/93135833/192368579-b7af9a4f-bc33-488d-8834-0b8fe272f7be.png)  
Là, on en a créé 2 VLANS: 
- "serveurs" avec comme ID 10 contenant le serveur WEB  
![image](https://user-images.githubusercontent.com/93135833/192369324-f659e9f0-b516-45bd-abeb-8ae00b0dd62b.png)
- "ordinateurs" avec comme ID 20 contenant l'ordinateur de l'utilisateur  
![image](https://user-images.githubusercontent.com/93135833/192369398-7c7fa898-b773-438d-9bbf-391b497460b3.png)

ATTENTION: Sur les captures, c'est en rouge car nous les avons déjà créé.
# Créez une troisième machine virtuelle qui servira de routeur entre ces deux ports groups
Même procédure que pour les deux d'en haut pour créer la machine virtuelle. Une fois que c'est fait, on va pouvoir tout configurer.  
Tout d'abord, on met les commandes suivantes pour pouvoir activer le routage sur la machine:
-  net.ipv4.ip_forward = 1 dans le fichier se trouvant "/etc/sysctl.conf"
- sysctl -p /etc/sysctl.conf
- service network restart

Une fois arrivé ici, le routage est actif, ce qui veut dire que la machine peut fonctionner "comme un routeur".

# Déplacez votre client dans un des port group
Pour cela, il suffit d'aller dans les paramètres de la machine client et de spécifier dans quel VLAN se trouve la machine:  
- ![image](https://user-images.githubusercontent.com/93135833/192370335-41341b0d-5829-417a-804e-884f55975e82.png)
- ![image](https://user-images.githubusercontent.com/93135833/192370375-f518c16e-e325-4bb4-811d-57bab48ae318.png)
# Déplacez votre serveur web dans l’autre port group
Pour cela, il suffit d'aller dans les paramètres de la machine serveur web et de spécifier dans quel VLAN se trouve la machine:  
- ![image](https://user-images.githubusercontent.com/93135833/192370108-1df7a86e-7ec4-4929-873e-6a5ab76d0a5f.png)
- ![image](https://user-images.githubusercontent.com/93135833/192370171-8377870a-6d0f-4c50-9d4f-e9223b658580.png)  
# Assurez vous que vous pouvez afficher la page web du serveur depuis le client
![image](https://user-images.githubusercontent.com/93135833/192371645-78dbdd39-cb25-4d4e-988c-edd4b94a044f.png)  
ATTENTION: À la fin de tout, il faut tout redémarrer.


