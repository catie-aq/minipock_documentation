---
title: Navigation
sidebar_position: 6
---

La navigation s'appuie sur Nav2. Chaque robot a sa propre pile Nav2 sous son namespace (planification, contrôle, comportements, surveillance des collisions) et sa propre localisation AMCL, tandis que la carte est commune à la flotte. Les paramètres partent d'un fichier commun, complété par une surcouche par cinématique et, si besoin, par une surcouche propre à un robot.

L'utilisation (position initiale, buts dans RViz) est décrite dans [Naviguer](../utilisateur/5-naviguer.md).

## Organisation par robot

### Localisation partagée

La localisation est lancée par les launches d'entrée (fonction `localization_actions` de `minipock_bringup.localization`), pas par le `localization_launch.py` de Nav2, qui imposerait une carte par robot :

- un seul `map_server`, dans le namespace racine, publie la carte du champ `map` du fichier de flotte sur `/map`, dans la frame `map` ;
- chaque robot a son `amcl` dans son namespace (`/<ns>/amcl`), qui lit `/map`, `scan` et `initialpose` et publie `map → <ns>/odom` sur le `/tf` global ;
- l'AMCL part de la position de départ du fichier de flotte (`set_initial_pose: true`).

Il y a un gestionnaire de cycle de vie par namespace : `/lifecycle_manager_map` pour `map_server`, `/<ns>/lifecycle_manager_localization` pour l'AMCL du robot. Un gestionnaire ne peut suivre (bond) que les serveurs de son propre namespace : un serveur publie son bond sur `<ns>/bond` sous son nom court. Les bonds restent actifs : si l'AMCL d'un robot s'arrête, son gestionnaire le détecte au bout de 4 s et arrête la localisation de ce robot ; les autres robots continuent.

### Nav2 par robot

`minipock_navigation2/launch/robot.launch.py` lance le reste de Nav2 pour un robot, en incluant `navigation_launch.py` de `nav2_bringup` sous le namespace du robot :

- les serveurs tournent dans un conteneur de composants `/<ns>/nav2_container`, gérés par `/<ns>/lifecycle_manager_navigation` : `controller_server`, `planner_server`, `smoother_server`, `behavior_server`, `bt_navigator`, `waypoint_follower`, `velocity_smoother`, `collision_monitor`, `docking_server`, `route_server` ;
- le conteneur reçoit lui aussi le fichier de paramètres : les costmaps, créées à l'intérieur des serveurs, lisent leurs paramètres dans les arguments du processus ;
- `SetRemap('/tf', '/tf')` et `SetRemap('/tf_static', '/tf_static')` avant l'include annulent les remaps de `nav2_bringup` vers `tf` : tout reste sur le `/tf` global ;
- `use_composition` est converti en `True` ou `False` avant l'include, car `navigation_launch.py` l'évalue en Python.

Chaîne de vitesse : le contrôleur et le behavior server publient sur `cmd_vel_nav`, le velocity smoother lisse vers `cmd_vel_smoothed`, le collision monitor publie `cmd_vel`.

`docking_server` fait partie des nœuds gérés par `navigation_launch.py` : il a un plugin `SimpleNonChargingDock` et aucun dock déclaré, ce qui lui permet de s'activer sans servir. `route_server` démarre sans graphe de routes.

Pour lancer Nav2 d'un seul robot, avec un fichier de paramètres déjà rendu et la localisation lancée à part :

```shell
ros2 launch minipock_navigation2 robot.launch.py namespace:=minipock_0 params_file:=<fichier rendu> use_sim_time:=true
```

## Mode SLAM

Avec `slam:=true`, `sim.launch.py` et `real.launch.py` cartographient au lieu de se localiser sur une carte existante :

```shell
ros2 launch minipock_bringup sim.launch.py slam:=true config:=<fichier d'un seul robot>
```

- Le `map_server` et les AMCL ne sont pas lancés. À leur place, `cartographer.launch.py` (fonction `slam_actions` de `minipock_bringup.localization`) tourne pour l'unique robot avec `map_topic:=/map`.
- Cartographer publie la carte sur `/map` (fiable, transient local, compatible avec la couche statique du costmap global) et `map → <ns>/odom`. Nav2 navigue sur cette carte pendant qu'elle grandit.
- Le repère `map` part de la pose de départ du robot, pas de l'origine du monde : les buts se donnent dans ce repère.
- Le champ `map` du fichier de flotte est ignoré.
- Une flotte de plusieurs robots est refusée avec une erreur : la cartographie collective n'est pas prise en charge.

Cette commande reste pratique pour obtenir une carte et naviguer dessus dans la foulée. Pour sauvegarder la carte, voir [Cartographier son espace](../utilisateur/4-cartographier.md).

## Paramètres

Les paramètres d'un robot sont fusionnés au lancement par `minipock_bringup.nav2_params.render_params_file`, dans cet ordre :

1. `minipock_navigation2/param/common.yaml` : tout ce qui ne dépend pas de la cinématique ;
2. la surcouche de la cinématique, `differential.yaml` ou `holonomic.yaml` ;
3. la surcouche du robot, si le champ `nav2_params` du fichier de flotte en donne une.

Règles de fusion :

- les dictionnaires sont fusionnés clé par clé, la couche du dessus gagne ;
- une liste de la couche du dessus remplace toute la liste du dessous (par exemple `max_velocity` du velocity smoother) ;
- une clé sans valeur (`vx_max:` seul) est refusée avec le chemin de la clé dans le message.

Le fichier rendu est écrit dans `/tmp` (`nav2_<ns>_*.yaml`), avec ces marqueurs remplacés :

| Marqueur | Valeur |
| --- | --- |
| `<robot_namespace>` | namespace du robot, par exemple `minipock_0` ; sert à préfixer les frames |
| `<x>`, `<y>`, `<yaw>` | position de départ du robot, pose initiale de l'AMCL |

Pour regarder le fichier rendu d'un robot, dans le conteneur :

```shell
python3 -c "from minipock_bringup.nav2_params import render_params_file; print(render_params_file('holonomic', 'minipock_0', 6.2, -5.5, 0.0))"
```

Conventions du fichier :

- les clés racine n'ont pas de namespace (`amcl:`, `controller_server:`) : les launches les rangent sous celui du robot ;
- les frames du robot portent le marqueur (`<robot_namespace>/base_footprint`), la frame globale est `map` ;
- les topics sont relatifs (`scan`, `odom`), sauf la carte (`/map`) et les sources d'observation des costmaps (`/<robot_namespace>/scan`) : les costmaps vivent dans `<ns>/local_costmap` et `<ns>/global_costmap`, où un topic relatif ne désignerait pas le scan du robot.

### Choix communs

| Élément | Choix |
| --- | --- |
| Contrôleur | MPPI, 20 Hz, 56 pas de 0,05 s, 2000 trajectoires |
| Planificateur | NavFn (Dijkstra), tolérance 0,5 m |
| Lissage du chemin | `SimpleSmoother` |
| Velocity smoother | boucle ouverte (`OPEN_LOOP`), 20 Hz |
| Collision monitor | polygone `FootprintApproach` : ralentit pour rester à plus de 1,2 s d'une collision |
| Empreinte | cercle de 0,17 m de rayon, gonflement 0,45 m |
| Costmap locale | 3 m sur 3 m, 5 cm, couche d'obstacles 2D sur le scan |
| Costmap globale | couche statique sur `/map`, couche d'obstacles, gonflement |
| AMCL | 500 à 2000 particules, portée laser 12 m, `likelihood_field`, les 132 points du scan (`max_beams`), `alpha4` à 0,02 |
| Tolérance d'arrivée | 0,15 m et 0,15 rad |

Le velocity smoother est en boucle ouverte : ses limites s'appliquent à partir de la dernière commande envoyée. En boucle fermée, sa sortie part de la vitesse mesurée et ne borne que sa variation, sans jamais la ramener sous `max_velocity` : un à-coup de l'odométrie irait droit dans `cmd_vel`. C'est ce qui arrivait avec l'odométrie du robot holonome simulé, dont le plugin Gazebo publie une vitesse angulaire d'environ 62 rad/s pendant 0,1 s à chaque passage du cap par -2π/3, et le robot recevait jusqu'à 50 rad/s.

`amcl.alpha4` (bruit de translation par radian de rotation, appliqué dans les deux modèles de mouvement) vaut 0,02 au lieu de 0,2 : avec la valeur par défaut, quelques tours sur place laissaient l'estimation à 0,15 à 0,25 m de la position réelle en simulation, et 0,09 m au plus après réglage. La tolérance d'arrivée de 0,15 m reste au-dessus de cette erreur. Ces deux valeurs viennent de la simulation (odométrie exacte) : à vérifier sur le robot réel, dont les roues glissent en rotation.

`controller_server.min_y_velocity_threshold` vaut 0,001 : la valeur par défaut de Nav2 (0,5) annulerait la vitesse latérale lue dans l'odométrie du robot holonome.

Les bornes d'accélération de MPPI sont symétriques (`ax_min = -ax_max`, `ay_min = -ay_max`, vérifié par `test_mppi_acceleration_symmetric`). MPPI borne chaque commande tirée à `[v + ax_min·dt, v + ax_max·dt]` autour de la vitesse mesurée `v` : avec une décélération plus forte que l'accélération, la commande moyenne retombe sous `v` à chaque cycle et le robot ne démarre pas (« Failed to make progress »). La décélération plus forte reste possible dans le velocity smoother.

### Surcouches par cinématique

| Paramètre | `differential.yaml` | `holonomic.yaml` |
| --- | --- | --- |
| Modèle de mouvement de l'AMCL | `DifferentialMotionModel` | `OmniMotionModel` |
| Modèle de MPPI | `DiffDrive`, `vy_max` 0 | `Omni`, `vy_max` 0,5 m/s |
| Vitesses max du velocity smoother (x, y, rotation) | 0,5 ; 0 ; 1,5 | 0,5 ; 0,5 ; 1,5 |
| Vitesses min | -0,25 ; 0 ; -1,5 | -0,25 ; -0,5 ; -1,5 |
| Accélérations max | 0,7 ; 0 ; 3,0 | 0,7 ; 0,7 ; 3,0 |
| Décélérations max | -1,5 ; 0 ; -3,0 | -1,5 ; -1,5 ; -3,0 |

### Surcouche d'un robot

Le champ `nav2_params` d'un robot (voir [Configuration de flotte](./4-configuration-de-flotte.md#champs-dun-robot)) donne un fichier YAML qui ne contient que les clés à changer, avec la même structure que `common.yaml`. Exemple pour ralentir un robot :

```yaml
controller_server:
  ros__parameters:
    FollowPath:
      vx_max: 0.3
velocity_smoother:
  ros__parameters:
    max_velocity: [0.3, 0.0, 1.5]
```

- Le fichier se donne par son chemin, ou par son nom s'il est installé dans `minipock_navigation2/param`.
- Les listes se remplacent en entier : la liste `max_velocity` ci-dessus doit être complète et rester cohérente avec la cinématique du robot.
- Les limites de MPPI, du velocity smoother et du behavior server doivent rester cohérentes entre elles.
- Un chemin relatif se lit depuis le dossier du fichier de flotte, pas depuis le dossier de lancement (voir [Configuration de flotte](./4-configuration-de-flotte.md#champs-dun-robot)).
- Les tests de `minipock_bringup` vérifient les fichiers livrés, pas les surcouches propres à un robot : une surcouche qui dépasse les limites du robot réel n'est pas détectée.

## Limites du robot réel

Le firmware de la stack moteur (`minipock_mbed-rbdc`) borne les consignes. Les paramètres Nav2 restent en dessous, avec des valeurs de départ prudentes :

| Grandeur | Limite du firmware | Valeur dans Nav2 |
| --- | --- | --- |
| Vitesse linéaire | 2 m/s | 0,5 m/s en avant, 0,25 m/s en arrière ; 0,5 m/s en latéral (holonome) |
| Accélération linéaire | 0,7 m/s² | 0,7 m/s² |
| Décélération linéaire | 3,4 m/s² | 1,5 m/s² dans le velocity smoother, 0,7 m/s² dans MPPI |
| Vitesse angulaire | 3π rad/s (9,42) | 1,5 rad/s |
| Accélération angulaire | π rad/s² (3,14) | 3,0 rad/s² |

MPPI (`vx_max`, `vx_min`, `vy_max`, `wz_max`, `ax_max`, `ax_min`, `ay_max`, `ay_min`, `az_max`), le velocity smoother et le behavior server (`max_rotational_vel`, `rotational_acc_lim`) partagent ces valeurs. Le test `test_limits_within_robot_capabilities` vérifie qu'aucune ne dépasse les limites du firmware, et `test_controller_and_smoother_agree` que contrôleur et velocity smoother s'accordent. Si le firmware change ses limites, mettre à jour les constantes en tête de `minipock_bringup/test/test_nav2_params.py`.

La géométrie différentielle de la simulation (entraxe 0,328 m, rayon de roue 0,0355 m) reprend celle du firmware.

## Réglage

Le réglage de la navigation passe par les couches de paramètres décrites plus haut, et se mesure avec un banc de buts en simulation.

### Où changer un paramètre

| Besoin | Où |
| --- | --- |
| Valeur commune à tous les robots | `minipock_navigation2/param/common.yaml` |
| Valeur propre à une cinématique | `differential.yaml` ou `holonomic.yaml` |
| Valeur propre à un robot, sans toucher aux fichiers livrés | surcouche donnée par `nav2_params` dans le fichier de flotte |

La surcouche d'un robot ne contient que les clés à changer, avec la structure de `common.yaml` (voir [Surcouche d'un robot](#surcouche-dun-robot)). Pour ralentir le seul `minipock_1` :

```yaml
# ralentir.yaml, à côté du fichier de flotte
controller_server:
  ros__parameters:
    FollowPath:
      vx_max: 0.3
velocity_smoother:
  ros__parameters:
    max_velocity: [0.3, 0.0, 1.5]
```

```yaml
# ma_flotte.yaml
fleet:
  "1":
    mode: differential
    position: [8.05, -6.3]
    nav2_params: "ralentir.yaml"
```

Les listes se remplacent en entier, et les limites de MPPI, du velocity smoother et du behavior server doivent rester cohérentes entre elles et sous celles du firmware (voir [Limites du robot réel](#limites-du-robot-réel)). Le fichier rendu, avec les marqueurs remplacés, permet de vérifier ce que le robot reçoit (voir [Paramètres](#paramètres)).

### Mesurer avec `nav_benchmark`

`nav_benchmark` (paquet `minipock_bringup`) envoie une suite de buts à chaque robot d'une simulation en cours et écrit un tableau Markdown : succès, durée en temps simulé, chemin parcouru rapporté à la distance couverte, dégagement minimal tiré du scan, changements de signe de la vitesse angulaire à moins de 0,5 m du but, dérive de cap pour les buts qui doivent garder leur cap (déplacement latéral d'un robot holonome) et erreur finale de position et de cap. Les robots font leurs buts en parallèle, et reviennent à leur point de départ entre deux répétitions.

Le dépôt fournit une flotte et une suite de buts dans le monde `empty_room_world` : ligne droite, demi-tour sur place, but derrière le robot, déplacement latéral (holonome) et but à 0,3 m d'un mur. Dans le conteneur, depuis la racine du dépôt (`/workspaces/minipock` avec `docker compose`), lancer la simulation :

```shell
ros2 launch minipock_bringup sim.launch.py headless:=true rviz:=false \
  config:=/workspaces/minipock/minipock_bringup/test/data/benchmark_fleet.yaml
```

puis, dans un second terminal, quand Nav2 est actif :

```shell
ros2 run minipock_bringup nav_benchmark --ros-args -p use_sim_time:=true \
  -p "robots:=[minipock_0, minipock_1]" \
  -p goals_file:=/workspaces/minipock/minipock_bringup/test/data/benchmark_goals.yaml -p repeat:=3
```

Le fichier de buts associe à chaque namespace une pose `start` et une liste `goals` (`name`, `pose` `[x, y, yaw]` dans `map`, et `keep_yaw: true` si le cap doit rester fixe). Pour comparer deux réglages, lancer le banc avant et après la modification et comparer les tableaux. La commande sort en erreur si `/clock` n'arrive pas en 30 s, si un serveur d'action manque ou si un but n'a pas de ligne dans le tableau.

Les valeurs mesurées sont celles de la simulation : elles ne remplacent pas un essai sur le robot réel.

### État du réglage

Le réglage fin du franchissement des portes est en cours : les paramètres actuels sont des valeurs de départ prudentes, qui n'ont pas été réglées pour des passages étroits. Le tableau de résultats avant et après réglage sera ajouté ici une fois ce réglage terminé.

## Envoyer des buts par programme

Chaque robot expose les actions de Nav2 sous son namespace. Un but se donne dans la frame `map` :

```shell
ros2 action send_goal /minipock_1/navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 8.5, y: -5.1}, orientation: {w: 1.0}}}}"
```

Les autres actions utiles sont `/<ns>/navigate_through_poses` (une suite de poses) et `/<ns>/follow_waypoints` (des points de passage). Pour un client Python, le test d'intégration `minipock_bringup/test/test_sim_nav2.py` envoie un but `NavigateToPose` à chaque robot avec un `ActionClient` de `rclpy`.

## Nœuds et topics

La liste des nœuds de localisation et de Nav2, avec leurs entrées et sorties, est dans [Architecture](./1-architecture.md#localisation-et-navigation). Topics utiles pour suivre un robot dans RViz ou en ligne de commande :

| Topic | Type | Contenu |
| --- | --- | --- |
| `/<ns>/amcl_pose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | pose estimée par l'AMCL |
| `/<ns>/particle_cloud` | `nav2_msgs/msg/ParticleCloud` | particules de l'AMCL |
| `/<ns>/initialpose` | `geometry_msgs/msg/PoseWithCovarianceStamped` | position initiale donnée à la main |
| `/<ns>/goal_pose` | `geometry_msgs/msg/PoseStamped` | but posé dans RViz |
| `/<ns>/plan`, `/<ns>/plan_smoothed` | `nav_msgs/msg/Path` | chemin global, brut puis lissé |
| `/<ns>/optimal_trajectory` | `nav_msgs/msg/Path` | trajectoire choisie par MPPI |
| `/<ns>/local_costmap/costmap`, `/<ns>/global_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` | costmaps |
| `/<ns>/local_costmap/published_footprint` | `geometry_msgs/msg/PolygonStamped` | empreinte du robot |
| `/<ns>/cmd_vel_nav`, `/<ns>/cmd_vel_smoothed`, `/<ns>/cmd_vel` | `geometry_msgs/msg/Twist` | chaîne de vitesse |
| `/<ns>/collision_monitor_state` | `nav2_msgs/msg/CollisionMonitorState` | action en cours du collision monitor |
| `/<ns>/speed_limit` | `nav2_msgs/msg/SpeedLimit` | limite de vitesse imposée au contrôleur |
