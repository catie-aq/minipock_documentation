---
title: Système embarqué et contrat firmware
sidebar_position: 7
---

Le MiniPock n'a pas d'ordinateur embarqué. Deux stacks 6TRON se partagent le travail :

- la stack applicative, sous Zephyr, rejoint le Wi-Fi, échange avec le PC par micro-ROS, lit le LiDAR et transmet les commandes à la stack moteur ;
- la stack moteur, sous Mbed OS, asservit les roues avec le RBDC (Robot Base Driver Control) et calcule l'odométrie.

Les valeurs de cette page viennent du firmware [minipock_zephyr-demo](https://github.com/catie-aq/minipock_zephyr-demo) v2.2.0 et de [minipock_mbed-rbdc](https://github.com/catie-aq/minipock_mbed-rbdc).

![Architecture du système embarqué](../../img/minipock_architecture_2.1.0.svg)

## Stack applicative

Cartes 6TRON :

- [Zest_Core_STM32H753ZI](https://6tron.io/zest_core/zest_core_stm32h753zi_2_0_0)
- [Zest_Test_Prototyping](https://6tron.io/zest/zest_test_prototyping_1_0_0)
- [Zest_Radio_WiFi](https://6tron.io/zest/zest_radio_wifi_2_0_0) (nRF7002)

![Brochage de la stack applicative](../../img/stack_applicative_pinout_2.1.0.svg)

Dépôt : [minipock_zephyr-demo](https://github.com/catie-aq/minipock_zephyr-demo), application `app/base_application`. La console série (shell Zephyr) est à 115200 bauds.

### LiDAR

Référence : LD19, relié à la stack applicative par une liaison série (UART7, 230400 bauds).

| LiDAR | Stack moteur |
| ----- | ------------ |
| TX    | P1_DIO12     |
| PWM   | P1_PWM1      |

Le firmware regroupe les mesures en scans de 132 points (11 paquets de 12 points), de 0,02 à 12 m.

## Stack moteur

Cartes 6TRON :

- [Zest_Carrier_Extension](https://6tron.io/zest/zest_carrier_extension_1_0_0)
- [Zest_Core_STM32G474VET](https://6tron.io/zest/zest_core_stm32g474vet_1_0_0)
- [Zest_Actuator_HalfBridges](https://6tron.io/zest/zest_actuator_halfbridges_1_0_0)
- [Zest_Test_Prototyping](https://6tron.io/zest/zest_test_prototyping_1_0_0)

![Brochage de la stack moteur](../../img/stack_moteur_pinout_2.1.0.svg)

Dépôt : [minipock_mbed-rbdc](https://github.com/catie-aq/minipock_mbed-rbdc). Le firmware reste sous Mbed OS tant que Zephyr ne gère pas le HRTIM du STM32G4. Il est compilé pour une cinématique, avec la cible `MINIPOCK_DIFFERENTIAL` ou `MINIPOCK_HOLONOMIC`. La boucle d'asservissement tourne à 100 Hz ; géométrie et limites de vitesse sont données dans [Présentation et caractéristiques](../utilisateur/1-presentation.md#mécanique).

## Liaison entre les deux stacks

```mermaid
flowchart LR
  PC["PC : agent micro-ROS"] -- "Wi-Fi, micro-ROS (UDP 8888)" --> APP["Stack applicative"]
  APP -- "UART 115200, Protobuf" --> MOT["Stack moteur"]
  MOT -- "odométrie" --> APP
```

Les deux stacks échangent des messages Protocol Buffers (nanopb) sur une liaison série à 115200 bauds.

| Stack moteur | Stack applicative |
| ------------ | ----------------- |
| P1_UART_TX   | P1_UART_RX        |
| P1_UART_RX   | P1_UART_TX        |

```protobuf
syntax = "proto3";

message cmd_vel {
  float linear_x = 1;
  float linear_y = 2;
  float linear_z = 3;
  float angular_x = 4;
  float angular_y = 5;
  float angular_z = 6;
}

message odom {
  float x = 1;
  float y = 2;
  float theta = 3;
}
```

- `cmd_vel` part vers la stack moteur à chaque message `cmd_vel` reçu du PC. La stack moteur en tire `linear_x`, `linear_y` et `angular_z`, exprimés dans le repère du robot, et garde cette consigne jusqu'au message suivant : il n'y a pas de remise à zéro sur délai.
- `odom` remonte toutes les 150 ms : position (x, y) et cap depuis la mise sous tension.

## Contrat micro-ROS

Le firmware crée un nœud micro-ROS nommé d'après le namespace du robot (`/minipock_0` par défaut), dans le namespace racine. Les noms de topics sont absolus et préfixés par le namespace.

| Élément | Valeur |
| --- | --- |
| Domaine ROS | 10, fixé à la compilation (`CONFIG_ROS_ROS_DOMAIN_ID`) |
| Transport | UDP vers l'agent, port 8888 |
| Adresse de l'agent | réglage `agent_ip` en flash, sinon `CONFIG_MICROROS_AGENT_IP` (`192.168.1.3`) |
| Namespace | réglage `namespace` en flash, sinon `CONFIG_ROS_NAMESPACE` (`minipock_0`) |

### Topics

| Topic | Sens | Type | QoS | Contenu |
| --- | --- | --- | --- | --- |
| `/<ns>/cmd_vel` | PC vers robot | `geometry_msgs/msg/Twist` | best effort | consigne de vitesse ; `linear.x`, `linear.y` et `angular.z` sont utilisés |
| `/<ns>/odom_raw` | robot vers PC | `geometry_msgs/msg/PoseStamped` | best effort | pose issue de l'odométrie des roues, frame `<ns>/odom`, toutes les 150 ms |
| `/<ns>/scan_raw` | robot vers PC | `sensor_msgs/msg/LaserScan` | capteur (best effort) | 132 points, 0,02 à 12 m, `scan_time` 0,1 s, frame `<ns>/lds_01_link` |

L'odométrie ne porte que la pose : la vitesse est calculée côté PC. La frame du LiDAR envoyée par le firmware (`lds_01_link`) est réécrite en `<ns>/lidar_link` côté PC, en attendant que le firmware l'envoie directement.

Les horodatages viennent de l'horloge de l'agent, synchronisée une fois à la connexion, plus le temps écoulé depuis sur le robot.

### Services

Le robot est client de deux services, servis par le nœud `firmware_updater` du PC (voir [Mise à jour par micro-ROS](#mise-à-jour-par-micro-ros)) :

| Service | Type |
| --- | --- |
| `/<ns>/firmware_update` | `minipock_msgs/srv/TrigUpdate` |
| `/<ns>/firmware_update/chunk` | `minipock_msgs/srv/GetChunk` |

### Connexion et reconnexion

Le firmware interroge l'agent en continu (ping micro-ROS). Il passe par quatre états, lisibles par l'interface HTTP :

- `WAITING` : agent introuvable ;
- `AVAILABLE` : agent trouvé, création du nœud en cours ;
- `CONNECTED` : nœud créé, topics actifs ; le robot demande aussitôt s'il existe une mise à jour ;
- `DISCONNECTED` : agent perdu, le nœud est détruit et le firmware repasse en `WAITING`.

La consigne de vitesse en cours n'est pas annulée quand l'agent est perdu : la stack moteur garde la dernière reçue.

### Modifier le contrat

Topics, types, frames et services ci-dessus sont lus par les paquets du dépôt `minipock`. Toute modification d'un côté demande la modification correspondante de l'autre, sinon le robot réel cesse de fonctionner sans que la CI du dépôt `minipock` le détecte.

## Réglages stockés en flash

Les réglages occupent une partition de 128 Ko de la flash, à raison d'un emplacement de 64 octets par réglage. Une valeur vide ou jamais écrite fait revenir le firmware à sa valeur de compilation.

| Réglage | Commande shell | Valeur de compilation |
| --- | --- | --- |
| Namespace | `settings namespace` | `CONFIG_ROS_NAMESPACE` = `minipock_0` |
| SSID | `settings ssid` | `CONFIG_MICROROS_WIFI_SSID` |
| Mot de passe | `settings password` | `CONFIG_MICROROS_WIFI_PASSWORD` |
| Canal | `settings channel` | aucun (tous les canaux) |
| IP de l'agent | `settings agent_ip` | `CONFIG_MICROROS_AGENT_IP` = `192.168.1.3` |

- SSID et mot de passe sont relus dans des tampons de 32 octets : 31 caractères au plus.
- Le Wi-Fi se connecte en WPA2 personnel (`WIFI_SECURITY_TYPE_PSK`), adresse par DHCP.
- Tous les réglages sont lus au démarrage : une modification prend effet au redémarrage suivant.

Autres commandes du shell propres au firmware :

| Commande | Effet |
| --- | --- |
| `firmware version` | affiche la version du firmware |
| `firmware update` | demande une mise à jour au nœud `firmware_updater` |

Les commandes réseau de Zephyr (`net iface`, `wifi status`…) sont aussi activées.

## Interface HTTP

Le firmware sert une interface web sur le port 80 une fois connecté au Wi-Fi. Les réponses sont en JSON.

### Fichiers statiques

| Méthode et chemin | Contenu |
| --- | --- |
| `GET /` | page de configuration (`index.html`, compressée) |
| `GET /main.js` | script de la page (compressé) |
| `GET /style.css` | feuille de style (compressée) |

La page charge Bootstrap, Bootstrap Icons et jQuery depuis des CDN : le navigateur doit avoir accès à Internet.

### Lecture

| Méthode et chemin | Réponse |
| --- | --- |
| `GET /uptime` | temps depuis le démarrage, en millisecondes (nombre seul) |
| `GET /version` | `{"version":"2.2.0"}` |
| `GET /ssid` | `{"ssid":"MonReseau"}` (valeur en flash) |
| `GET /ip` | `{"ip_address":"192.168.1.20"}` |
| `GET /namespace` | `{"namespace":"minipock_0"}` (valeur en flash) |
| `GET /domain_id` | `{"domain_id":"10"}` |
| `GET /agent_ip` | `{"agent_ip":"192.168.1.42"}` (valeur en flash) |
| `GET /micro_ros_status` | `{"status":"CONNECTED"}`, ou `WAITING`, `AVAILABLE`, `DISCONNECTED` |

### Écriture

| Méthode et chemin | Corps | Effet |
| --- | --- | --- |
| `POST /update_network` | `{"ssid":"...","password":"..."}` | enregistre SSID et mot de passe, pris en compte au redémarrage |
| `POST /update_ros_settings` | `{"namespace":"...","agent_ip":"..."}` | enregistre namespace et IP de l'agent, pris en compte au redémarrage |
| `POST /estop` | `{"active":true}` ou `{"active":false}` | coupe ou rétablit l'abonnement à `cmd_vel` |
| `POST /factory_reset` | aucun | remet namespace et IP de l'agent à leurs valeurs de compilation (le Wi-Fi n'est pas touché) |
| `POST /restart_system` | aucun | redémarre la carte |

Les POST répondent `{"status":"success"}` ou `{"status":"error","message":"..."}`. Les deux champs de `update_network` et de `update_ros_settings` sont écrits ensemble : un champ vide efface la valeur. Le tampon de réception de chaque requête fait 80 octets.

L'arrêt d'urgence ne fait que détruire l'abonnement `cmd_vel` : la dernière consigne reste appliquée par la stack moteur. Il n'est pas gardé après un redémarrage.

Exemple depuis le PC :

```shell
curl http://192.168.1.20/micro_ros_status
curl -X POST -d '{"namespace":"minipock_1","agent_ip":"192.168.1.42"}' http://192.168.1.20/update_ros_settings
curl -X POST http://192.168.1.20/restart_system
```

## Mise à jour par micro-ROS

La procédure utilisateur est dans [Mettre à jour le firmware](../utilisateur/8-mettre-a-jour-le-firmware.md). Le nœud `firmware_updater` (paquet `minipock_firmware_updater`) sert les images publiées en release sur [minipock_zephyr-demo](https://github.com/catie-aq/minipock_zephyr-demo/releases).

![Protocole de mise à jour](../../img/mise_a_jour.drawio.png)

Déroulé :

1. Au démarrage, le nœud lit la liste des releases par l'API GitHub, sans authentification (les brouillons n'y figurent pas).
2. À sa connexion à l'agent, ou sur la commande `firmware update`, le robot appelle `firmware_update` avec sa version.
3. Si la version cible est plus récente, le nœud télécharge le fichier `.bin` de la release et répond avec la nouvelle version et sa taille.
4. Le robot appelle `firmware_update/chunk` pour les morceaux 0, 1, 2… de 1 024 octets, vérifie chaque somme de contrôle (CRC-8 CCITT) et écrit le morceau dans la seconde partition d'image.
5. Quand le nœud répond `END_OF_FILE`, le robot marque l'image à installer. MCUboot (mode overwrite only) l'installe au redémarrage suivant, après vérification de sa signature.

Un morceau dont la somme de contrôle est fausse n'est pas redemandé : le robot passe au suivant.

### Paramètres du nœud

- `namespace` (string, défaut `minipock_0`) : namespace du robot servi ; les services sont créés sous ce préfixe.
- `method` (string, défaut `latest`) : `latest` pour la release la plus récente, ou le tag d'une release (`v2.2.0`).

### Services du nœud

#### `TrigUpdate`

Vérifie si une version plus récente existe et la prépare.

- Requête :
  - `actual_version` (`minipock_msgs/msg/Version` : `major`, `minor`, `patch`) : version du robot.
- Réponse :
  - `success` (int8) : code d'erreur (voir `TrigUpdateErrorCode`) ;
  - `new_version_available` (bool) : une version plus récente est prête ;
  - `new_version` (`Version`) : version prête ;
  - `size` (int64) : taille de l'image en octets.

#### `GetChunk`

Renvoie un morceau de l'image.

- Requête :
  - `version` (`Version`) : version demandée ;
  - `chunk_id` (int64) : numéro du morceau ;
  - `chunk_size` (int64) : taille d'un morceau en octets.
- Réponse :
  - `success` (int8) : code d'erreur (voir `GetChunkErrorCode`) ;
  - `chunk_id` (int64) : numéro du morceau renvoyé ;
  - `chunk_byte` (byte[]) : données ;
  - `chunk_checksum` (int64) : CRC-8 CCITT des données.

### Codes d'erreur

`TrigUpdateErrorCode` :

- `SUCCESS` (0) : opération réussie, ou rien à mettre à jour ;
- `PARAMETER_NOT_DECLARED` (1) : paramètre `method` absent ;
- `INVALID_METHOD` (2) : `method` n'est ni `latest` ni un tag existant, ou le tag n'a pas la forme `vX.Y.Z` ;
- `GITHUB_FETCH_ERROR` (3) : échec de lecture de la release sur GitHub ;
- `NO_BIN_FILE` (4) : la release n'a pas de fichier `.bin` ;
- `BIN_DOWNLOAD_ERROR` (5) : échec du téléchargement du `.bin` ;
- `SCHEMA_VALIDATION_FAILED` (6) : image stockée invalide.

`GetChunkErrorCode` :

- `SUCCESS` (0) : opération réussie ;
- `VERSION_NOT_FOUND` (1) : version non préparée par `TrigUpdate` ;
- `END_OF_FILE` (2) : fin de l'image.

## Compiler et flasher les firmwares

Les deux stacks se flashent avec une sonde de programmation. Ne rien tester sur le robot réel sans sonde à portée.

### Stack applicative (Zephyr)

Installer les [outils Zephyr](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) et les dépendances Python de micro-ROS :

```shell
pip3 install catkin_pkg lark-parser empy colcon-common-extensions
```

Initialiser l'espace de travail sur une version du firmware, puis récupérer les modules et les blobs du nRF7002 :

```shell
west init -m https://github.com/catie-aq/minipock_zephyr-demo --mr v2.2.0 minipock
cd minipock
west update
west blobs fetch hal_nordic
```

Compiler avec MCUboot (`--sysbuild`) et flasher :

```shell
west build -b zest_core_stm32h753zi minipock_zephyr-demo/app/base_application --sysbuild
west flash
```

L'image est signée avec la clé `app/base_application/key.pem`, qui n'est pas dans le dépôt (secret `KEY` de la CI). Les valeurs de compilation des réglages (Wi-Fi, IP de l'agent, namespace) se changent dans `prj.conf` ou par `west build -t menuconfig`.

### Stack moteur (Mbed)

Installer les [outils Mbed OS](https://6tron.catie-lab.net/ressources_logicielles/mbed/), puis importer le projet et ses dépendances :

```shell
mbed import https://github.com/catie-aq/minipock_mbed-rbdc.git minipock_mbed-rbdc
cd minipock_mbed-rbdc
```

Avant la première compilation, définir `LED1` sur `DIO30` dans `zest-core-stm32g474ve/TARGET_ZEST_CORE_STM32G474VE/PinNames.h`, sinon la compilation s'arrête sur une assertion qui le rappelle.

Choisir la cible selon la cinématique du robot, compiler, puis flasher avec une sonde J-Link et [`sixtron_flash`](https://github.com/catie-aq/6tron-flash) :

```shell
mbed target MINIPOCK_DIFFERENTIAL
mbed compile --profile custom_profile.json
sixtron_flash STM32G474VE BUILD/MINIPOCK_DIFFERENTIAL/GCC_ARM-CUSTOM_PROFILE/minipock_mbed-rbdc.bin
```

Pour un robot holonome, remplacer `MINIPOCK_DIFFERENTIAL` par `MINIPOCK_HOLONOMIC`.
