---
title: Architecture
sidebar_position: 1
---

MiniPock répartit le logiciel entre le robot et un PC hôte. Le robot n'embarque que deux microcontrôleurs : la stack applicative (Zephyr, micro-ROS) publie l'odométrie et le LiDAR et reçoit les commandes de vitesse, la stack moteur (Mbed) asservit les roues. Tout le reste tourne sur le PC dans ROS 2 Jazzy : description du robot, mise en forme des données du robot réel, simulation Gazebo, navigation Nav2, cartographie Cartographer, adaptateur Open-RMF.

Le contrat entre le firmware et le PC est décrit dans [Système embarqué et contrat firmware](./7-systeme-embarque.md).

![Architecture logicielle de MiniPock](../../img/architecture/architecture.png)

Chaque robot a son namespace (`minipock_0`, `minipock_1`…) et sa propre pile : description, mise en forme des données, AMCL, Nav2. La carte, RViz et l'arbre TF sont communs à la flotte. En simulation, Gazebo et un `ros_gz_bridge` par robot remplacent le robot, l'agent micro-ROS et `raw_data_transformer` : les autres nœuds voient les mêmes topics et les mêmes frames.

La source du schéma est `img/architecture/architecture.html` dans le dépôt de la documentation : modifier ce fichier, puis refaire la capture PNG.

## Paquets

| Paquet | Rôle |
| --- | --- |
| `minipock` | Métapaquet : dépend de tous les paquets du dépôt, n'installe aucun fichier |
| `minipock_description` | URDF (xacro) des deux cinématiques, launch `description.launch.py` qui publie `robot_description` |
| `minipock_gz` | Mondes Gazebo, modèles du monde `office`, launches `world.launch.py` (monde et horloge) et `robot.launch.py` (apparition d'un robot et ses ponts) |
| `minipock_bringup` | Launches d'entrée `sim.launch.py` et `real.launch.py`, fichiers de flotte, validation de la configuration, rendu des paramètres Nav2, localisation de la flotte ; pour le robot réel, `robot.launch.py` et le nœud `raw_data_transformer` |
| `minipock_navigation2` | Paramètres Nav2 (fichier commun et surcouches), cartes, configurations RViz, launch `robot.launch.py` (Nav2 d'un robot) |
| `minipock_cartographer` | Configuration Cartographer et launch `cartographer.launch.py` (un robot) |
| `minipock_teleop` | Téléopérations clavier `teleop_keyboard` et `teleop_fps` |
| `minipock_navigation` | Métapaquet des trois paquets précédents |
| `minipock_firmware_updater` | Nœud `firmware_updater`, mise à jour du firmware par micro-ROS |
| `minipock_fleet_adapter` | Adaptateur Open-RMF (voir [Mission Open-RMF](./8-mission-open-rmf.md)) |
| `minipock_msgs` | Sous-module : services de mise à jour du firmware |

## Lancement

Un launch d'entrée par mode lit le fichier de flotte une seule fois, puis inclut des launches par robot qui ne prennent que des arguments simples. Chaque launch par robot se lance aussi seul, ce qui sert pour la cartographie et pour déboguer un robot.

```text
minipock_bringup/launch/sim.launch.py      config, slam, rviz, headless
├── minipock_gz/launch/world.launch.py      world, headless
├── localisation de la flotte : map_server, lifecycle_manager_map, une AMCL par robot
│   (avec slam:=true : Cartographer à la place, voir Cartographie)
├── pour chaque robot :
│   ├── minipock_description/launch/description.launch.py   namespace, mode, use_sim_time, sim_index
│   ├── minipock_gz/launch/robot.launch.py                  namespace, x, y, yaw
│   └── minipock_navigation2/launch/robot.launch.py         namespace, params_file, use_sim_time
└── RViz (si rviz:=true)

minipock_bringup/launch/real.launch.py     config, slam, rviz
├── agent micro-ROS (UDP, port 8888, un pour la flotte)
├── localisation de la flotte
├── pour chaque robot :
│   ├── minipock_description/launch/description.launch.py   namespace, mode, use_sim_time
│   ├── minipock_bringup/launch/robot.launch.py             namespace, use_sim_time
│   └── minipock_navigation2/launch/robot.launch.py         namespace, params_file, use_sim_time
└── RViz (si rviz:=true)
```

Les arguments de chaque launch sont détaillés dans [Conventions ROS](./3-conventions-ros.md#launches-et-arguments).

## Nœuds et flux de données

### Données du robot

Sur le robot réel, le firmware publie `odom_raw` (pose seule) et `scan_raw` par micro-ROS. `raw_data_transformer` en tire :

- `odom` (`nav_msgs/msg/Odometry`) : la pose reçue, plus la vitesse calculée entre deux poses successives et exprimée dans le repère du robot ; vitesse nulle si les deux horodatages sont égaux ou à rebours ;
- `scan` : le message reçu, horodatage gardé, frame remplacée par `<ns>/lidar_link` (le firmware envoie encore `lds_01_link`) ; un scan dont `angle_max` n'est pas supérieur à `angle_min` est jeté ;
- la transformation `<ns>/odom → <ns>/base_footprint`, dont il est le seul publieur.

L'`Odometry` publiée porte des covariances diagonales modestes et non nulles (environ 3 cm et 0,1 rad d'écart type), choisies faute de mesure sur le robot : une covariance nulle serait lue comme une odométrie parfaite par les nœuds qui la pondèrent. Quand les horodatages du firmware n'avancent pas, la vitesse reste nulle et le nœud avertit au plus une fois toutes les 5 s que l'horloge du firmware n'est pas synchronisée.

En simulation, les plugins Gazebo du robot publient directement `odom`, `scan`, `joint_states` et la transformation `<ns>/odom → <ns>/base_footprint`, que le pont du robot amène côté ROS. Le pont publie `odom` et `scan` en QoS capteur, comme le robot réel.

### Chaîne de commande

Nav2 tourne dans un conteneur de composants par robot. La commande de vitesse suit la chaîne de `nav2_bringup` :

```text
controller_server, behavior_server → cmd_vel_nav → velocity_smoother → cmd_vel_smoothed → collision_monitor → cmd_vel
```

`cmd_vel` part ensuite vers le firmware par l'agent micro-ROS, ou vers Gazebo par le pont du robot.

### Localisation

Un seul `map_server`, dans le namespace racine, publie la carte sur `/map` (frame `map`). Chaque robot a son AMCL dans son namespace, qui lit `/map` et publie `map → <ns>/odom`. Voir [Navigation](./6-navigation.md#organisation-par-robot).

Avec `slam:=true`, le `map_server` et les AMCL ne sont pas lancés : Cartographer construit la carte, la publie sur `/map` et publie `map → <ns>/odom`. Ce mode n'accepte qu'un seul robot.

## Arbre TF

Toutes les frames d'un robot portent son namespace en préfixe et passent par le `/tf` global ; seule `map` est commune. RViz, Open-RMF et la cartographie voient ainsi un arbre unique pour toute la flotte. Exemple avec la flotte de simulation par défaut (`minipock_0` holonome à trois roues, `minipock_1` différentiel à deux roues) :

```mermaid
flowchart TD
  map["map"]
  map -->|"AMCL de minipock_0"| o0["minipock_0/odom"]
  o0 -->|"odométrie"| f0["minipock_0/base_footprint"]
  f0 -->|"robot_state_publisher"| b0["minipock_0/base_link"]
  b0 --> l0["minipock_0/lidar_link"]
  b0 --> s0["minipock_0/minipock_structure_*_link"]
  b0 --> m0["minipock_0/motor_*_base_link (left, right, middle)"]
  m0 -->|"joint_states"| w0["minipock_0/motor_*_wheel_link"]
  map -->|"AMCL de minipock_1"| o1["minipock_1/odom"]
  o1 -->|"odométrie"| f1["minipock_1/base_footprint"]
  f1 -->|"robot_state_publisher"| b1["minipock_1/base_link"]
  b1 --> l1["minipock_1/lidar_link"]
  b1 --> s1["minipock_1/minipock_structure_*_link"]
  b1 --> m1["minipock_1/motor_*_base_link (left, right)"]
  m1 -->|"joint_states"| w1["minipock_1/motor_*_wheel_link"]
```

| Transformation | Publieur |
| --- | --- |
| `map → <ns>/odom` | AMCL du robot (Cartographer pendant une cartographie) |
| `<ns>/odom → <ns>/base_footprint` | plugin d'odométrie Gazebo en simulation, `raw_data_transformer` en réel |
| `<ns>/base_footprint → <ns>/base_link` et frames fixes | `robot_state_publisher`, sur `/tf_static` |
| `<ns>/motor_*_base_link → <ns>/motor_*_wheel_link` | `robot_state_publisher`, à partir de `joint_states` (Gazebo en simulation, `joint_state_publisher` en réel : roues affichées immobiles) |

Pour afficher l'arbre courant :

```shell
ros2 run tf2_tools view_frames
```

## Nœuds et topics

Les noms sont donnés pour un robot de namespace `<ns>`. Les nœuds de Nav2 ne sont pas tous listés : seuls ceux propres à MiniPock et les topics utiles le sont.

### Communs à la flotte

| Nœud | Lancé par | Entrées | Sorties |
| --- | --- | --- | --- |
| `/map_server` | `sim.launch.py`, `real.launch.py` (absent avec `slam:=true`) | | `/map` (`nav_msgs/msg/OccupancyGrid`, transient local) |
| `/lifecycle_manager_map` | idem | | active `map_server` |
| `/micro_ros_agent` | `real.launch.py` | UDP, port 8888 | topics des robots réels |
| `/ros_gz_bridge` | `minipock_gz/world.launch.py` | horloge Gazebo | `/clock` (`rosgraph_msgs/msg/Clock`) |
| `rviz2` | launch d'entrée, si `rviz:=true` | | |

### Description du robot

| Nœud | Entrées | Sorties |
| --- | --- | --- |
| `/<ns>/robot_state_publisher` | `/<ns>/joint_states` | `/<ns>/robot_description` (`std_msgs/msg/String`), `/tf`, `/tf_static` |

### Robot réel

| Nœud | Entrées | Sorties |
| --- | --- | --- |
| `/<ns>/raw_data_transformer` | `/<ns>/odom_raw` (`geometry_msgs/msg/PoseStamped`), `/<ns>/scan_raw` (`sensor_msgs/msg/LaserScan`) | `/<ns>/odom` (`nav_msgs/msg/Odometry`), `/<ns>/scan` (`sensor_msgs/msg/LaserScan`), `/tf` |
| `/<ns>/joint_state_publisher` | `/<ns>/robot_description` | `/<ns>/joint_states` (`sensor_msgs/msg/JointState`) |

Entrées et sorties de `raw_data_transformer` sont en QoS capteur (best effort). Ses paramètres, en lecture seule :

| Paramètre | Défaut | Rôle |
| --- | --- | --- |
| `odom_frame_id` | `<ns>/odom` | frame de la pose d'odométrie |
| `base_frame_id` | `<ns>/base_footprint` | frame du robot déplacée par l'odométrie |
| `scan_frame_id` | `<ns>/lidar_link` | frame écrite dans les scans republiés |

### Robot simulé

| Nœud | Entrées | Sorties |
| --- | --- | --- |
| `/<ns>_bridge` (`ros_gz_bridge`) | `/<ns>/cmd_vel` | `/<ns>/odom`, `/<ns>/scan`, `/<ns>/joint_states`, `/tf` |

Le détail des ponts est dans [Simulation](./5-simulation.md#ponts-ros-gazebo).

### Localisation et navigation

| Nœud | Entrées | Sorties |
| --- | --- | --- |
| `/<ns>/amcl` | `/map`, `/<ns>/scan`, `/<ns>/initialpose` | `/<ns>/amcl_pose`, `/<ns>/particle_cloud`, `/tf` (`map → <ns>/odom`) |
| `/<ns>/lifecycle_manager_localization` | | active l'AMCL du robot |
| `/<ns>/nav2_container` | | héberge les serveurs Nav2 du robot |
| `/<ns>/lifecycle_manager_navigation` | | active les serveurs Nav2 du robot |
| `/<ns>/controller_server` | `/<ns>/odom`, chemin à suivre | `/<ns>/cmd_vel_nav`, `/<ns>/optimal_trajectory`, `/<ns>/transformed_global_plan` |
| `/<ns>/planner_server` | costmap globale | `/<ns>/plan` |
| `/<ns>/smoother_server` | `/<ns>/plan` | `/<ns>/plan_smoothed` |
| `/<ns>/velocity_smoother` | `/<ns>/cmd_vel_nav`, `/<ns>/odom` | `/<ns>/cmd_vel_smoothed` |
| `/<ns>/collision_monitor` | `/<ns>/cmd_vel_smoothed`, `/<ns>/scan` | `/<ns>/cmd_vel`, `/<ns>/collision_monitor_state` |
| `/<ns>/local_costmap/local_costmap` | `/<ns>/scan` | `/<ns>/local_costmap/costmap`, `/<ns>/local_costmap/published_footprint` |
| `/<ns>/global_costmap/global_costmap` | `/map`, `/<ns>/scan` | `/<ns>/global_costmap/costmap` |

Les autres serveurs du conteneur (`bt_navigator`, `behavior_server`, `waypoint_follower`, `docking_server`, `route_server`) exposent les actions de Nav2 sous le namespace du robot, dont `/<ns>/navigate_to_pose`, `/<ns>/navigate_through_poses` et `/<ns>/follow_waypoints` (types `nav2_msgs/action/*`).

### Cartographie

Lancés par `minipock_cartographer/launch/cartographer.launch.py`, sous le namespace du robot : soit à la main, soit par `sim.launch.py` ou `real.launch.py` avec `slam:=true` (un seul robot). Dans ce second cas, la carte est publiée sur `/map` et non sur `/<ns>/map` (argument `map_topic`).

| Nœud | Entrées | Sorties |
| --- | --- | --- |
| `/<ns>/cartographer_node` | `/<ns>/scan`, `/<ns>/odom` | `/<ns>/submap_list`, `/<ns>/trajectory_node_list`, `/<ns>/constraint_list`, `/<ns>/landmark_poses_list`, `/<ns>/scan_matched_points2`, `/tf` (`map → <ns>/odom`) |
| `/<ns>/cartographer_occupancy_grid_node` | `/<ns>/submap_list` | `/<ns>/map` (`nav_msgs/msg/OccupancyGrid`) |
