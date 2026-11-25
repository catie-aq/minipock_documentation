---
title: Environnement de développement
sidebar_position: 2
---

Le développement se fait dans les images Docker du dépôt `minipock`, les mêmes que pour l'utilisation. L'image est construite depuis `.devcontainer/Dockerfile` en trois cibles (`base`, `simulation`, `real`) et publiée sur `ghcr.io/catie-aq/minipock:<version>-<cible>`.

:::info À compléter

La phase 2 de la réécriture ajoute :

- la construction de l'image en local et son usage dans le devcontainer VS Code ;
- la compilation colcon et ses options ;
- les tests (unitaires et d'intégration) et leur lancement ;
- le lint (pre-commit, ruff) ;
- les skills Claude Code du dépôt ;
- le développement sans écran ni GPU.

:::

## Image Docker et devcontainer

L'installation dans le conteneur est décrite dans [Premier démarrage](../utilisateur/2-premier-demarrage.md#installer-lenvironnement-sur-le-pc).

## Compilation

## Tests

## Lint

## Installation sans Docker

Pour travailler hors conteneur, il faut Ubuntu 24.04 et [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html).

Créer un espace de travail et cloner les dépôts MiniPock et micro-ROS :

```shell
mkdir -p ~/colcon_ws/src
cd ~/colcon_ws/src
git clone --recurse-submodules https://github.com/catie-aq/minipock.git
git clone -b jazzy https://github.com/micro-ROS/micro_ros_setup.git
```

Installer les dépendances avec `rosdep` :

```shell
cd ~/colcon_ws
sudo apt update && rosdep update
rosdep install --from-paths src --ignore-src -y
```

Compiler, puis créer et compiler l'agent micro-ROS :

```shell
colcon build --merge-install
source install/setup.bash
ros2 run micro_ros_setup create_agent_ws.sh
colcon build --merge-install
source install/setup.bash
```
