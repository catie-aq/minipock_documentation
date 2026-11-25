---
title: Plusieurs robots
sidebar_position: 6
---

Plusieurs MiniPock peuvent tourner ensemble, en réel comme en simulation. Chaque robot a son namespace (`minipock_0`, `minipock_1`…), et tous partagent la même carte et le même arbre de transformations, ce qui permet de voir toute la flotte dans une seule fenêtre RViz.

:::info À compléter

La phase 2 de la réécriture ajoute, en reprenant la page multi-robot de la version 2.1.0 :

- la déclaration de plusieurs robots dans la configuration de flotte (identifiants, cinématiques, positions de départ) ;
- le lancement d'une flotte en simulation et sur des robots réels ;
- l'envoi de buts à chaque robot ;
- l'arbre de transformations multi-robot.

:::

## Préparer les robots réels

Chaque robot réel doit avoir un namespace unique, réglé par sa console série ou son interface web (voir [Premier démarrage](./2-premier-demarrage.md)). Le namespace d'un robot est formé du préfixe de la flotte suivi de son identifiant : avec le préfixe `minipock_`, les robots `0` et `1` s'appellent `minipock_0` et `minipock_1`. Tous les robots pointent vers la même IP d'agent, celle du PC.

## Lancer une flotte

## Envoyer des buts à plusieurs robots
