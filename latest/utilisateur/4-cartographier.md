---
title: Cartographier son espace
sidebar_position: 4
---

La cartographie (SLAM, localisation et cartographie simultanées) construit une carte de l'espace à partir du LiDAR et de l'odométrie pendant qu'on déplace le robot. MiniPock utilise Cartographer. La carte obtenue sert ensuite à la navigation.

On cartographie avec un seul robot à la fois. Cartographer publie lui-même la position du robot sur la carte : il ne doit pas tourner en même temps que la localisation (AMCL) de ce robot, qui la publie aussi. Il y a deux façons de le lancer :

- avec l'option `slam:=true` de `sim.launch.py` ou `real.launch.py`, qui lance en une commande le robot, Cartographer et la navigation sur la carte qui se construit ;
- avec les launches d'un robot, un par terminal, sans `sim.launch.py` ni `real.launch.py` : c'est la cartographie seule, sans Nav2.

Les commandes se lancent dans le conteneur, chacune dans son terminal, après `source /workspaces/install/setup.bash`. Les exemples utilisent le robot `minipock_0`.

## Cartographier et naviguer avec `slam:=true`

Le fichier de flotte ne doit déclarer qu'un robot : avec plusieurs, le launch s'arrête sur une erreur qui le dit. Exemple en simulation, avec un fichier `un_robot.yaml` :

```yaml
namespace: minipock_
world: "empty_room_world"
map: "empty_room_map"
rviz: "fleet"
fleet:
  "0":
    mode: differential
    position: [2.5, -5.0]
```

```shell
ros2 launch minipock_bringup sim.launch.py config:=/workspaces/minipock/un_robot.yaml slam:=true
```

Sur le robot réel, la commande est la même avec `real.launch.py` et un fichier d'un seul robot. Dans ce mode :

- `map_server` et AMCL ne sont pas lancés : Cartographer construit la carte et la publie sur `/map`, et Nav2 navigue sur cette carte pendant qu'elle grandit ;
- le champ `map` du fichier de flotte est ignoré ;
- le repère `map` part de la position de départ du robot, pas de l'origine du monde : un but se donne dans ce repère ;
- la fenêtre RViz propre à Cartographer n'est pas ouverte : la carte se voit dans le RViz du launch d'entrée (`rviz:=true`, actif par défaut en simulation, à demander en réel).

Pour sauvegarder la carte, voir [Sauvegarder la carte](#sauvegarder-la-carte).

## Lancer la cartographie sur le robot réel

Dans l'image `real`, le robot réglé et allumé (voir [Premier démarrage](./2-premier-demarrage.md)) :

1. L'agent micro-ROS :

   ```shell
   ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888
   ```

2. La description du robot, avec sa cinématique (`differential` ou `holonomic`) :

   ```shell
   ros2 launch minipock_description description.launch.py namespace:=minipock_0 mode:=differential
   ```

3. La mise en forme de l'odométrie et du scan :

   ```shell
   ros2 launch minipock_bringup robot.launch.py namespace:=minipock_0
   ```

4. Cartographer et sa fenêtre RViz :

   ```shell
   ros2 launch minipock_cartographer cartographer.launch.py namespace:=minipock_0
   ```

## Lancer la cartographie en simulation

Dans l'image `simulation` :

1. Le monde, ici `office` :

   ```shell
   ros2 launch minipock_gz world.launch.py world:=office
   ```

2. La description du robot, en temps simulé :

   ```shell
   ros2 launch minipock_description description.launch.py namespace:=minipock_0 mode:=differential use_sim_time:=true
   ```

3. Le robot dans le monde, à une position libre :

   ```shell
   ros2 launch minipock_gz robot.launch.py namespace:=minipock_0 x:=6.2 y:=-5.5
   ```

4. Cartographer, en temps simulé :

   ```shell
   ros2 launch minipock_cartographer cartographer.launch.py namespace:=minipock_0 use_sim_time:=true
   ```

## Construire la carte

La carte se construit dans RViz au fur et à mesure que le robot se déplace. Le robot se pilote au clavier pendant ce temps (voir [Piloter le robot](./3-piloter-le-robot.md)) : avancer lentement, passer près des murs et revenir sur ses pas pour refermer les boucles.

![Cartographie dans RViz](../../img/2064346604.png)

Options de `cartographer.launch.py` :

| Argument | Défaut | Rôle |
| --- | --- | --- |
| `namespace` | `minipock_0` | robot cartographié |
| `use_sim_time` | `false` | `true` en simulation |
| `resolution` | `0.05` | taille d'une case de la carte, en mètres |
| `start_rviz` | `true` | ouvrir RViz sur la carte en cours |

## Sauvegarder la carte

Une fois la zone couverte, et sans arrêter Cartographer, la carte s'enregistre avec l'outil `map_saver_cli` du paquet `nav2_map_server`. Avec les launches d'un robot, la carte est publiée sur `/<namespace>/map` : il faut donner ce topic avec `-t`. Avec `slam:=true`, elle est sur `/map`, le topic par défaut de l'outil. En simulation :

```shell
ros2 run nav2_map_server map_saver_cli -t /minipock_0/map -f ma_carte --ros-args -p use_sim_time:=true
```

Sur le robot réel, la même commande sans `--ros-args -p use_sim_time:=true`.

L'outil produit deux fichiers :

- `<nom>.pgm` : l'image de la grille d'occupation ;
- `<nom>.yaml` : la résolution, l'origine et les seuils d'occupation de la carte.

L'option `-f` donne le chemin et le nom des fichiers, sans extension. Sans cette option, les fichiers s'appellent `map.pgm` et `map.yaml` et sont écrits dans le dossier courant.

## Utiliser la carte pour naviguer

La navigation charge les cartes installées par le paquet `minipock_navigation2`. Pour utiliser la nouvelle carte :

1. Copier `ma_carte.pgm` et `ma_carte.yaml` dans `minipock_navigation/minipock_navigation2/map/` du dépôt `minipock`.
2. Recompiler l'espace de travail :

   ```shell
   cd /workspaces
   colcon build --symlink-install --merge-install
   source install/setup.bash
   ```

3. Dans le fichier de flotte, mettre `map: "ma_carte"` (le nom des fichiers, sans extension). Voir [Plusieurs robots](./6-plusieurs-robots.md#décrire-la-flotte).

La carte a pour origine l'endroit où le robot a commencé la cartographie. Les positions de départ du fichier de flotte se donnent dans ce repère.
