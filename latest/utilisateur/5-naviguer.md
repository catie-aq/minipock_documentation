---
title: Naviguer
sidebar_position: 5
---

La navigation déplace le robot jusqu'à un but choisi sur une carte, en évitant les obstacles. Elle s'appuie sur Nav2 : le robot se localise sur une carte existante à partir du LiDAR et de l'odométrie, planifie un chemin, puis le suit. La carte vient de la [cartographie](./4-cartographier.md).

:::info À compléter

La phase 2 de la réécriture ajoute :

- le lancement de la navigation sur le robot réel et en simulation, avec le choix de la carte ;
- la position de départ déclarée dans la configuration de flotte ;
- le choix du robot visé par les outils de RViz quand plusieurs robots tournent ;
- l'envoi d'un but en ligne de commande.

:::

## Donner la position initiale

- Cliquer sur le bouton 2D Pose Estimate de RViz.
- Cliquer sur la carte à l'endroit où se trouve le robot, puis faire glisser la flèche verte dans la direction vers laquelle il est tourné.

## Envoyer un but

- Cliquer sur le bouton Nav2 Goal de RViz.
- Cliquer sur la carte à l'endroit visé, puis faire glisser la flèche verte dans la direction que le robot doit avoir à l'arrivée. La base de la flèche donne la position (x, y), son orientation donne l'angle.
- Le robot part dès que le but est posé.

![Navigation dans RViz](../../img/1887772889.png)
