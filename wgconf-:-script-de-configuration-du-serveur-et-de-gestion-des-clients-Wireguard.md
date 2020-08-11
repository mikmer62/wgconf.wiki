Ce script bash a pour objet de configurer et de gérer les clients Wireguard sur un serveur Linux.

Accéder au source du script : [wgconf](https://github.com/mikmer62/wgconf)

## Pré-requis
Il faut :
- disposer d'un petit serveur Linux et d'un accès fibre optique : c'est indispensable pour avoir un débit correct.
- avoir un accès root (de préférence) ou au minimun un accès utilisateur permettant d'émettre des commandes sudo
- avoir une adresse IPv4 fixe
- avoir un accès root ou un utilisateur avec privilège sudo

Le script n'a été testé que sous Ubuntu 20.04, mais devrait pouvoir être testé sous d'autres versions ou OS de Linux.

Le retour utilisateurs permettra de mettre à jour le tableau de compatibilité.

## Installation Wireguard
L’installation de Wireguard est très simple. La page d’installation décrit le process pour toutes les plateformes.

[Consulter la page d’installation Wireguard](https://www.wireguard.com/install/)

Les commandes d’installation de paquets ci-dessous doivent être adaptées pour votre distribution Linux.

En premier lieu, commencer par les commandes traditionnelles de mise à jour système :
```Shell
sudo apt update
sudo apt upgrade
```
puis installer le paquet Wireguard :
```Shell
sudo apt install wireguard
```
Créer le répertoire de travail de Wireguard :
```Shell
sudo mkdir /etc/wireguard
```
Installer également le paquet qrencode :
```Shell
sudo apt install qrencode
```
#### Accès root
Si on dispose d’un accès root, cela évite les commandes `sudo …`.

La commande `sudo ./wgconf` utilisée ci-après peut être simplement remplacée par wgconf si on ajoute /etc/wireguard dans la variable PATH :

Ajout temporaire :
```Shell
export PATH=$PATH:/etc/wireguard
```
Ajout définitif :
```Shell
# Aller dans le répertoire d'accueil :
cd
# puis ajouter à la fin du fichier .bashrc :
export PATH=$PATH:/etc/wireguard
```

## Redirection des IPv4
Il faut s’assurer que les IPv4 peuvent être redirigées vers le tunnel Wireguard.

Modifier le fichier /etc/sysctl.conf et modifier la ligne pour enlever le # de début de ligne s'il est présent :

```Shell
net.ipv4.ip_forward=1
```
La modification peut être faite automatiquement avec la commande :
```Shell
sudo sed -i -r -e 's/#{1,}?net.ipv4.ip_forward ?= ?(0|1)/net.ipv4.ip_forward = 1/g' /etc/sysctl.conf
```
Dans les deux cas (modification manuelle ou automatique du fichier), forcer la prise en compte de la modification :
```Shell
sudo sysctl -p
```

## Configuration Wireguard
Télécharger le script de configuration et de gestion des utilisateurs Wireguard (wgconf) dans /etc/wireguard
```Shell
cd /etc/wireguard
sudo wget https://raw.githubusercontent.com/mikmer62/wgconf/master/wgconf
sudo chmod +x wgconf
```

## Utilisation wgconf
Pour obtenir une aide sur les commandes, taper :
```Shell
sudo ./wgconf ?
USAGE
    wgconf <option> [<byip>] [nom_du_client]
    Le nom du client  ne doit pas contenir d'espace
OPTIONS
    init                          : Initialise les paramètres du serveur VPN
    addcli nom_du_client          : Ajoute le client nom_du_client
    delcli nom_du_client          : Supprime le client nom_du_client
    listcli                       : Affiche la liste des clients
    listcli byip                  : Affiche la liste des clients triée par IP VPN
    listkeys                      : Affiche la liste des clé publiques et privées
    showcli nom_du_client         : Affiche le fichier de configuration du client
    showqrcode nom_du_client      : Affiche le qrcode du client
    sendconf nom_du_client email  : Envoie les fichiers de configuration à l'adresse email
    restart                       : Redémarre le serveur Wireguard
    raz                           : Supprime tous les clients et la configuration
```

## Initialisation
Lors de la première utilisation, il faut initialiser les fichiers de configuration.

La commande d'initialisation est : 
```Shell
sudo ./wgconf init
```
wgconf propose des valeurs par défaut pour chaque paramètre qu'il suffit normalement de valider. A l'issue de cette commande, seront créés dans le réperoire  `/etc/wireguard` :
- les fichiers :
  - `wgconf.params` qui contient les paramètres système de configuration du sreveur VPN
  - `wg0.conf` qui contiendra la définition du serveur et des clients Wireguard
- les répertoires :
  - `/etc/wireguard/keys` qui contiendra les clés privées et publiques du serveur et des clients
  - `/etc/wireguard/conf` qui contiendra les fichiers de configuration des clients
  - `/etc/wireguard/qrcode` qui contiendra les qrcodes des clients en format jpg

**Les fichiers `wgconf.params` et `wg0.conf` ne doivent pas être supprimés ni modifiés.**

## Ajout d'un nouveau client
Pour ajouter un nouveau client, il suffit de taper :
```Shell
sudo ./wgconf addcli nom_du_client
```
Le nom du client ne doit pas contenir d’espace. Après la création du client, le qrcode du nouveau client s’affiche.

Le nombre de clients est limité à 254. Sur un VPN personnel, ça semble raisonnable !

Les fichiers suivants seront créés :
```Shell
/etc/wireguard/keys/nom_du_client_private_key
/etc/wireguard/keys/nom_du_client_public_key
/etc/wireguard/conf/nom_du_client.conf
/etc/wireguard/qrcode/nom_du_client.jpg
```
Le fichier `/etc/wireguard/wg0.conf` sera mis à jour avec le nouveau client.

## Suppression d'un client
Il est possible de supprimer un client en tapant :
```Shell
sudo ./wgconf delcli nom_du_client
```
Tous les fichiers associés (clés, configuration, qrcode) seront supprimés et l’adresse IP de ce client sera réutilisée pour un autre client.

Le client sera supprimé du fichier `/etc/wireguard/wg0.conf` et évidemment, le client ne pourra plus utiliser le VPN.

## Liste des clients
On peut obtenir la liste des clients gérés en tapant :
```Shell
sudo ./wgconf listcli
```
ou
```Shell
sudo ./wgconf listcli byip
```
La liste affiche le nom et l’adresse IP au sein du VPN des clients. Avec l’option “byip”, la liste est triée sur les adresses internes du VPN.

## Liste des clés privées et publiques
On peut obtenir la liste des clés privées et publiques du serveur VPN (wgserver) et des clients en tapant :
```Shell
sudo ./wgconf listkeys
```
Attention, ces clés permettent d’effectuer le cryptage et ne doivent pas être révélées en dehors des qrcodes et des fichiers de configuration.

## Affichage d’un fichier de configuration client
Pour mémoire, le fichier de configuration du client se trouve dans le répertoire conf :
```Shell
/etc/wireguard/conf/nom_du_client.conf
```
Il est possible d’afficher le contenu de ce fichier en tapant :
```Shell
sudo ./wgconf showcli nom_du_client
```

## Affichage d’un qrcode client
Pour mémoire, le qrcode du client se trouve dans le répertoire qrcode :
```Shell
/etc/wireguard/qrcode/nom_du_client.jpg
```
Il est possible de l’afficher à l’écran en tapant :
```Shell
sudo ./wgconf showqrcode nom_du_client
```

## Envoi des fichiers de configuration client par mail
Cette option nécessite que le package `mutt` soit installé et configuré.

Pour envoyer les fichiers de configuration, taper :
```Shell
sudo ./wgconf sendconf nom_du_client email@mail.fr
```
Le fichier nom_du_client.conf et le qrcode nom_du_client.jpg sont envoyés en pièces jointes à l'adresse mail spécifiée.


## Redémarrage du serveur Wireguard
On peut redémarrer le serveur en tapant :
```Shell
sudo./wgconf restart
```

Cette option est toutefois superflue : le redémarrage du serveur est inclus dans les options `addcli` et `delcli`.


## Suppression de la configuration complète (clients et serveur compris)
wgconf permet enfin de supprimer tous les fichiers de configuration et d’arrêter le serveur Wireguard avec la commande :
```Shell
sudo ./wgconf raz
```
Cette commande supprime définitivement le fichier de paramètres système et tous les fichiers clients. Elle arrête également Wireguard.

## Source du script
Accéder au source du script : [wgconf](https://github.com/mikmer62/wgconf)

## Compatibilité

| Système                      | ? |
| ---------------------------- | - |
| Ubuntu 16.04                 | :question: |
| Ubuntu 18.04                 | :question: |
| Ubuntu 20.04 (Focal Fossa    | :white_check_mark: |
| Raspbian 10 (Buster)         | :white_check_mark: |

## A faire

- [ ] Support IPv6
- [ ] Vérification avec firewall
- [ ] Vérification et support autres OS

## Auteur
Michel MERCIER

## Licence
Distribution open source mise à disposition sous licence MIT.

https://github.com/mikmer62/wgconf

[Voir la licence](Licence.md)
