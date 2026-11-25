---
title: Architecture
sidebar_position: 1
---

MiniPock répartit le logiciel entre le robot et un PC hôte. Le robot n'embarque que deux microcontrôleurs : la stack applicative (Zephyr, micro-ROS) publie l'odométrie et le LiDAR et reçoit les commandes de vitesse, la stack moteur (Mbed) asservit les roues. Tout le reste tourne sur le PC dans ROS 2 Jazzy : description du robot, mise en forme des données du robot réel, simulation Gazebo, navigation Nav2, cartographie Cartographer, adaptateur Open-RMF.

Le contrat entre le firmware et le PC est décrit dans [Système embarqué et contrat firmware](./7-systeme-embarque.md).

:::info À compléter

La phase 2 de la réécriture ajoute :

- le schéma d'architecture global : PC hôte (launch d'entrée, nœuds par robot, Nav2, localisation partagée, Gazebo ou agent micro-ROS) et robot (firmware) ;
- le rôle de chaque paquet du dépôt `minipock` ;
- les launches d'entrée `sim.launch.py` et `real.launch.py` et les launches par robot qu'ils incluent ;
- les nœuds par robot et les flux de données entre eux ;
- l'arbre TF multi-robot ;
- la mise à jour des listes de nœuds et de topics ci-dessous.

:::

## Paquets

## Lancement

## Nœuds et flux de données

## Arbre TF

## Nœuds et topics de la version 2.2.1

:::warning

Ces listes décrivent la version 2.2.1 et sont gardées pour la phase 2, qui les met à jour. Dans la nouvelle pile, `raw_data_transformer` ne fusionne plus l'odométrie optique, et Cartographer tourne par robot, sans relais de topics.

:::

Le namespace est propre à chaque MiniPock, par défaut `minipock_0`.

### Mise en forme des données du robot réel

#### `/namespace/joint_state_publisher`

Publie l'état des joints du robot.

- Subscribers :
  - `/namespace/robot_description` - `std_msgs/msg/String` : description du robot (URDF)
- Publishers :
  - `/namespace/joint_states` - `sensor_msgs/msg/JointState` : état des joints du robot

#### `/namespace/raw_data_transformer`

Transforme les données brutes envoyées par le robot.

- Subscribers :
  - `/namespace/odom_raw` - `geometry_msgs/msg/PoseStamped` : position du robot
  - `/namespace/scan_raw` - `sensor_msgs/msg/LaserScan` : données du LiDAR
- Publishers :
  - `/namespace/odom` - `nav_msgs/msg/Odometry` : position du robot (traitée)
  - `/namespace/scan` - `sensor_msgs/msg/LaserScan` : données du LiDAR (traitées)
  - `/tf` - `tf2_msgs/msg/TFMessage` : transformations entre les repères

### Cartographie

Nœuds :

- `/cartographer_node` : construit la carte.
- `/cartographer_occupancy_grid_node` : publie la grille d'occupation.
- `rviz2` : affiche la carte en temps réel.
- `odom_relay` : relaie l'odométrie de `minipock_0/odom` vers `odom` (voir la [configuration de Cartographer](https://google-cartographer-ros.readthedocs.io/en/latest/configuration.html)).
- `scan_relay` : relaie les scans de `minipock_0/scan` vers `scan`.

Topics publiés par `cartographer_node` :

- `/submap_list` : liste des sous-cartes ;
- `/trajectory_node_list` : liste des trajectoires ;
- `/tf` : transformations entre les repères ;
- `/constraint_list` : contraintes entre les trajectoires ;
- `/landmark_poses_list` : poses des amers ;
- `/scan_matched_points2` : points de scan appariés.

Topic publié par `cartographer_occupancy_grid_node` :

- `/map` : grille d'occupation.

Topics souscrits par `cartographer_node` :

- `/scan` : scans du LiDAR ;
- `/odom` : odométrie du robot.
