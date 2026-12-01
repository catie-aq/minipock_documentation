---
title: Simuler sans robot
sidebar_position: 7
---

La simulation fait tourner un ou plusieurs MiniPock dans Gazebo Harmonic, avec les mêmes topics et les mêmes frames que les robots réels. La téléopération, la cartographie et la navigation s'utilisent de la même façon qu'en réel.

## Prérequis

Le plus simple est d'utiliser le conteneur de simulation, qui contient Gazebo Harmonic et toutes les dépendances :

```shell
docker compose run minipock-simulation
```

La compilation de l'espace de travail est la même que pour le robot réel (voir [Premier démarrage](./2-premier-demarrage.md#installer-lenvironnement-sur-le-pc)). Hors conteneur, installer [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install).

## Lancer la simulation

Dans le conteneur, après `source /workspaces/install/setup.bash` :

```shell
ros2 launch minipock_bringup sim.launch.py
```

Ce launch démarre, à partir du fichier de flotte `minipocks.yaml` :

- Gazebo, avec le monde de bureaux `office` ;
- deux robots : `minipock_0` holonome et `minipock_1` différentiel, dans l'open space ;
- la carte `office`, la localisation et la navigation de chaque robot ;
- RViz, qui montre la carte et les deux robots.

![Monde office dans Gazebo](../../img/simulation/office_perspective.jpg)

Options :

| Argument | Défaut | Rôle |
| --- | --- | --- |
| `config` | `minipocks.yaml` | fichier de flotte : chemin d'un fichier, ou nom d'un fichier fourni |
| `slam` | `false` | `true` : Cartographer construit la carte à la place de la carte du fichier de flotte (un seul robot, voir [Cartographier son espace](./4-cartographier.md#cartographier-et-naviguer-avec-slamtrue)) |
| `rviz` | `true` | ouvrir RViz |
| `headless` | `false` | lancer Gazebo sans fenêtre |

Par exemple, sans RViz :

```shell
ros2 launch minipock_bringup sim.launch.py rviz:=false
```

## Choisir le monde

Le monde et la carte se choisissent dans le fichier de flotte (champs `world` et `map`). Mondes fournis :

| Monde (`world`) | Carte (`map`) | Contenu |
| --- | --- | --- |
| `office` | `office` | bureaux meublés d'environ 15 m sur 15 m, monde par défaut ; les passages les plus étroits sont des portes de 0,65 m |
| `empty_room_world` | `empty_room_map` | salle vide |
| `minipock_world` | aucune | ancien monde, qui charge ses modèles depuis Internet : il demande un accès réseau |

Pour changer de monde, copier `minipocks.yaml`, modifier `world`, `map` et les positions de départ (elles doivent tomber dans une zone libre du nouveau monde), puis lancer avec ce fichier :

```shell
ros2 launch minipock_bringup sim.launch.py config:=/workspaces/minipock/ma_flotte.yaml
```

Le repère de la carte d'un monde est celui de Gazebo : une position lue dans Gazebo est une position sur la carte.

## Ajouter un robot

Ajouter un bloc dans `fleet` du fichier de flotte, avec un identifiant nouveau, entre guillemets :

```yaml
fleet:
  "0":
    mode: holonomic
    position: [6.2, -5.5]
  "1":
    mode: differential
    position: [8.05, -6.3]
  "2":
    mode: differential
    position: [7.0, -6.5]
```

- La position doit tomber dans une zone libre de la carte, à distance des autres robots.
- Une simulation compte au plus 18 robots.
- La configuration RViz fournie n'affiche que `minipock_0` et `minipock_1` : le troisième robot tourne, mais il faut l'ajouter dans RViz pour le voir (voir [Plusieurs robots](./6-plusieurs-robots.md#décrire-la-flotte)).

## Simuler sans écran

Sur une machine sans écran (serveur, CI), Gazebo tourne sans fenêtre avec `headless:=true`. Sans carte graphique, il faut en plus le rendu logiciel :

```shell
export LIBGL_ALWAYS_SOFTWARE=1
ros2 launch minipock_bringup sim.launch.py headless:=true rviz:=false
```

En rendu logiciel, le LiDAR simulé est calculé par le processeur : avec deux robots, la simulation tourne bien moins vite que le temps réel. Les commandes et les durées suivent l'horloge de la simulation.

## Utiliser la simulation

Une fois la simulation lancée, les autres outils se lancent comme pour un robot réel : [Piloter le robot](./3-piloter-le-robot.md), [Naviguer](./5-naviguer.md). Pour cartographier un monde, utiliser `slam:=true` avec une flotte d'un seul robot, ou lancer la cartographie robot par robot, sans `sim.launch.py` : voir [Cartographier son espace](./4-cartographier.md).

Un outil lancé à part pendant la simulation doit suivre l'horloge de Gazebo, avec `--ros-args -p use_sim_time:=true` (les téléopérations n'en ont pas besoin).

Le fonctionnement de la simulation (ponts, capteurs, ajout d'un monde) est décrit dans [Simulation](../developpeur/5-simulation.md).
