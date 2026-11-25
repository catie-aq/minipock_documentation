---
title: Mettre à jour le firmware
sidebar_position: 8
---

Le firmware de la stack applicative (Zephyr) se met à jour par Wi-Fi, sans sonde de programmation, depuis les [releases GitHub de minipock_zephyr-demo](https://github.com/catie-aq/minipock_zephyr-demo/releases). Le firmware de la stack moteur (Mbed) ne se met à jour qu'avec une sonde : voir [Compiler et flasher les firmwares](../developpeur/7-systeme-embarque.md#compiler-et-flasher-les-firmwares).

## Fonctionnement

Le nœud ROS `firmware_updater`, lancé sur le PC, sert les images publiées sur GitHub. À chaque connexion à l'agent micro-ROS (démarrage du robot ou reconnexion), le robot envoie sa version au nœud. Si une version plus récente existe, le nœud la télécharge, puis le robot la récupère par morceaux de 1 024 octets et l'écrit dans sa seconde zone de flash. L'image est installée au redémarrage suivant par le chargeur d'amorçage MCUboot, qui remplace l'ancienne.

![Protocole de mise à jour](../../img/mise_a_jour.drawio.png)

## Prérequis

- le robot est relié au PC (voir [Premier démarrage](./2-premier-demarrage.md)) ;
- le PC a accès à Internet, pour interroger l'API GitHub et télécharger l'image ;
- la version visée est publiée sur GitHub : une release encore en brouillon n'est pas visible du nœud.

## Lancer une mise à jour

Dans le conteneur, lancer le nœud avec le namespace du robot :

```shell
ros2 run minipock_firmware_updater firmware_updater --ros-args -p namespace:=minipock_0
```

Par défaut, le nœud propose la dernière release (`method:=latest`). Pour viser une version précise, passer son tag :

```shell
ros2 run minipock_firmware_updater firmware_updater --ros-args -p namespace:=minipock_0 -p method:=v2.2.0
```

Le robot ne demande la mise à jour qu'au moment où il se connecte à l'agent. Si le nœud est lancé après, deux solutions :

- redémarrer le robot ;
- taper dans la console série du robot :

  ```text
  uart:~$ firmware update
  ```

Le terminal du nœud affiche la version trouvée, puis le numéro de chaque morceau envoyé. Une fois le téléchargement terminé, redémarrer le robot pour installer la nouvelle version.

## Vérifier la version

Dans la console série :

```text
uart:~$ firmware version
v2.2.0
```

La version s'affiche aussi dans l'onglet System de l'interface web, et à l'adresse `http://<IP du robot>/version`.

## Limites

- Pas de retour à une version plus ancienne : le robot ne télécharge une image que si elle est plus récente que la sienne.
- Une mise à jour ne vise qu'un robot à la fois, celui dont le namespace est passé au nœud.
- Les boutons de mise à jour de l'interface web sont désactivés dans cette version.

Les services ROS et les codes d'erreur du nœud sont décrits dans [Système embarqué et contrat firmware](../developpeur/7-systeme-embarque.md#mise-à-jour-par-micro-ros).
