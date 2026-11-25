---
title: Dépannage
sidebar_position: 9
---

La plupart des problèmes se diagnostiquent avec la LED de la carte Zest_Core_STM32H753ZI, la console série du robot (voir [Premier démarrage](./2-premier-demarrage.md#régler-le-robot-par-la-console-série)) et son interface web.

:::info À compléter

La phase 2 de la réécriture ajoute les problèmes de simulation, de navigation et de cartographie, une fois les nouveaux fichiers de lancement publiés.

:::

## La LED reste fixe

Le robot n'a pas obtenu d'adresse IP. Il tente une seule connexion au démarrage puis attend : corriger le réglage fautif, puis redémarrer le robot.

- Relire les réglages dans la console : `settings ssid`, `settings password` et `settings channel` sans argument affichent les valeurs enregistrées.
- Le réseau doit être en WPA2 personnel (clé partagée). Les réseaux d'entreprise avec identifiant (WPA2 Entreprise) et les réseaux ouverts ne sont pas pris en charge.
- SSID et mot de passe sont lus sur 31 caractères au plus : un mot de passe plus long ne passe pas.
- Si un canal a été réglé, il doit correspondre à celui du point d'accès.
- Le réseau doit distribuer les adresses par DHCP : l'IP fixe n'est pas prise en charge.
- La commande `wifi status` de la console donne l'état de l'interface Wi-Fi.

## La LED clignote mais aucun topic n'apparaît sur le PC

Le robot est sur le Wi-Fi mais ne trouve pas l'agent micro-ROS. `http://<IP du robot>/micro_ros_status` renvoie alors `WAITING`.

- L'agent tourne-t-il ? Il est lancé par la pile du robot réel, ou à la main avec `ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888`. Un seul agent à la fois sur le port 8888.
- `settings agent_ip` doit donner l'adresse actuelle du PC sur le réseau du robot (`hostname -I`). Si le PC a changé d'adresse (DHCP, autre réseau), mettre à jour le réglage et redémarrer le robot.
- Le conteneur doit utiliser le réseau de l'hôte (`network_mode: host`, déjà réglé dans `docker-compose.yaml`).
- Un pare-feu sur le PC peut bloquer l'UDP entrant sur le port 8888. Avec `ufw` : `sudo ufw allow 8888/udp`.
- Le PC et le robot doivent être sur le même réseau. Certains réseaux Wi-Fi isolent les clients entre eux, ce qui bloque la liaison.

## L'agent voit le robot mais `ros2 topic list` est vide

- `ROS_DOMAIN_ID` doit valoir 10 dans le terminal qui lance la commande, comme dans le firmware. Les services `docker compose` le fixent déjà ; un terminal ouvert hors du conteneur doit l'exporter.
- `ROS_AUTOMATIC_DISCOVERY_RANGE` ne doit pas valoir `LOCALHOST` si l'agent tourne dans un autre conteneur ou sur une autre machine.

## Les topics de deux robots se mélangent

Deux robots ont le même namespace. Donner à chacun un namespace unique (`settings namespace minipock_1`), puis redémarrer le robot modifié.

## L'interface web ne s'affiche pas ou ne répond pas

- L'interface n'existe qu'une fois le robot connecté au Wi-Fi (LED clignotante). Son adresse IP se lit dans la console avec `net iface`.
- La page charge Bootstrap et jQuery depuis Internet : sans accès Internet sur le PC, elle s'affiche sans mise en forme et les boutons ne réagissent pas. Les adresses de lecture (`/version`, `/ip`, `/namespace`, `/micro_ros_status`…) restent accessibles directement.
- Enregistrer les réglages ROS avec les deux champs remplis : un champ vide efface la valeur, et le robot repart sur la valeur par défaut au démarrage suivant.

## Le robot ne répond plus aux commandes de vitesse

- L'arrêt d'urgence de l'interface web (bouton E-Stop) a peut-être été activé : il coupe la réception de `cmd_vel` jusqu'à ce qu'on le relâche ou qu'on redémarre le robot.
- `http://<IP du robot>/micro_ros_status` doit renvoyer `CONNECTED`. Après une coupure, le robot détecte la perte de l'agent, puis se reconnecte seul quand l'agent revient.

## Le robot continue d'avancer après une coupure

Le robot garde sa dernière consigne de vitesse : ni la perte de l'agent, ni l'arrêt d'urgence web ne la remettent à zéro. Envoyer une vitesse nulle tant que la liaison fonctionne :

```shell
ros2 topic pub --once /minipock_0/cmd_vel geometry_msgs/msg/Twist "{}"
```

Si la liaison est perdue, couper l'alimentation du robot.
