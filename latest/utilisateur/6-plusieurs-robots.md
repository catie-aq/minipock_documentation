---
title: Plusieurs robots
sidebar_position: 6
---

Plusieurs MiniPock peuvent tourner ensemble, en réel comme en simulation. Chaque robot a son namespace (`minipock_0`, `minipock_1`…), et tous partagent la même carte et le même arbre de transformations, ce qui permet de voir toute la flotte dans une seule fenêtre RViz.

Chaque robot a sa propre localisation et sa propre navigation : un but envoyé à un robot ne concerne que lui. Les robots ne se coordonnent pas entre eux ; chacun voit les autres au LiDAR comme des obstacles. La coordination de flotte relève d'Open-RMF (voir [Mission Open-RMF](../developpeur/8-mission-open-rmf.md)).

![Deux MiniPock dans Gazebo](../../img/multi_robot/multi_minipock.png)

## Décrire la flotte

La flotte se décrit dans un fichier YAML. Exemple pour deux robots :

```yaml
namespace: minipock_
world: "office"
map: "office"
rviz: "fleet"
fleet:
  "0":
    mode: holonomic
    position: [6.2, -5.5]
  "1":
    mode: differential
    position: [8.05, -6.3, 1.57]
```

- `namespace` : préfixe des noms de robots. Avec `minipock_`, le robot `"0"` s'appelle `minipock_0`.
- `world` : monde Gazebo de la simulation (ignoré sur les robots réels, mais obligatoire).
- `map` : carte de la navigation, commune à tous les robots.
- `rviz` : configuration RViz, `fleet` pour la configuration fournie.
- `fleet` : un bloc par robot. L'identifiant (`"0"`, `"1"`) s'écrit entre guillemets.
- `mode` : `differential` ou `holonomic`.
- `position` : position de départ sur la carte, `[x, y]` en mètres ou `[x, y, angle]` avec l'angle en radians. `null` place le robot automatiquement autour de l'origine, sans tenir compte des murs : à réserver aux essais.

Le détail de chaque champ et les messages d'erreur sont dans [Configuration de flotte](../developpeur/4-configuration-de-flotte.md).

Deux fichiers sont fournis : `minipocks.yaml` pour la simulation et `minipocks_real.yaml` pour les robots réels. Pour sa propre flotte, copier l'un des deux, par exemple dans le dossier du dépôt monté dans le conteneur, et le modifier.

La configuration RViz `fleet` affiche `minipock_0` et `minipock_1`. Pour une flotte plus grande ou d'autres noms, il faut ajouter les affichages et les outils des autres robots dans RViz, puis enregistrer la configuration dans `minipock_navigation/minipock_navigation2/rviz/` et recompiler.

## Préparer les robots réels

Chaque robot réel doit avoir un namespace unique, réglé par sa console série ou son interface web (voir [Premier démarrage](./2-premier-demarrage.md)). Le namespace d'un robot est formé du préfixe de la flotte suivi de son identifiant : avec le préfixe `minipock_`, les robots `0` et `1` s'appellent `minipock_0` et `minipock_1`. Tous les robots pointent vers la même IP d'agent, celle du PC.

Le namespace réglé sur le robot, l'identifiant dans le fichier de flotte et la cinématique (`mode`) doivent correspondre au robot posé au sol. Deux robots avec le même namespace mélangent leurs topics (voir [Dépannage](./9-depannage.md#les-topics-de-deux-robots-se-mélangent)).

## Lancer une flotte

Sur les robots réels, dans l'image `real` :

```shell
ros2 launch minipock_bringup real.launch.py config:=/workspaces/minipock/ma_flotte.yaml rviz:=true
```

Un seul agent micro-ROS sert tous les robots.

En simulation, dans l'image `simulation` :

```shell
ros2 launch minipock_bringup sim.launch.py config:=/workspaces/minipock/ma_flotte.yaml
```

Une flotte simulée compte au plus 18 robots.

Pour vérifier que chaque robot est là, ses topics apparaissent sous son namespace :

```shell
ros2 topic list | grep -E "/minipock_[0-9]+/(odom|scan|cmd_vel)$"
```

## Piloter un robot de la flotte

Les téléopérations prennent le namespace du robot en paramètre (voir [Piloter le robot](./3-piloter-le-robot.md)) :

```shell
ros2 run minipock_teleop teleop_fps --ros-args -p namespace:=minipock_1
```

Une commande manuelle et la navigation publient sur le même topic `cmd_vel` : ne pas piloter au clavier un robot qui navigue vers un but.

## Envoyer des buts à plusieurs robots

Dans RViz, la configuration `fleet` a, pour chaque robot, son outil 2D Pose Estimate et son outil Nav2 Goal. Choisir l'outil du robot visé, puis poser la position ou le but comme pour un robot seul (voir [Naviguer](./5-naviguer.md)).

En ligne de commande, chaque robot a son action `navigate_to_pose` sous son namespace. Deux buts envoyés à deux robots s'exécutent en parallèle :

```shell
ros2 action send_goal /minipock_0/navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: map}, pose: {position: {x: 5.3, y: -6.0}, orientation: {w: 1.0}}}}" &
ros2 action send_goal /minipock_1/navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: map}, pose: {position: {x: 8.5, y: -5.1}, orientation: {w: 1.0}}}}"
```

## Arbre de transformations

Les positions de tous les robots sont rattachées à la même carte. Chaque robot a ses propres repères, préfixés par son namespace :

```mermaid
flowchart TD
  map["map (carte commune)"]
  map --> o0["minipock_0/odom"]
  o0 --> f0["minipock_0/base_footprint"]
  f0 --> b0["minipock_0/base_link"]
  b0 --> l0["minipock_0/lidar_link"]
  map --> o1["minipock_1/odom"]
  o1 --> f1["minipock_1/base_footprint"]
  f1 --> b1["minipock_1/base_link"]
  b1 --> l1["minipock_1/lidar_link"]
```

- `map → <robot>/odom` : correction de la position par la localisation du robot ;
- `<robot>/odom → <robot>/base_footprint` : odométrie des roues ;
- `<robot>/base_footprint → <robot>/base_link → …` : géométrie du robot.

L'arbre détaillé est dans [Architecture](../developpeur/1-architecture.md#arbre-tf).
