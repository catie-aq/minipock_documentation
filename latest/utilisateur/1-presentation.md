---
title: Présentation et caractéristiques
sidebar_position: 1
---

![banner](../../img/minipock_banner_dark_theme.svg#gh-dark-mode-only)
![banner](../../img/minipock_banner_light_theme.svg#gh-light-mode-only)

MiniPock est une base robotique mobile modulaire conçue au CATIE. Elle n'embarque pas d'ordinateur : deux cartes à microcontrôleur 6TRON pilotent les moteurs et le LiDAR, et le robot échange avec un PC par Wi-Fi grâce à micro-ROS. Toute la partie ROS 2 (description du robot, navigation, cartographie, simulation) tourne sur ce PC.

![Plateforme MiniPock](../../img/minipock.drawio.png)

## Deux cinématiques

La même plateforme existe en deux versions, qui partagent les pièces mécaniques depuis la version 2.0.0 :

- différentielle : deux roues motrices sur un même axe. Le robot avance, recule et tourne sur place, sans déplacement latéral ;
- holonome : trois roues omnidirectionnelles. Le robot se déplace dans toutes les directions du plan et tourne en même temps.

Le firmware de la carte moteur est compilé pour l'une ou l'autre version. Côté ROS, chaque robot de la flotte déclare sa cinématique (`differential` ou `holonomic`) dans le fichier de configuration de flotte.

![MiniPock différentiel](../../img/differnetiel.png)

![MiniPock holonome](../../img/holonome.png)

## Caractéristiques

| | Différentiel | Holonome |
| --- | --- | --- |
| Dimensions (L x l x h) | 33,5 x 33,5 x 8 cm | non mesuré |
| Masse | 3,850 kg | non mesurée |
| Batterie | 4S | 4S |
| Roues | 2 roues motrices | 3 roues omnidirectionnelles |
| Capteur | LiDAR LD19 | LiDAR LD19 |
| Extensions | 2 emplacements de stack 6TRON pleine taille, dont un pour le contrôle moteur | 2 emplacements de stack 6TRON pleine taille, dont un pour le contrôle moteur |
| Communication | Wi-Fi, micro-ROS | Wi-Fi, micro-ROS |

### Limites de vitesse

Les moteurs permettent jusqu'à 2 m/s en translation et 12 rad/s en rotation sous 15 V. Le firmware de contrôle moteur applique des limites plus basses en rotation, communes aux deux cinématiques :

| Grandeur | Limite du firmware |
| --- | --- |
| Vitesse linéaire | 2,0 m/s |
| Accélération linéaire | 0,7 m/s² |
| Décélération linéaire | 3,4 m/s² |
| Vitesse angulaire | 3π rad/s (environ 9,4 rad/s) |
| Accélération angulaire | π rad/s² |
| Décélération angulaire | 4π rad/s² |

Les paramètres de navigation et de simulation restent sous ces valeurs.

## Mécanique

Valeurs reprises du firmware de contrôle moteur ([`robot_sixtron.h`](https://github.com/catie-aq/minipock_mbed-rbdc/blob/main/src/robot_sixtron.h) et [`robot_sixtron.cpp`](https://github.com/catie-aq/minipock_mbed-rbdc/blob/main/src/robot_sixtron.cpp)) :

| Grandeur | Valeur |
| --- | --- |
| Rayon de roue | 0,0355 m (diamètre 71 mm) |
| Entraxe des roues (différentiel) | 0,328 m |
| Distance roue-centre (holonome) | 0,172 m |
| Rapport de réduction | 1/13,7 |
| Résolution des codeurs | 384,5 impulsions par tour de roue |
| Moteurs | moteurs à courant continu goBILDA |
| Boucle d'asservissement | 100 Hz |

Plans, modèles 3D et nomenclature de la plateforme V2 : [dossier Dropbox de la mécanique](https://www.dropbox.com/home/SONU/Projets/RD25%20-%20Capteurs%20et%20Sys.%20TR%20pour%20la%20Robotique/MiniPOCK/plateforme%206tron%20V2) (accès CATIE).

## Dépôts du projet

| Dépôt | Contenu |
| --- | --- |
| [minipock](https://github.com/catie-aq/minipock) | Paquets ROS 2 du PC : description, simulation, navigation, cartographie, téléopération, mise à jour du firmware, images Docker |
| [minipock_msgs](https://github.com/catie-aq/minipock_msgs) | Messages et services propres à MiniPock (sous-module de `minipock`) |
| [minipock_zephyr-demo](https://github.com/catie-aq/minipock_zephyr-demo) | Firmware de la stack applicative (Zephyr, micro-ROS, Wi-Fi, LiDAR, interface web) |
| [minipock_mbed-rbdc](https://github.com/catie-aq/minipock_mbed-rbdc) | Firmware de la stack moteur (Mbed OS, asservissement et odométrie) |
| [minipock_documentation](https://github.com/catie-aq/minipock_documentation) | Cette documentation |

Chaque bloc a ses propres versions ; la page d'accueil de la documentation donne, pour chaque version de MiniPock, les versions de la mécanique, du firmware et des paquets ROS.
