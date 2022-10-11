# Windows/macOS

Nous avons télécharger le client depuis ce [lien](https://openvpn.net/community-downloads/).

Nous avons installé le programme et nous somme rendue dans la partie fichier pour y placer le .ovpn et avons introduit les informations de connexion (utilisateur et mot de passe).

# Linux

Nous avons installé le paquet `openvpn` depuis le gestionnaire de paquet de notre distribution.

Une fois installé nous avons utilisé cette commande pour nous connecter au serveur VPN: 
```
openvpn --config /chemin/vers/le/fichier.ovpn --auth-user-pass
```
L’argument `config` nous permet d'utiliser le fichier `.ovpn` et `auth-user-pass` de préciser un nom d'utilisateur et un mot de passe pour la connexion.

_Jarod Boulanger-Flémal et Kevin Keurvels_