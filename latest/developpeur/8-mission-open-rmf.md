---
title: Mission Open-RMF
sidebar_position: 8
---

Open-RMF (Open Robotics Middleware Framework) répartit des tâches entre plusieurs robots, éventuellement de fabricants différents, en gérant les espaces partagés, les trajectoires et les conflits. Il vise des lieux comme des hôpitaux, des hôtels ou des universités, avec des portes, des ascenseurs et plusieurs flottes à coordonner. Le paquet `minipock_fleet_adapter` relie une flotte MiniPock à Open-RMF ; il a été mis au point en simulation sur une mission de patrouille.

Pour aller plus loin : le [livre Open-RMF](https://osrf.github.io/ros2multirobotbook/intro.html), le dépôt [open-rmf/rmf](https://github.com/open-rmf/rmf) et ses [démos](https://github.com/open-rmf/rmf_demos).

## Environnement

L'adaptateur a été développé avec ROS 2 Jazzy et Gazebo Harmonic. L'image Docker de simulation contient déjà Open-RMF (`ros-jazzy-rmf-dev`) et déclare les chemins des plugins Gazebo d'Open-RMF (`GZ_SIM_SYSTEM_PLUGIN_PATH`, `GZ_GUI_PLUGIN_PATH`). Hors de l'image :

```shell
sudo apt update && sudo apt install ros-jazzy-rmf-dev
export GZ_SIM_SYSTEM_PLUGIN_PATH=$GZ_SIM_SYSTEM_PLUGIN_PATH:/opt/ros/jazzy/lib/rmf_robot_sim_gz_plugins:/opt/ros/jazzy/lib/rmf_building_sim_gz_plugins
export GZ_GUI_PLUGIN_PATH=$GZ_GUI_PLUGIN_PATH:/opt/ros/jazzy/lib/rmf_robot_sim_gz_plugins:/opt/ros/jazzy/lib/rmf_building_sim_gz_plugins
```

L'adaptateur importe la bibliothèque Python `nudged`, absente de l'image et des dépendances du paquet. Dans le conteneur :

```shell
pip3 install --break-system-packages nudged
```

## Construire une carte

Les cartes Open-RMF se dessinent avec [Traffic Editor](https://osrf.github.io/ros2multirobotbook/traffic-editor.html). À partir d'un plan, on trace les murs, les sols et les étages, puis les voies de circulation que les robots pourront emprunter.

L'éditeur place des sommets (vertices) : des points nommés qui peuvent porter des attributs comme « zone de chargement » ou « zone de stationnement », et servir de point de départ à un robot. L'interface ne permet d'ajouter les attributs qu'un par un ; il est souvent plus rapide de les écrire directement dans le fichier `.building.yaml`. Pour poser un robot sur un sommet, il faut aussi l'ajouter à la main dans ce fichier, sur le modèle de la [carte office des démos](https://github.com/open-rmf/rmf_demos/blob/main/rmf_demos_maps/maps/office/office.building.yaml).

Non testé : l'option `crowd_sim`, qui ajoute des personnes en mouvement, et le bouton « zone de mission », sans documentation trouvée.

![Carte empty_room dans Traffic Editor](../../img/logiciel_de_mission/traffic_editor_empty_room.png)

Les outils `building_map_tools` produisent ensuite, à partir de la carte, les graphes de navigation, un monde Gazebo et les modèles dont il a besoin (voir le [README de rmf_traffic_editor](https://github.com/open-rmf/rmf_traffic_editor)).

:::warning

Le monde généré par `building_map_tools` ne contient pas les plugins dont le LiDAR a besoin. Il faut les ajouter à la main pour que la navigation fonctionne.

:::

## Fichiers de configuration

Pour la carte `empty_room`, le paquet `minipock_fleet_adapter` fournit :

- `map/empty_room/` : la carte `.building.yaml` et le graphe de navigation `nav_graphs/0.yaml` ;
- `config/empty_room/minipock_config.yaml` : la configuration de la flotte pour Open-RMF (empreinte des robots, batterie, tâches possibles, noms des robots…).

La configuration RViz `navigation2_rmf` de `minipock_navigation2` affiche les plugins Open-RMF.

Ces fichiers sont repris des [démos Open-RMF](https://github.com/open-rmf/rmf_demos/tree/main). Ils recoupent en partie la configuration de flotte de MiniPock et pourront être fusionnés plus tard.

## Lancer une démo de patrouille

:::warning

Cette démonstration a été mise au point avec la version 2.2.x. Elle n'a pas été rejouée avec la pile actuelle (frames préfixées, carte partagée, fichier de flotte dans `minipock_bringup`) ; la reprise d'Open-RMF fait l'objet d'un chantier séparé.

:::

Le fichier de flotte par défaut utilise le monde `office`. Pour la démo, écrire un fichier de flotte sur la salle vide, avec la configuration RViz `navigation2_rmf` et les robots posés sur les sommets où ils sont déclarés dans la carte Open-RMF, par exemple `/workspaces/minipock/empty_room.yaml` :

```yaml
namespace: minipock_
world: "empty_room_world"
map: "empty_room_map"
rviz: "navigation2_rmf"
fleet:
  "0":
    mode: holonomic
    position: [2.053, -6.216]
  "1":
    mode: differential
    position: [7.929, -3.815]
```

Lancer d'abord la simulation et la navigation de la flotte (voir [Simuler sans robot](../utilisateur/7-simuler-sans-robot.md)) :

```shell
ros2 launch minipock_bringup sim.launch.py config:=/workspaces/minipock/empty_room.yaml
```

Les positions de départ des robots dans le fichier de flotte doivent correspondre aux sommets où ils sont déclarés dans la carte Open-RMF.

![Simulation empty_room avec deux robots](../../img/logiciel_de_mission/simu_empty_room_multi_robot.png)

![Navigation avec les plugins Open-RMF dans RViz](../../img/logiciel_de_mission/navigation_rviz_rmf_multi_minipock.png)

Lancer ensuite Open-RMF et l'adaptateur de flotte :

```shell
ros2 launch minipock_fleet_adapter empty_room.launch.xml server_uri:="ws://localhost:8000/_internal"
```

L'argument `server_uri` n'est utile qu'avec un serveur d'API Open-RMF (rmf-web) qui écoute à cette adresse.

![Adaptateur de flotte connecté](../../img/logiciel_de_mission/navigation_rviz_rmf_fleetadapter_minipock.png)

:::info

La configuration RViz ne montre qu'un robot ; les autres s'ajoutent à la main.

:::

Envoyer une [tâche de patrouille](https://github.com/open-rmf/rmf_demos/blob/main/rmf_demos_tasks/rmf_demos_tasks/dispatch_patrol.py), adaptée des démos Open-RMF :

```shell
ros2 run minipock_fleet_adapter dispatch_patrol -p up_left --use_sim_time
```

![Début de la patrouille](../../img/logiciel_de_mission/navigation_rviz_rmf_mission_minipock_start.png)

![Fin de la patrouille](../../img/logiciel_de_mission/navigation_rviz_rmf_minipock_mission_end.png)

## Tâches personnalisées

Le livre Open-RMF explique comment [composer une nouvelle tâche](https://osrf.github.io/ros2multirobotbook/task_new.html) à partir des briques existantes.

Les tâches d'Open-RMF restent assez contraintes. Le projet travaille à des tâches décrites par des graphes, avec une interface graphique : voir la [discussion 169](https://github.com/open-rmf/rmf/discussions/169) et la [présentation des objectifs](https://docs.google.com/presentation/d/1XE4A_72Y0qLHpkoXuEI4dEKK3Jf0zM7cgX1yj1XTEJg/edit#slide=id.g2d18c1126ba_0_190).

## Limites connues

- Open-RMF suppose que chaque robot a une borne de recharge dédiée, déclarée avec l'option `is_charger` dans Traffic Editor.
- La pile de navigation complète n'est pas intégrée à Open-RMF : en simulation, l'ensemble serait trop lourd à faire tourner.
