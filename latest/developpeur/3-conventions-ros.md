---
title: Conventions ROS
sidebar_position: 3
---

Tous les paquets MiniPock suivent les mêmes règles de nommage et d'interface. Un nœud qui les respecte fonctionne sans changement en simulation et sur le robot réel, pour un robot comme pour une flotte.

Les règles communes à tous les robots de l'équipe (nommage des paquets, REP-103 et REP-105, interfaces, QoS, lancement, dépendances, tests) sont dans le standard ROS de l'équipe SONU (Méthodes, ROS). MiniPock y ajoute ses propres règles : namespaces de la flotte, arbre TF, choix de QoS, temps simulé, launches et contrat avec le firmware.

## Namespaces

Un robot égale un namespace, formé du préfixe `namespace` du fichier de flotte suivi de l'identifiant du robot : avec `namespace: minipock_` et un robot `"0"`, le namespace est `minipock_0`. Voir [Configuration de flotte](./4-configuration-de-flotte.md).

- Tous les nœuds propres à un robot tournent dans son namespace : `/minipock_0/raw_data_transformer`, `/minipock_0/amcl`, `/minipock_0/controller_server`.
- Les nœuds communs à la flotte sont dans le namespace racine : `/map_server`, `/lifecycle_manager_map`, `/micro_ros_agent`, le pont d'horloge `/ros_gz_bridge`.
- Le pont Gazebo d'un robot s'appelle `/<ns>_bridge`, dans le namespace racine, mais ses topics ROS sont ceux du robot.
- Les topics des nœuds du dépôt sont relatifs (`odom`, `scan`, `cmd_vel`, `joint_states`) : le namespace s'applique tout seul. Seuls les topics partagés sont absolus : `/map`, `/tf`, `/tf_static`, `/clock`.
- Le namespace se passe aux launches sans `/` au début ni à la fin : `namespace:=minipock_0`.
- Côté robot réel, le namespace réglé dans le firmware doit être exactement celui que donne le fichier de flotte.

## Frames et arbre TF

Les frames suivent la REP-105 (`map`, `odom`, `base_footprint`, `base_link`). Toutes les frames d'un robot sont préfixées par son namespace (`minipock_0/odom`, `minipock_0/base_footprint`, `minipock_0/lidar_link`) ; seule `map` est commune à la flotte.

Toutes les transformations passent par le `/tf` et le `/tf_static` globaux, pas par un `/<ns>/tf` par robot. Nav2, AMCL et Cartographer remappent `/tf` vers `tf` quand on les lance sous un namespace : les launches du dépôt annulent ce remap avec `SetRemap('/tf', '/tf')` et `SetRemap('/tf_static', '/tf_static')` placés avant l'include. Un launch ajouté qui inclut un launch de Nav2 sous namespace doit faire de même.

Chaque transformation n'a qu'un publieur :

| Transformation | Publieur |
| --- | --- |
| `map → <ns>/odom` | AMCL du robot, ou Cartographer pendant une cartographie (jamais les deux en même temps) |
| `<ns>/odom → <ns>/base_footprint` | odométrie : plugin Gazebo en simulation, `raw_data_transformer` en réel |
| `<ns>/base_footprint → <ns>/base_link` et frames du robot | `robot_state_publisher`, depuis l'URDF |

Le préfixe est posé dans l'URDF par xacro (argument `namespace`), pas par l'option `frame_prefix` de `robot_state_publisher` : les plugins Gazebo lisent les noms de frames dans le modèle et ont besoin de les recevoir déjà préfixés.

L'arbre complet d'une flotte de deux robots est dans [Architecture](./1-architecture.md#arbre-tf).

## Topics et QoS

Simulation et robot réel exposent les mêmes topics, avec les mêmes types et les mêmes frames :

| Topic | Type | Frame | Publieur en simulation | Publieur en réel |
| --- | --- | --- | --- | --- |
| `/<ns>/cmd_vel` | `geometry_msgs/msg/Twist` | repère du robot | `collision_monitor` (Nav2) ou téléopération | idem |
| `/<ns>/odom` | `nav_msgs/msg/Odometry` | `<ns>/odom` vers `<ns>/base_footprint` | pont Gazebo | `raw_data_transformer` |
| `/<ns>/scan` | `sensor_msgs/msg/LaserScan` | `<ns>/lidar_link` | pont Gazebo | `raw_data_transformer` |
| `/<ns>/joint_states` | `sensor_msgs/msg/JointState` | | pont Gazebo | `joint_state_publisher` (roues immobiles) |
| `/<ns>/robot_description` | `std_msgs/msg/String` | | `robot_state_publisher` | idem |
| `/map` | `nav_msgs/msg/OccupancyGrid` | `map` | `map_server` (Cartographer avec `slam:=true`) | idem |

`cmd_vel` est un `Twist` sans horodatage. Un robot différentiel ignore `linear.y` ; un robot holonome l'utilise.

QoS :

- `odom` et `scan` sont publiés en QoS capteur (`SENSOR_DATA` : best effort, volatile, profondeur 5), en simulation comme en réel. En réel, `raw_data_transformer` s'abonne à `odom_raw` et `scan_raw` et les republie ainsi, ce qui convient au Wi-Fi. En simulation, le pont `ros_gz_bridge` du robot est configuré par un fichier YAML généré au lancement, car les arguments en ligne de commande du pont ne portent pas de QoS.
- Un abonné à `odom` ou `scan` doit donc accepter un publieur best effort : un abonné reliable ne reçoit rien d'un publieur best effort. En simulation, ce point a été vérifié pour AMCL, les deux costmaps, `collision_monitor`, `controller_server`, `bt_navigator` et `cartographer_node`, tous abonnés en best effort.
- `/map` et `robot_description` sont publiés en transient local : un abonné qui arrive après coup reçoit la dernière valeur.

## Temps simulé

`use_sim_time` n'est jamais dans le fichier de flotte. Chaque launch d'entrée le fixe une fois pour tous les nœuds avec `SetParameter` : `true` dans `sim.launch.py`, `false` dans `real.launch.py`. Il le passe aussi en argument aux launches par robot, pour qu'ils fonctionnent lancés seuls.

En simulation, l'horloge vient de Gazebo par le pont `/clock`. Un nœud ou un outil lancé à part pendant une simulation doit recevoir `use_sim_time:=true`, sinon ses horodatages ne correspondent pas à ceux du reste de la pile :

```shell
ros2 run tf2_ros tf2_echo map minipock_0/base_footprint --ros-args -p use_sim_time:=true
```

Les arguments booléens des launches sont convertis avec `ParameterValue(..., value_type=bool)`.

## Launches et arguments

### Launches d'entrée

| Launch | Argument | Défaut | Rôle |
| --- | --- | --- | --- |
| `minipock_bringup sim.launch.py` | `config` | `minipocks.yaml` | fichier de flotte : chemin, ou nom d'un fichier de `minipock_bringup/config` |
| | `slam` | `false` | `true` : Cartographer construit la carte à la place du `map_server` et des AMCL ; un seul robot dans la flotte |
| | `rviz` | `true` | lancer RViz avec la configuration `rviz` du fichier de flotte |
| | `headless` | `false` | Gazebo en serveur seul, sans interface, rendu sans écran |
| `minipock_bringup real.launch.py` | `config` | `minipocks_real.yaml` | fichier de flotte |
| | `slam` | `false` | comme pour `sim.launch.py` |
| | `rviz` | `false` | lancer RViz |

Avec `slam:=true`, le champ `map` du fichier de flotte est ignoré, et une flotte de plusieurs robots arrête le launch avec une erreur qui le dit (`slam:=true maps with a single robot, the fleet has 2 (…): use a fleet file with one robot`). Cartographer publie alors la carte sur `/map` : voir [Navigation](./6-navigation.md#mode-slam).

### Launches par robot

Ils sont inclus par les launches d'entrée, et se lancent aussi seuls (cartographie, débogage d'un robot).

| Launch | Arguments (défaut) | Lance |
| --- | --- | --- |
| `minipock_description description.launch.py` | `namespace` (`minipock_0`), `mode` (`differential`), `use_sim_time` (`false`), `sim_index` (`0`) | `robot_state_publisher` avec l'URDF généré par xacro |
| `minipock_gz world.launch.py` | `world` (`office`), `headless` (`false`) | Gazebo et le pont d'horloge |
| `minipock_gz robot.launch.py` | `namespace` (`minipock_0`), `x`, `y`, `yaw` (`0.0`) | apparition du robot depuis `/<ns>/robot_description`, pont du robot |
| `minipock_bringup robot.launch.py` | `namespace` (`minipock_0`), `use_sim_time` (`false`) | `raw_data_transformer` et `joint_state_publisher` (robot réel) |
| `minipock_navigation2 robot.launch.py` | `namespace` (`minipock_0`), `params_file` (obligatoire), `use_sim_time` (`false`), `autostart` (`true`), `use_composition` (`true`) | serveurs Nav2 du robot, sans la localisation |
| `minipock_cartographer cartographer.launch.py` | `namespace` (`minipock_0`), `use_sim_time` (`false`), `resolution` (`0.05`), `map_topic` (`map`), `start_rviz` (`true`) | Cartographer pour un robot, carte sur `/<ns>/map` (`map_topic` relatif) ou sur le topic donné (`/map` en mode SLAM) |

`sim_index` est le rang du robot dans la flotte simulée (0 à 17). Il sert à cacher à chaque LiDAR simulé le boîtier de son propre robot ; `sim.launch.py` le fixe et refuse une flotte de plus de 18 robots. Il n'a pas d'effet en réel.

`params_file` de `minipock_navigation2 robot.launch.py` attend un fichier déjà rendu (paramètres fusionnés, marqueurs remplacés), voir [Navigation](./6-navigation.md#paramètres).

Pour lister les arguments d'un launch :

```shell
ros2 launch minipock_bringup sim.launch.py --show-args
```

## Contrat avec le firmware

Sur le robot réel, les topics `cmd_vel`, `odom_raw` et `scan_raw`, leurs types, leurs QoS et leurs frames forment un contrat entre le firmware et `raw_data_transformer`. Il est décrit dans [Système embarqué et contrat firmware](./7-systeme-embarque.md#contrat-micro-ros).

Deux écarts avec les conventions ci-dessus sont rattrapés côté PC, en attendant leur correction dans le firmware :

- le firmware publie la pose seule (`PoseStamped`) : `raw_data_transformer` en déduit la vitesse et publie l'`Odometry` complète ;
- le firmware écrit `lds_01_link` dans ses scans : `raw_data_transformer` la remplace par `<ns>/lidar_link`.
