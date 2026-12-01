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
- le profil de vitesse du robot réel est prudent et fixe : 0,3 m/s et 1,0 rad/s, parce que le firmware garde la dernière consigne si la liaison coupe, et les paramètres se composent maintenant en commun, cinématique, profil réel, puis surcharge `nav2_params` du fichier de flotte ;
- `nav_benchmark` mesure la navigation en simulation sur une liste de buts, avec la vérité terrain de Gazebo (dégagement vrai, erreur de localisation, recoveries, trace CSV) et un benchmark du bureau à travers les portes ;
- en simulation, l'inflation des costmaps est plus raide, l'AMCL est réglée (`likelihood_field_prob`), l'holonome va à 0,75 m/s et son costmap local fait 7 m, ce qui fait passer les deux robots par les portes du bureau sans contact avec les murs ;

Simulation :

- les robots apparaissent depuis leur `robot_description` ; le monde par défaut est `office`, un monde de bureaux dont la carte est générée par `world_to_map.py` ;
- `odom` et `scan` sont publiés en QoS capteur (best effort), comme sur le robot réel ;
- une flotte simulée compte au plus 18 robots ;
- dans le monde `office`, deux passages sont élargis (salles nord-est et sud-est) et la carte est régénérée.

Robot réel :

- `raw_data_transformer` est réécrit : vitesse calculée entre deux poses, covariances d'odométrie non nulles, frame du LiDAR corrigée ;
- l'image `real` compile l'agent micro-ROS.

Outillage :

- `scripts/docker-run.sh` lance une commande dans l'image de simulation, et `scripts/gate.sh` rejoue la CI sur un commit ;
- avec `--gpu --gui`, `scripts/docker-run.sh` pose les variables PRIME render offload, sans quoi Gazebo se bloque au démarrage sur un portable hybride ; les options de `DOCKER_EXTRA` sont passées après celles du script ;
- la CI lance un test d'intégration de simulation sur un runner GPU, et une compilation sous ROS 2 Rolling chaque semaine ;
- la logique du nœud `firmware_updater` est testée sans ROS, et son CRC-8 est calculé dans le paquet.
