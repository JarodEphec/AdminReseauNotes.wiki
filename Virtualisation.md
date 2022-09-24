# Installation des deux machines virtuelles
![image](https://user-images.githubusercontent.com/93135833/192105915-faaa00d5-4c8b-4947-bf05-998681040dac.png)
# Configurez le vswitch de votre hyperviseur afin d’avoir deux ports groups (VLANs)
Pour cela, nous allons dans l'onglet "Mise en réseau" -> "Commutateurs virtuels" -> "Ajouter un commutateur standard". Là, on en a créé 2: "vlan_serveurs" contenant le serveur WEB et un "vlan_ordis" contenant l'ordinateur de l'utilisateur.
![image](https://user-images.githubusercontent.com/93135833/192103268-cd3c00ad-59f9-495a-99dc-f3863b9a1aa6.png)

![image](https://user-images.githubusercontent.com/93135833/192103010-97c819a5-b146-4c52-bbc4-9258d43b9fdf.png)

# Créez une troisième machine virtuelle qui servira de routeur entre ces deux ports groups
Même procédure que pour les deux d'en haut pour créer la machine virtuelle. Une fois que c'est fait, on va pouvoir tout configurer.  
Tout d'abord, on installe le package **dhcp**.
# Déplacez votre client dans un des port group

# Déplacez votre serveur web dans l’autre port group

# Assurez vous que vous pouvez afficher la page web du serveur depuis le client

# Documentez votre infrastructure (cf. ci-dessous)

