---
sidebar_position: 1
---

# latest

import DocCardList from '@theme/DocCardList';

<DocCardList />

## Changements depuis la 2.2.1

Cette version regroupe le refactor de la base ROS jusqu'à Nav2 en simulation.

Lancement et configuration :

- `sim.launch.py` et `real.launch.py` (paquet `minipock_bringup`) remplacent `bringup.launch.py`, et chaque robot se lance aussi seul par des launches par robot ;
- le fichier de flotte est validé au lancement, avec des messages d'erreur qui désignent le champ fautif ; les champs `bringup` et `use_sim_time` n'existent plus ;
- un robot peut avoir sa surcouche de paramètres Nav2 (`nav2_params`), lue depuis le dossier du fichier de flotte quand son chemin est relatif ;
- toutes les frames d'un robot portent son namespace, sur un `/tf` global.

Navigation et cartographie :

- Nav2 tourne par robot, avec une carte et un `map_server` communs et une AMCL par robot ;
- les paramètres Nav2 se composent en couches : commun, cinématique, surcouche d'un robot ;
- `slam:=true` cartographie avec Cartographer (un seul robot) et laisse Nav2 naviguer sur la carte qui se construit ;
- `nav_benchmark` mesure la navigation en simulation sur une liste de buts.

Simulation :

- les robots apparaissent depuis leur `robot_description` ; le monde par défaut est `office`, un monde de bureaux dont la carte est générée par `world_to_map.py` ;
- `odom` et `scan` sont publiés en QoS capteur (best effort), comme sur le robot réel ;
- une flotte simulée compte au plus 18 robots.

Robot réel :

- `raw_data_transformer` est réécrit : vitesse calculée entre deux poses, covariances d'odométrie non nulles, frame du LiDAR corrigée ;
- l'image `real` compile l'agent micro-ROS.

Outillage :

- `scripts/docker-run.sh` lance une commande dans l'image de simulation, et `scripts/gate.sh` rejoue la CI sur un commit ;
- la CI lance un test d'intégration de simulation sur un runner GPU, et une compilation sous ROS 2 Rolling chaque semaine ;
- la logique du nœud `firmware_updater` est testée sans ROS, et son CRC-8 est calculé dans le paquet.

Le réglage fin de Nav2 pour le franchissement des portes est en cours.
