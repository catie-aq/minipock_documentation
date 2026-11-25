---
title: Simulation
sidebar_position: 5
---

La simulation repose sur Gazebo Harmonic. Le paquet `minipock_gz` fournit les mondes, le lancement de Gazebo et l'apparition des robots, et fait le pont entre les topics Gazebo et ROS 2 pour que chaque robot simulé expose les mêmes topics et frames qu'un robot réel.

:::info À compléter

La phase 2 de la réécriture ajoute :

- les mondes fournis et l'ajout d'un monde ;
- l'apparition d'un robot à partir de `robot_description` ;
- les ponts ROS-Gazebo par robot ;
- le capteur LiDAR simulé et sa fidélité au LD19 ;
- le lancement sans écran ni GPU ;
- la mise à jour de la liste de nœuds ci-dessous.

:::

## Mondes

## Apparition d'un robot

## Ponts ROS-Gazebo

## Sans écran ni GPU

## Nœuds et topics de la version 2.2.1

:::warning

Cette liste décrit la version 2.2.1 et est gardée pour la phase 2, qui la met à jour. Dans la nouvelle pile, le LiDAR simulé publie directement `scan` avec la bonne frame : `scan_filter_node`, `scan_raw` et `pose` disparaissent.

:::

### `/minipock_0/robot_state_publisher`

Publie l'état du robot.

- Subscribers :
  - `/clock` - `rosgraph_msgs/msg/Clock` : horloge de la simulation
  - `/namespace/joint_states` - `sensor_msgs/msg/JointState` : état des joints du robot
- Publishers :
  - `/namespace/robot_description` - `std_msgs/msg/String` : description du robot (URDF)
  - `/tf` - `tf2_msgs/msg/TFMessage` : transformations entre les repères
  - `/tf_static` - `tf2_msgs/msg/TFMessage` : transformations statiques

### `/ros_gz_bridge`

Fait communiquer ROS et Gazebo.

- Subscribers :
  - `/clock` - `rosgraph_msgs/msg/Clock` : horloge de la simulation
  - `/namespace/cmd_vel` - `geometry_msgs/msg/Twist` : commande de vitesse du robot
- Publishers :
  - `/clock` - `rosgraph_msgs/msg/Clock` : horloge de la simulation
  - `/namespace/joint_states` - `sensor_msgs/msg/JointState` : état des joints du robot
  - `/namespace/odom` - `nav_msgs/msg/Odometry` : odométrie du robot
  - `/namespace/pose` - `tf2_msgs/msg/TFMessage` : position absolue du robot
  - `/namespace/scan_raw` - `sensor_msgs/msg/LaserScan` : données du LiDAR
  - `/tf` - `tf2_msgs/msg/TFMessage` : transformations entre les repères

### `/scan_filter_node`

Filtre les données du LiDAR.

- Subscribers :
  - `/clock` - `rosgraph_msgs/msg/Clock` : horloge de la simulation
  - `/minipock_0/scan_raw` - `sensor_msgs/msg/LaserScan` : données brutes du LiDAR
- Publishers :
  - `/minipock_0/scan` - `sensor_msgs/msg/LaserScan` : données filtrées du LiDAR
