---
title: Simuler sans robot
sidebar_position: 7
---

La simulation fait tourner un ou plusieurs MiniPock dans Gazebo Harmonic, avec les mêmes topics et les mêmes frames que les robots réels. La téléopération, la cartographie et la navigation s'utilisent de la même façon qu'en réel.

:::info À compléter

La phase 2 de la réécriture ajoute :

- le lancement de la simulation avec un fichier de flotte, avec ou sans RViz ;
- les mondes fournis et le choix du monde ;
- le lancement sans écran ;
- l'ajout d'un robot à la flotte simulée.

:::

## Prérequis

Le plus simple est d'utiliser le conteneur de simulation, qui contient Gazebo Harmonic et toutes les dépendances :

```shell
docker compose run minipock-simulation
```

La compilation de l'espace de travail est la même que pour le robot réel (voir [Premier démarrage](./2-premier-demarrage.md#installer-lenvironnement-sur-le-pc)). Hors conteneur, installer [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install).

## Lancer la simulation

![Deux MiniPock dans Gazebo](../../img/multi_robot/multi_minipock.png)

## Utiliser la simulation

Une fois la simulation lancée, les autres outils se lancent comme pour un robot réel : [Piloter le robot](./3-piloter-le-robot.md), [Cartographier son espace](./4-cartographier.md), [Naviguer](./5-naviguer.md).
