---
title: Premier démarrage
sidebar_position: 2
---

Pour relier un MiniPock flashé au PC : alimentation, réglages réseau du robot, installation de l'environnement sur le PC, puis vérification de la liaison.

## Ce qu'il faut

- un MiniPock dont les deux cartes sont flashées (stack applicative et stack moteur) ;
- une batterie 4S chargée ;
- un câble micro-USB pour la console série du robot ;
- un réseau Wi-Fi en WPA2 personnel (clé partagée) avec un serveur DHCP ; le PC doit être sur le même réseau ;
- un PC sous Linux avec Docker et Docker Compose.

## Comment le robot se connecte

Au démarrage, la stack applicative lit ses réglages dans sa mémoire flash, rejoint le réseau Wi-Fi et obtient son adresse IP par DHCP. Elle cherche ensuite l'agent micro-ROS qui tourne sur le PC, en UDP sur le port 8888 de l'adresse réglée comme « IP de l'agent ». Une fois l'agent trouvé, les topics du robot apparaissent côté PC sous son namespace.

Quatre réglages sont stockés dans la flash :

| Réglage | Rôle | Valeur par défaut |
| --- | --- | --- |
| SSID et mot de passe | Réseau Wi-Fi à rejoindre | valeurs compilées dans le firmware |
| Canal | Canal Wi-Fi, facultatif | aucun (tous les canaux) |
| IP de l'agent | Adresse IP du PC qui fait tourner l'agent micro-ROS | `192.168.1.3` |
| Namespace | Préfixe de tous les topics du robot | `minipock_0` |

Le domaine ROS (`ROS_DOMAIN_ID`) vaut 10. Il est fixé à la compilation du firmware et ne se règle pas depuis le robot : le PC doit utiliser le même.

Les réglages ne sont relus qu'au démarrage : après une modification, il faut redémarrer le robot.

## Mettre le robot sous tension

Brancher la batterie 4S et mettre le robot sous tension. La LED de la carte Zest_Core_STM32H753ZI s'allume fixe tant que le robot n'a pas d'adresse IP, puis clignote à 1 Hz une fois connecté au Wi-Fi.

## Régler le robot par la console série

La console sert au premier réglage, quand le robot ne connaît pas encore le réseau.

1. Relier le robot au PC avec le câble micro-USB.
2. Ouvrir un terminal série à 115200 bauds sur le port qui apparaît, par exemple :

   ```shell
   picocom -b 115200 /dev/ttyACM0
   ```

3. Appuyer sur Entrée : l'invite `uart:~$` s'affiche.

La commande `settings` regroupe les réglages :

```text
uart:~$ settings
settings - Settings commands
Subcommands:
  ssid       : Set SSID
  password   : Set password
  channel    : Set channel
  namespace  : Set namespace
  agent_ip   : Set Agent IP address
```

Chaque sous-commande enregistre la valeur donnée en argument et affiche la valeur courante si on l'appelle sans argument. Pour un premier réglage :

```text
uart:~$ settings ssid MonReseau
uart:~$ settings password MonMotDePasse
uart:~$ settings agent_ip 192.168.1.42
uart:~$ settings namespace minipock_0
```

- Un SSID qui contient des espaces se met entre guillemets.
- SSID et mot de passe sont limités à 31 caractères.
- L'IP de l'agent est l'adresse du PC sur le réseau du robot (`hostname -I` sur le PC). La commande refuse une adresse mal formée.
- Le namespace doit être unique sur le réseau et correspondre à la configuration de flotte du PC : un robot d'identifiant `0` avec le préfixe `minipock_` s'appelle `minipock_0`.

Redémarrer ensuite le robot (couper puis remettre l'alimentation). Une fois la LED clignotante, la console donne l'adresse IP obtenue par DHCP :

```text
uart:~$ net iface
```

## Régler le robot par l'interface web

Une fois le robot sur le Wi-Fi, ses réglages se changent aussi depuis un navigateur, à l'adresse `http://<IP du robot>/`. La page charge Bootstrap et jQuery depuis Internet : le PC qui l'ouvre doit avoir accès à Internet, sinon la page s'affiche sans mise en forme et les boutons ne répondent pas.

- Onglet Network : SSID et mot de passe Wi-Fi, état de la connexion et adresse IP. L'IP fixe n'est pas prise en charge dans cette version, seul le DHCP fonctionne.
- Onglet System : namespace et IP de l'agent (renseigner les deux champs avant d'enregistrer), domaine ROS, état de la liaison micro-ROS, version du firmware, temps de fonctionnement, et les boutons Restart, E-Stop et Reset.

Le bouton Reset remet le namespace et l'IP de l'agent à leurs valeurs par défaut, sans toucher au Wi-Fi. Le bouton Restart redémarre le robot, ce qui applique les réglages enregistrés.

## Installer l'environnement sur le PC

Tout le logiciel du PC tourne dans une image Docker publiée par le dépôt `minipock` (cibles `real` pour le robot, `simulation` pour Gazebo).

Cloner le dépôt avec son sous-module de messages :

```shell
git clone --recurse-submodules https://github.com/catie-aq/minipock.git
cd minipock
```

Pour suivre une version précise de cette documentation, ajouter `-b <version>` au clone.

Démarrer le conteneur depuis le dossier `minipock` :

```shell
docker compose run minipock-real
```

Le service `minipock-simulation` donne le même environnement avec Gazebo. Les deux services utilisent le réseau de l'hôte et fixent `ROS_DOMAIN_ID=10`.

Dans le conteneur, compiler l'espace de travail :

```shell
cd /workspaces
colcon build --symlink-install --merge-install
source install/setup.bash
```

Le dépôt est monté dans `/workspaces/minipock`, mais le résultat du build reste dans le conteneur : il faut recompiler si le conteneur est supprimé. Pour ouvrir un second terminal dans le même conteneur, chercher son nom avec `docker ps`, puis :

```shell
docker exec -it <nom du conteneur> bash
```

Les outils graphiques (RViz, téléopération `teleop_fps`) ont besoin d'accéder à l'affichage de l'hôte. Sur l'hôte, avant de démarrer le conteneur :

```shell
xhost +local:root
```

## Vérifier la liaison

Lancer l'agent micro-ROS seul dans le conteneur :

```shell
ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888
```

Quand le robot se connecte, l'agent affiche la création de la session et de ses entités. Dans un second terminal :

```shell
ros2 topic list
```

Pour un robot `minipock_0`, la liste contient :

```text
/minipock_0/cmd_vel
/minipock_0/odom_raw
/minipock_0/scan_raw
```

Côté robot, `http://<IP du robot>/micro_ros_status` renvoie `{"status":"CONNECTED"}`.

Arrêter cet agent avant de lancer la pile complète du robot réel, qui démarre son propre agent sur le même port.

Si rien n'apparaît, voir [Dépannage](./9-depannage.md). Sinon, le robot peut être piloté au clavier : [Piloter le robot](./3-piloter-le-robot.md).
