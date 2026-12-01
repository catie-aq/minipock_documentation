---
title: Naviguer
sidebar_position: 5
---

La navigation déplace le robot jusqu'à un but choisi sur une carte, en évitant les obstacles. Elle s'appuie sur Nav2 : le robot se localise sur une carte existante à partir du LiDAR et de l'odométrie, planifie un chemin, puis le suit. La carte vient de la [cartographie](./4-cartographier.md).

Un seul launch démarre tout : robots, localisation, navigation et RViz. Il lit un fichier de flotte qui donne la carte, puis la cinématique et la position de départ de chaque robot (voir [Plusieurs robots](./6-plusieurs-robots.md#décrire-la-flotte)). Les commandes se lancent dans le conteneur, après `source /workspaces/install/setup.bash`.

:::warning

Le robot garde la dernière consigne de vitesse reçue. Si la navigation s'arrête brutalement ou si la liaison Wi-Fi coupe, il continue sur sa lancée (voir [Dépannage](./9-depannage.md#le-robot-continue-davancer-après-une-coupure)). Garder le robot à portée de main pendant les essais.

:::

## Lancer la navigation sur le robot réel

Dans l'image `real`, les robots réglés et allumés, et aucun agent micro-ROS déjà lancé (le launch démarre le sien) :

```shell
ros2 launch minipock_bringup real.launch.py rviz:=true
```

Sans argument `config`, le launch lit `minipocks_real.yaml`, livré avec le dépôt : carte `catie` et deux robots, `minipock_0` holonome et `minipock_1` différentiel, tous deux en (0, 0). Pour un autre espace ou une autre flotte, écrire son propre fichier et le donner en argument :

```shell
ros2 launch minipock_bringup real.launch.py config:=/workspaces/minipock/ma_flotte.yaml rviz:=true
```

Un robot déclaré dans le fichier mais éteint n'empêche pas les autres de fonctionner : sa pile attend ses données.

## Lancer la navigation en simulation

Dans l'image `simulation` :

```shell
ros2 launch minipock_bringup sim.launch.py
```

La simulation lance Gazebo, les robots, la navigation et RViz. Voir [Simuler sans robot](./7-simuler-sans-robot.md).

## Donner la position initiale

Chaque robot part de la position déclarée pour lui dans le fichier de flotte, dans le repère de la carte. Si le robot réel est posé ailleurs, ou si sa position dans RViz ne colle plus aux murs, il faut la lui redonner :

- Dans RViz, choisir l'outil 2D Pose Estimate du robot concerné : la configuration `fleet` a un outil par robot.
- Cliquer sur la carte à l'endroit où se trouve le robot, puis faire glisser la flèche verte dans la direction vers laquelle il est tourné.
- Le nuage de particules du robot se resserre autour de la nouvelle position quand le robot se déplace.

En ligne de commande, la position initiale se publie sur `/<namespace>/initialpose` :

```shell
ros2 topic pub --once /minipock_1/initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{header: {frame_id: map}, pose: {pose: {position: {x: 8.05, y: -6.3}, orientation: {w: 1.0}}}}"
```

## Envoyer un but

- Dans RViz, choisir l'outil Nav2 Goal du robot concerné.
- Cliquer sur la carte à l'endroit visé, puis faire glisser la flèche verte dans la direction que le robot doit avoir à l'arrivée. La base de la flèche donne la position (x, y), son orientation donne l'angle.
- Le robot part dès que le but est posé. Il s'arrête à moins de 15 cm du but, avec un écart de cap d'au plus 0,15 rad.

![Navigation dans RViz](../../img/1887772889.png)

En ligne de commande, un but se donne dans le repère `map` :

```shell
ros2 action send_goal /minipock_1/navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: map}, pose: {position: {x: 8.5, y: -5.1}, orientation: {w: 1.0}}}}"
```

`orientation` est un quaternion : `{w: 1.0}` tourne le robot vers les x croissants de la carte à l'arrivée.

## Vitesses

Sur le robot réel, la navigation applique un profil prudent : 0,3 m/s en marche avant (et en latéral pour un robot holonome), 0,25 m/s en marche arrière pour un holonome et 0,15 m/s pour un différentiel, 1,0 rad/s en rotation. C'est bien en dessous des [limites du robot](./1-presentation.md#limites-de-vitesse), parce que le robot garde la dernière consigne reçue si la liaison coupe : plus il va lentement, moins il va loin avant qu'on puisse l'arrêter. Le profil s'applique sans rien configurer.

En simulation, un robot différentiel va jusqu'à 0,5 m/s et 1,5 rad/s, un robot holonome jusqu'à 0,75 m/s dans toutes les directions et 2,0 rad/s. Les paramètres se règlent par robot : voir [Navigation](../developpeur/6-navigation.md#paramètres).
