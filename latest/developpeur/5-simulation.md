---
title: Simulation
sidebar_position: 5
---

La simulation repose sur Gazebo Harmonic. Le paquet `minipock_gz` fournit les mondes, le lancement de Gazebo et l'apparition des robots, et fait le pont entre les topics Gazebo et ROS 2 pour que chaque robot simulé expose les mêmes topics et frames qu'un robot réel.

Le lancement, le choix du monde et l'ajout d'un robot sont décrits dans [Simuler sans robot](../utilisateur/7-simuler-sans-robot.md).

## Mondes

Les mondes sont dans `minipock_gz/worlds/` et se désignent par leur nom de fichier sans `.sdf` (champ `world` du fichier de flotte, argument `world` de `world.launch.py`). Chacun a sa carte Nav2 dans `minipock_navigation2/map/`.

| Monde | Carte | Description |
| --- | --- | --- |
| `office` | `office` | bureaux meublés d'environ 15 m sur 15 m, tirés du monde `husarion_office` de Husarion, dont quelques meubles sont déplacés (voir ci-dessous) ; monde de `minipocks.yaml` et monde par défaut de `world.launch.py` lancé seul |
| `empty_room_world` | `empty_room_map` | salle vide, utilisée aussi par la démonstration Open-RMF et par le banc de buts |
| `minipock_world` | aucune | ancien monde : il charge ses modèles depuis Fuel, donc demande un accès réseau, et n'est plus le défaut |

![Monde office dans Gazebo](../../img/simulation/office_perspective.jpg)

`world.launch.py` ajoute lui-même à `GZ_SIM_RESOURCE_PATH` les dossiers `worlds` et `models` de `minipock_gz` et le dossier de partage de `minipock_description` : le lancement ne dépend pas du `.bashrc` de l'image.

Par rapport à `husarion_office`, deux passages trop étroits pour un robot de 0,34 m ont été élargis : la cuisine de la salle nord-est est déplacée de 0,55 m vers le nord (le passage entre la cuisine et le frigo faisait 0,50 m), et l'îlot de bureaux de la salle sud-est est devenu un bureau contre le mur sud, chaises rentrées (le passage entre bureaux faisait 0,35 à 0,50 m). Aucun meuble n'est ajouté ni retiré, et la carte `office` a été régénérée. Le passage le plus étroit de la carte est une porte de 0,65 m.

La collision d'un meuble ne suit pas toujours son visuel : celle d'une chaise de bureau (`DeskChair`) est un cylindre de 0,33 m de rayon, présent dans la carte, alors que le LiDAR, à 0,1475 m du sol, ne voit que ses pieds, à moins de 0,18 m du centre (les roulettes vont jusqu'à 0,34 m au sol).

Le monde `office` ne télécharge rien : tous ses modèles sont copiés dans `minipock_gz/models/`. L'origine et la licence de chaque modèle sont dans `minipock_gz/worlds/ATTRIBUTION.md`, et le test `minipock_gz/test/test_office_world.py` vérifie que tout modèle utilisé y figure et qu'aucune URI Fuel (`https://fuel...`) ne reste dans le monde. Le test `test_worlds.py` fait la même vérification pour `empty_room_world` et refuse tout chemin absolu dans un monde.

### Ajouter un monde

1. Copier le fichier `.sdf` dans `minipock_gz/worlds/`, et ses modèles dans `minipock_gz/models/`, référencés en `model://<nom>`. Pas d'URI Fuel : la simulation doit tourner sans réseau.
2. Ajouter l'origine et la licence de chaque modèle dans `ATTRIBUTION.md`.
3. Générer la carte Nav2 du monde (voir ci-dessous), puis compiler.
4. Créer un fichier de flotte avec `world` et `map` à ce nom, et des positions de départ dans des cellules libres de la carte.

### Générer la carte d'un monde

`minipock_gz/scripts/world_to_map.py` produit la carte Nav2 d'un monde à partir de ses géométries de collision, sans simuler de robot. Le script tourne sur l'hôte avec `uv`, depuis la racine du dépôt :

```shell
uv run minipock_gz/scripts/world_to_map.py --world minipock_gz/worlds/office.sdf \
  --models minipock_gz/models --z-min 0.02 --z-max 0.1975 --resolution 0.05 \
  --out minipock_navigation/minipock_navigation2/map/office
```

- Ce qui est entièrement sous `--z-min` est le sol, donc libre ; ce qui coupe la bande `[z-min, z-max]` est un obstacle ; le reste est inconnu.
- `--z-max` vaut la hauteur du LiDAR au-dessus du sol (0,1475 m d'après l'URDF) plus 0,05 m : la carte montre ce que le LiDAR voit.
- Le repère de la carte est celui du monde : une position Gazebo est une position dans `map`.
- La carte est à régénérer après toute modification du monde.

![Carte générée du monde office](../../img/simulation/office_map.png)

## Apparition d'un robot

`minipock_gz/launch/robot.launch.py` fait apparaître un robot dans le monde en cours :

- `ros_gz_sim create` lit l'URDF sur `/<ns>/robot_description` (publié par `robot_state_publisher`, lancé par `description.launch.py`) et Gazebo le convertit lui-même en modèle ;
- le modèle s'appelle `<ns>` et apparaît en (`x`, `y`, 0,1 m), tourné de `yaw` : l'origine du modèle est à la hauteur de `base_link`, soit 2,5 mm au-dessus du plan de contact des roues. Plus bas, les roues et le châssis démarrent dans le maillage du sol et y restent enfoncés ;
- un `parameter_bridge` nommé `<ns>_bridge` relie les topics du robot ; il lit un fichier de configuration YAML généré au lancement (voir [Ponts ROS-Gazebo](#ponts-ros-gazebo)).

`description.launch.py` doit donc être lancé avant ou avec `robot.launch.py`, dans le même namespace.

### Cinématiques simulées

| Cinématique | Plugins Gazebo | Odométrie |
| --- | --- | --- |
| différentielle | `DiffDrive` (entraxe 0,328 m, rayon de roue 0,0355 m, valeurs du firmware) | publiée à 50 Hz, part de zéro à la position d'apparition, comme le firmware |
| holonome | `VelocityControl` (le modèle suit directement `cmd_vel`) et `OdometryPublisher` | part de l'origine du monde |

Les roues holonomes n'ont pas de galets articulés : leurs galets sont des visuels fixes, et le mouvement vient de `VelocityControl`.

L'odométrie holonome simulée part de l'origine du monde, alors que celle du firmware part de zéro à la mise sous tension. Les options de décalage de `OdometryPublisher` n'existent qu'après gz-sim 8.11.0. L'écart n'a pas d'effet sur la navigation : l'AMCL du robot corrige par `map → <ns>/odom`.

### LiDAR simulé

Le LiDAR est un capteur `gpu_lidar` calé sur le LD19 et sur ce que publie le firmware :

| Caractéristique | Valeur |
| --- | --- |
| Points par tour | 132, de 0 à 6,28 rad |
| Portée | 0,02 à 12 m |
| Fréquence | 10 Hz |
| Bruit | gaussien, écart type 1 cm |
| Frame | `<ns>/lidar_link`, posée par `gz_frame_id` |
| Montage | 0,05 m au-dessus de `base_link`, retourné (roulis π) comme sur le robot |

L'origine du capteur est à l'intérieur du maillage du LD19. Pour qu'un LiDAR ne voie pas son propre boîtier, le visuel du LD19 de chaque robot porte un bit de visibilité Gazebo propre au robot (`1 << (2 + sim_index)`), que le masque de son LiDAR exclut. Chaque LiDAR voit ainsi les LD19 des autres robots. `sim_index` vaut le rang du robot dans le fichier de flotte, fixé par `sim.launch.py`. Seuls 18 bits sont libres : une flotte simulée compte au plus 18 robots. Deux robots lancés à la main avec le même `sim_index` ne voient pas le LD19 l'un de l'autre.

## Ponts ROS-Gazebo

| Pont | Topic Gazebo | Topic ROS | Type ROS | Sens |
| --- | --- | --- | --- | --- |
| `/ros_gz_bridge` (un par simulation) | `/clock` | `/clock` | `rosgraph_msgs/msg/Clock` | Gazebo vers ROS |
| `/<ns>_bridge` | `<ns>/odom` | `/<ns>/odom` | `nav_msgs/msg/Odometry` | Gazebo vers ROS |
| | `<ns>/scan` | `/<ns>/scan` | `sensor_msgs/msg/LaserScan` | Gazebo vers ROS |
| | `<ns>/joint_states` | `/<ns>/joint_states` | `sensor_msgs/msg/JointState` | Gazebo vers ROS |
| | `/model/<ns>/tf` | `/tf` | `tf2_msgs/msg/TFMessage` | Gazebo vers ROS |
| | `<ns>/cmd_vel` | `/<ns>/cmd_vel` | `geometry_msgs/msg/Twist` | ROS vers Gazebo |

Le pont TF n'apporte que `<ns>/odom → <ns>/base_footprint` ; les autres transformations du robot viennent de `robot_state_publisher`.

`odom` et `scan` sont publiés en QoS capteur (`SENSOR_DATA` : best effort, volatile, profondeur 5), comme `raw_data_transformer` sur le robot réel (voir [Conventions ROS](./3-conventions-ros.md#topics-et-qos)). Les autres ponts gardent le profil par défaut de `ros_gz_bridge`. Le pont d'un robot est configuré par un fichier YAML, parce que l'API de `ros_gz_bridge` (Jazzy) accepte un champ `qos_profile` par pont dans ce fichier mais pas dans les arguments en ligne de commande. Le pont d'horloge `/clock`, lui, est lancé avec des arguments.

Les ponts sont décrits par la classe `Bridge` de `minipock_gz/minipock_gz/bridge.py` ; `minipock_gz/minipock_gz/bridges.py` les construit et écrit le fichier de configuration (`write_config`, dans `/tmp`). Pour vérifier les topics Gazebo existants :

```shell
gz topic -l
```

## Sans écran ni GPU

Avec `headless:=true`, `world.launch.py` lance `gz sim -r -s --headless-rendering` : serveur seul, sans interface graphique, avec un rendu qui n'a pas besoin d'écran. Sans GPU, ajouter `LIBGL_ALWAYS_SOFTWARE=1` :

```shell
export LIBGL_ALWAYS_SOFTWARE=1
ros2 launch minipock_bringup sim.launch.py headless:=true rviz:=false
```

Le rendu logiciel des `gpu_lidar` domine alors le temps de calcul. Mesures en rendu logiciel : monde `office` sans robot, temps réel ; `office` avec deux robots, environ 0,025 fois le temps réel ; `empty_room_world` avec deux robots, environ 0,03. Les attentes doivent compter en temps simulé.

## Nœuds et topics

| Nœud | Lancé par | Entrées | Sorties |
| --- | --- | --- | --- |
| Gazebo (`gz sim`) | `world.launch.py` | | monde, horloge, modèles |
| `/ros_gz_bridge` | `world.launch.py` | horloge Gazebo | `/clock` |
| `create` (`ros_gz_sim`) | `robot.launch.py` | `/<ns>/robot_description` | modèle `<ns>` dans Gazebo, puis s'arrête |
| `/<ns>_bridge` | `robot.launch.py` | `/<ns>/cmd_vel`, `/clock` | `/<ns>/odom`, `/<ns>/scan`, `/<ns>/joint_states`, `/tf` |
| `/<ns>/robot_state_publisher` | `description.launch.py` | `/<ns>/joint_states` | `/<ns>/robot_description`, `/tf`, `/tf_static` |

Le reste de la pile (localisation, Nav2, RViz) est le même qu'en réel : voir [Architecture](./1-architecture.md#nœuds-et-topics).
