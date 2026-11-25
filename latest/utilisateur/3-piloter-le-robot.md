---
title: Piloter le robot
sidebar_position: 3
---

Le paquet `minipock_teleop` fournit deux téléopérations au clavier. Elles publient des commandes de vitesse (`geometry_msgs/msg/Twist`) sur le topic `cmd_vel` d'un robot, réel ou simulé.

:::warning

Le robot garde la dernière consigne de vitesse reçue. Si la téléopération s'arrête sans envoyer de vitesse nulle, ou si la liaison Wi-Fi coupe, il continue sur sa lancée. Garder le robot dans un espace dégagé et à portée de main.

:::

## Avant de commencer

- Le robot est relié au PC (voir [Premier démarrage](./2-premier-demarrage.md)) ou tourne en simulation.
- Les commandes se lancent dans le conteneur, après `source /workspaces/install/setup.bash`.
- Le paramètre `namespace` prend le namespace du robot sans `/`, par exemple `minipock_0`.

Les deux téléopérations n'envoient que `linear.x` et `angular.z` : un robot holonome avance, recule et tourne, mais ne se déplace pas latéralement au clavier.

## Téléopération pas à pas

Chaque appui sur une touche augmente ou diminue la consigne, que le robot garde quand on relâche la touche.

```shell
ros2 run minipock_teleop teleop_keyboard --ros-args -p namespace:=minipock_0
```

| Touche | Effet |
| --- | --- |
| `z` | vitesse linéaire + 0,1 m/s |
| `s` | vitesse linéaire - 0,1 m/s |
| `q` | vitesse angulaire + 0,2 rad/s (vers la gauche) |
| `d` | vitesse angulaire - 0,2 rad/s (vers la droite) |
| `x` | arrêt |
| `Ctrl+C` | arrêt et sortie |

La consigne est bornée à 2 m/s et 12 rad/s, et la vitesse envoyée rejoint la consigne par paliers. Le terminal doit garder le focus.

Cette téléopération cherche le namespace parmi ceux des nœuds ROS en cours. Si le namespace demandé n'existe pas, elle prend le premier trouvé et l'écrit dans le terminal. Elle a besoin d'au moins un nœud ROS dans le namespace du robot (pile du robot réel ou simulation lancée) : avec l'agent micro-ROS seul, elle s'arrête sur une erreur. Dans ce cas, utiliser la téléopération FPS.

## Téléopération FPS

Le robot bouge tant qu'une touche est enfoncée, comme dans un jeu vidéo.

```shell
ros2 run minipock_teleop teleop_fps --ros-args -p namespace:=minipock_0
```

| Touche | Effet tant qu'elle est enfoncée |
| --- | --- |
| `z` | avance à 1 m/s |
| `s` | recule à 1 m/s |
| `q` | tourne à gauche à 2 rad/s |
| `d` | tourne à droite à 2 rad/s |
| `b` | active ou coupe le boost (vitesses multipliées par 10) |

Relâcher une touche remet l'axe correspondant à zéro.

- La lecture du clavier passe par `pynput`, qui demande une session graphique X11 (variable `DISPLAY`, voir `xhost` dans [Premier démarrage](./2-premier-demarrage.md)). Elle capte les touches tapées dans n'importe quelle fenêtre du bureau.
- Si le topic `/<namespace>/cmd_vel` n'existe pas, le nœud prend le premier topic contenant `cmd_vel`.
- En boost, la consigne (10 m/s, 20 rad/s) dépasse les limites du robot données dans [Présentation et caractéristiques](./1-presentation.md#limites-de-vitesse). À réserver aux essais en espace dégagé.

## Vérifier les commandes envoyées

Dans un autre terminal :

```shell
ros2 topic echo /minipock_0/cmd_vel
```

Pour arrêter le robot depuis la ligne de commande :

```shell
ros2 topic pub --once /minipock_0/cmd_vel geometry_msgs/msg/Twist "{}"
```
