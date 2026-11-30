---
title: Dépannage
sidebar_position: 9
---

La plupart des problèmes se diagnostiquent avec la LED de la carte Zest_Core_STM32H753ZI, la console série du robot (voir [Premier démarrage](./2-premier-demarrage.md#régler-le-robot-par-la-console-série)) et son interface web.

Les problèmes de lancement, de simulation, de navigation et de cartographie sont en fin de page.

## La LED reste fixe

Le robot n'a pas obtenu d'adresse IP. Il tente une seule connexion au démarrage puis attend : corriger le réglage fautif, puis redémarrer le robot.

- Relire les réglages dans la console : `settings ssid`, `settings password` et `settings channel` sans argument affichent les valeurs enregistrées.
- Le réseau doit être en WPA2 personnel (clé partagée). Les réseaux d'entreprise avec identifiant (WPA2 Entreprise) et les réseaux ouverts ne sont pas pris en charge.
- SSID et mot de passe sont lus sur 31 caractères au plus : un mot de passe plus long ne passe pas.
- Si un canal a été réglé, il doit correspondre à celui du point d'accès.
- Le réseau doit distribuer les adresses par DHCP : l'IP fixe n'est pas prise en charge.
- La commande `wifi status` de la console donne l'état de l'interface Wi-Fi.

## La LED clignote mais aucun topic n'apparaît sur le PC

Le robot est sur le Wi-Fi mais ne trouve pas l'agent micro-ROS. `http://<IP du robot>/micro_ros_status` renvoie alors `WAITING`.

- L'agent tourne-t-il ? Il est lancé par la pile du robot réel, ou à la main avec `ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888`. Un seul agent à la fois sur le port 8888.
- `settings agent_ip` doit donner l'adresse actuelle du PC sur le réseau du robot (`hostname -I`). Si le PC a changé d'adresse (DHCP, autre réseau), mettre à jour le réglage et redémarrer le robot.
- Le conteneur doit utiliser le réseau de l'hôte (`network_mode: host`, déjà réglé dans `docker-compose.yaml`).
- Un pare-feu sur le PC peut bloquer l'UDP entrant sur le port 8888. Avec `ufw` : `sudo ufw allow 8888/udp`.
- Le PC et le robot doivent être sur le même réseau. Certains réseaux Wi-Fi isolent les clients entre eux, ce qui bloque la liaison.

## L'agent voit le robot mais `ros2 topic list` est vide

- `ROS_DOMAIN_ID` doit valoir 10 dans le terminal qui lance la commande, comme dans le firmware. Les services `docker compose` le fixent déjà ; un terminal ouvert hors du conteneur doit l'exporter.
- `ROS_AUTOMATIC_DISCOVERY_RANGE` ne doit pas valoir `LOCALHOST` si l'agent tourne dans un autre conteneur ou sur une autre machine.

## Les topics de deux robots se mélangent

Deux robots ont le même namespace. Donner à chacun un namespace unique (`settings namespace minipock_1`), puis redémarrer le robot modifié.

## L'interface web ne s'affiche pas ou ne répond pas

- L'interface n'existe qu'une fois le robot connecté au Wi-Fi (LED clignotante). Son adresse IP se lit dans la console avec `net iface`.
- La page charge Bootstrap et jQuery depuis Internet : sans accès Internet sur le PC, elle s'affiche sans mise en forme et les boutons ne réagissent pas. Les adresses de lecture (`/version`, `/ip`, `/namespace`, `/micro_ros_status`…) restent accessibles directement.
- Enregistrer les réglages ROS avec les deux champs remplis : un champ vide efface la valeur, et le robot repart sur la valeur par défaut au démarrage suivant.

## Le robot ne répond plus aux commandes de vitesse

- L'arrêt d'urgence de l'interface web (bouton E-Stop) a peut-être été activé : il coupe la réception de `cmd_vel` jusqu'à ce qu'on le relâche ou qu'on redémarre le robot.
- `http://<IP du robot>/micro_ros_status` doit renvoyer `CONNECTED`. Après une coupure, le robot détecte la perte de l'agent, puis se reconnecte seul quand l'agent revient.

## Le robot continue d'avancer après une coupure

Le robot garde sa dernière consigne de vitesse : ni la perte de l'agent, ni l'arrêt d'urgence web ne la remettent à zéro. Envoyer une vitesse nulle tant que la liaison fonctionne :

```shell
ros2 topic pub --once /minipock_0/cmd_vel geometry_msgs/msg/Twist "{}"
```

Si la liaison est perdue, couper l'alimentation du robot.

## Le launch s'arrête aussitôt sur une erreur de fichier de flotte

Le fichier de flotte est vérifié avant tout lancement, et le message désigne le champ fautif, par exemple :

```text
Fleet id 0 is not a string: quote it in the YAML (e.g. "0":)
```

- Mettre les identifiants de robots entre guillemets (`"0":`).
- Retirer les champs `bringup` et `use_sim_time` d'un fichier écrit pour une version 2.2.x.
- Un fichier donné par son nom doit être installé dans `minipock_bringup/config` ; sinon, donner son chemin complet.
- Les champs `world`, `map` et `rviz` doivent désigner des fichiers installés : le message `Fleet file field 'map': 'ma_carte' not found in …` liste les noms disponibles. Après l'ajout d'une carte, copier ses fichiers dans `minipock_navigation2` et recompiler.
- Un chemin relatif dans `nav2_params` se lit depuis le dossier du fichier de flotte.

Liste des messages dans [Configuration de flotte](../developpeur/4-configuration-de-flotte.md#validation).

## `real.launch.py` ne trouve pas `micro_ros_agent`

Le message `package 'micro_ros_agent' not found` indique que le launch tourne dans l'image `simulation`. L'agent micro-ROS n'existe que dans l'image `real` : lancer `docker compose run minipock-real`.

## Gazebo ou RViz ne s'ouvre pas

Les fenêtres ont besoin de l'affichage de l'hôte : lancer `xhost +local:root` sur l'hôte avant de démarrer le conteneur (voir [Premier démarrage](./2-premier-demarrage.md#installer-lenvironnement-sur-le-pc)). Sur une machine sans écran, lancer la simulation avec `headless:=true rviz:=false`.

## La simulation est très lente

Sans carte graphique accessible au conteneur, Gazebo calcule le LiDAR simulé sur le processeur : avec deux robots, la simulation peut tourner à quelques pour cent du temps réel. Le robot bouge alors au ralenti, mais tout reste cohérent, car les nœuds suivent l'horloge de la simulation. Pour aller plus vite, donner le GPU au conteneur, ou réduire le nombre de robots.

## Le robot n'est pas à sa place sur la carte

Au lancement, chaque robot est supposé être à la position de départ du fichier de flotte. Si le robot réel est posé ailleurs, le scan ne colle pas aux murs de la carte et la navigation échoue. Redonner sa position avec l'outil 2D Pose Estimate du robot dans RViz (voir [Naviguer](./5-naviguer.md#donner-la-position-initiale)), ou corriger la position dans le fichier de flotte.

## La navigation ne démarre pas

- Au démarrage, des messages `Timed out waiting for transform` s'affichent pendant quelques secondes : c'est normal tant que la localisation n'a pas publié sa première position.
- Vérifier que les serveurs du robot sont actifs :

  ```shell
  ros2 lifecycle get /minipock_0/bt_navigator
  ```

  La réponse attendue est `active [3]`. Même chose pour `/minipock_0/amcl` et `/map_server`.
- Sur le robot réel, vérifier que `odom` et `scan` arrivent : `ros2 topic hz /minipock_0/scan` doit donner environ 10 Hz.

## Mon nœud ne reçoit rien sur `scan` ou `odom`

`scan` et `odom` sont publiés en best effort (QoS capteur), en simulation comme sur le robot réel. Un abonné qui demande la fiabilité (reliable) ne reçoit rien d'un tel publieur. Dans un nœud rclpy, s'abonner avec `qos_profile_sensor_data` ; dans un affichage RViz, choisir `Best Effort` dans la rubrique Reliability de l'affichage.

## Un robot n'apparaît pas dans RViz

La configuration RViz fournie n'affiche que `minipock_0` et `minipock_1`. Un robot d'un autre nom tourne quand même, mais il faut ajouter ses affichages et ses outils dans RViz (voir [Plusieurs robots](./6-plusieurs-robots.md#décrire-la-flotte)).

## La carte saute pendant la cartographie

Cartographer et l'AMCL d'un même robot publient tous deux la position du robot sur la carte. Pour cartographier, utiliser `slam:=true` (qui n'active pas l'AMCL), ou lancer Cartographer seul, sans `sim.launch.py` ni `real.launch.py` (voir [Cartographier son espace](./4-cartographier.md)).

## `slam:=true` s'arrête sur une erreur

Le message `slam:=true maps with a single robot, the fleet has 2 (…): use a fleet file with one robot` indique que le fichier de flotte compte plusieurs robots. Utiliser un fichier d'un seul robot.

## La carte enregistrée n'est pas la bonne

`map_saver_cli` lit `/map` par défaut. Avec `slam:=true`, c'est la carte de Cartographer ; en navigation normale, c'est la carte déjà chargée. Avec les launches d'un robot, la carte de Cartographer est sur `/<namespace>/map` : la donner avec `-t /minipock_0/map`.
