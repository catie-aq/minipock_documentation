---
title: Cartographier son espace
sidebar_position: 4
---

La cartographie (SLAM, localisation et cartographie simultanées) construit une carte de l'espace à partir du LiDAR et de l'odométrie pendant qu'on déplace le robot. MiniPock utilise Cartographer. La carte obtenue sert ensuite à la navigation.

:::info À compléter

La phase 2 de la réécriture ajoute :

- le lancement de Cartographer pour un robot donné, sur le robot réel et en simulation ;
- la commande de sauvegarde de la carte avec le topic de carte du robot ;
- l'emplacement où ranger la carte pour qu'elle soit utilisée par la navigation.

:::

## Lancer la cartographie

La carte se construit dans RViz au fur et à mesure que le robot se déplace. Le robot se pilote au clavier pendant ce temps (voir [Piloter le robot](./3-piloter-le-robot.md)) : avancer lentement, passer près des murs et revenir sur ses pas pour refermer les boucles.

![Cartographie dans RViz](../../img/2064346604.png)

## Sauvegarder la carte

Une fois la zone couverte, la carte s'enregistre avec l'outil `map_saver_cli` du paquet `nav2_map_server`. Il produit deux fichiers :

- `<nom>.pgm` : l'image de la grille d'occupation ;
- `<nom>.yaml` : la résolution, l'origine et les seuils d'occupation de la carte.

L'option `-f` donne le chemin et le nom des fichiers, sans extension. Sans cette option, les fichiers s'appellent `map.pgm` et `map.yaml` et sont écrits dans le dossier courant.
