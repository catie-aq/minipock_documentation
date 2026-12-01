---
title: Environnement de développement
sidebar_position: 2
---

Le développement se fait dans les images Docker du dépôt `minipock`, les mêmes que pour l'utilisation. L'image est construite depuis `.devcontainer/Dockerfile` en trois cibles et publiée sur `ghcr.io/catie-aq/minipock:<version>-<cible>` :

| Cible | Contenu |
| --- | --- |
| `base` | ROS 2 Jazzy (`osrf/ros:jazzy-desktop-full`), dépendances rosdep de tous les paquets, outils Open-RMF |
| `simulation` | `base`, plus les chemins Gazebo et les plugins Open-RMF dans le `.bashrc` |
| `real` | `base`, plus l'agent micro-ROS, compilé par `micro_ros_setup` et installé dans `/workspaces/install` |

L'agent micro-ROS n'existe que dans l'image `real` : `real.launch.py` ne démarre pas dans l'image `simulation`. `micro_ros_agent` n'a pas de clé rosdep : l'image `base` et la CI l'ignorent (`--skip-keys micro_ros_agent`). Un espace de travail monté sur `/workspaces` masque l'agent installé dans l'image : dans ce cas, le compiler à nouveau (voir [Installation sans Docker](#installation-sans-docker)).

Les règles communes aux dépôts ROS de l'équipe (build, dépendances, lint, tests, CI) sont dans le standard ROS de l'équipe SONU (Méthodes, ROS).

## Image Docker et devcontainer

L'installation dans le conteneur publié est décrite dans [Premier démarrage](../utilisateur/2-premier-demarrage.md#installer-lenvironnement-sur-le-pc).

Pour construire l'image en local, depuis la racine du dépôt (le Dockerfile lit les `package.xml` du dépôt pour installer les dépendances) :

```shell
docker build -f .devcontainer/Dockerfile --target simulation -t minipock:dev-simulation .
```

Les dépendances viennent des `package.xml` par `rosdep` : une dépendance ajoutée à un paquet doit être déclarée dans son `package.xml`, puis l'image reconstruite. Le workflow `docker.yaml` republie les trois images quand le Dockerfile ou un `package.xml` change sur `main`, et à chaque tag.

### Lancer une commande avec `scripts/docker-run.sh`

Le script `scripts/docker-run.sh` lance une commande dans l'image `simulation` avec le dépôt monté sur `/workspaces/src/minipock` et un espace de travail colcon (`build/`, `install/`, `log/`) monté sur `/workspaces`. Il source ROS et l'espace de travail avant la commande :

```shell
scripts/docker-run.sh [--gpu] [--gui] "<commande>"
scripts/docker-run.sh --gpu "colcon build --symlink-install --merge-install"
```

- `--gpu` donne le GPU NVIDIA au conteneur (rendu matériel de Gazebo, NVIDIA container toolkit requis) ; `--gui` active l'affichage X11 pour RViz et Gazebo ; `--print` affiche la commande `docker` sans l'exécuter.
- Avec `--gpu` et `--gui` ensemble, le script pose les variables du PRIME render offload (`__NV_PRIME_RENDER_OFFLOAD=1`, `__GLX_VENDOR_LIBRARY_NAME=nvidia`, `__VK_LAYER_NV_optimus=NVIDIA_only`). Sur un portable hybride, l'écran est piloté par le GPU intégré : sans ces variables, Gazebo y crée son contexte GL et se bloque au démarrage (le serveur ne répond pas, les robots ne sont jamais créés et Nav2 attend des frames `odom` qui n'arrivent pas). Elles restent sans effet quand le GPU NVIDIA pilote l'écran.
- `MINIPOCK_WS` désigne l'espace de travail (par défaut `../ws`, à côté du dépôt) : en donner un par copie de travail du dépôt.
- `IMAGE` désigne l'image (par défaut `ghcr.io/catie-aq/minipock:<version>-simulation`, la version étant celle de `minipock/package.xml` ; `minipock:dev-simulation` après un build local).
- `ROS_DOMAIN_ID` et `GZ_PARTITION` sont dérivés du chemin du dépôt, la découverte est limitée à la machine : des simulations lancées depuis des copies différentes ne se voient pas.
- `DOCKER_EXTRA` ajoute des options à `docker run`, par exemple `-e LIBGL_ALWAYS_SOFTWARE=1`. Elles sont passées après celles du script, qui peuvent donc être surchargées : pour une même variable, le dernier `-e` l'emporte.

Piège après un `docker stop` : le conteneur est alors tué (SIGKILL) et laisse des sémaphores Fast DDS verrouillés dans `/dev/shm`. Les lancements suivants se bloquent à la création des participants (aucun message, Nav2 ne devient jamais actif), même avec `FASTDDS_BUILTIN_TRANSPORTS=UDPv4`, et `fastdds shm clean` ne les retire pas. Quand aucune simulation ne tourne, supprimer ses propres fichiers `/dev/shm/fastrtps_port*` et `/dev/shm/sem.fastrtps_port*`.

Le dossier `.devcontainer` sert aussi à VS Code (extension Dev Containers) : `devcontainer.json` ouvre le dépôt dans l'image `main-real`, avec le réseau de l'hôte, `/dev/dri` et `/dev/shm` montés et `ROS_DOMAIN_ID=10`.

## Compilation

Dans le conteneur, depuis `/workspaces` :

```shell
colcon build --symlink-install --merge-install
source install/setup.bash
```

- `--merge-install` est obligatoire : les chemins Gazebo ajoutés au `.bashrc` de l'image simulation supposent un dossier `install/share` unique.
- `--symlink-install` évite de recompiler après une modification d'un fichier Python, d'un launch ou d'un YAML de paramètres. Un fichier ajouté (une nouvelle carte, par exemple) demande quand même un nouveau `colcon build`.

## Tests

Tests unitaires de tous les paquets, sans la simulation :

```shell
colcon test --merge-install --pytest-args -m "not integration"
colcon test-result --verbose
```

`colcon test` signale `minipock_fleet_adapter` en échec : ce paquet n'a pas de test et pytest renvoie alors le code 5. La CI et `scripts/gate.sh` ne testent que la liste de paquets de `ros2-build-test.yaml`, qui l'exclut. `colcon test-result` compte les tests réellement lancés et doit afficher 0 échec.

Pour rejouer la CI sur un commit (export propre, pre-commit sans le sous-module, build et tests unitaires dans l'image), à la racine du dépôt :

```shell
scripts/gate.sh [<référence git>]
```

Le script teste l'état commité, pas l'arbre de travail. Il échoue si pre-commit échoue, si la compilation échoue, si un test échoue, si aucun test ne tourne ou si `colcon test` sort en erreur (par exemple un paquet sans test collecté). `IMAGE` désigne l'image utilisée (`minipock:dev-simulation` par défaut).

Les tests unitaires couvrent la validation du fichier de flotte, la fusion des paramètres Nav2 et le respect des limites du robot, le calcul d'odométrie de `raw_data_transformer`, l'URDF des deux cinématiques, les ponts Gazebo (dont leur QoS), le monde `office`, la construction des launches d'entrée (dont `slam:=true`) et la logique du nœud `firmware_updater`.

Le test d'intégration `minipock_bringup/test/test_sim_nav2.py` (marqueur `integration`) lance `sim.launch.py` sans interface avec deux robots dans le monde `office`, vérifie les topics, l'arbre TF et le serveur de carte unique, puis envoie un but `NavigateToPose` à chaque robot. Il compte en temps simulé :

```shell
colcon test --merge-install --packages-select minipock_bringup \
  --pytest-args -m integration --event-handlers console_direct+
colcon test-result --verbose
```

Ce test est facultatif : un `colcon test` ou un `pytest` sans `-m integration` le saute. Il tourne avec `-m integration`, ce que fait le job d'intégration de la CI, ou en local avec la variable `MINIPOCK_INTEGRATION=1`. Sans GPU, il tourne en rendu logiciel et dure beaucoup plus longtemps (voir [Sans écran ni GPU](#sans-écran-ni-gpu)).

## Lint

Le dépôt utilise `pre-commit` (hooks standards, `ruff` et `ruff format`, ligne de 99 caractères, configuration dans `pyproject.toml`). Sur l'hôte, à la racine du dépôt :

```shell
uvx pre-commit run --all-files
```

La CI (`ros2-build-test.yaml`) relance pre-commit, puis compile et teste les paquets avec le workflow partagé `catie-aq/ros_workflows`, puis lance le test d'intégration de `minipock_bringup` sur un runner GPU. Une compilation sous ROS 2 Rolling tourne chaque semaine (`ros2-rolling.yaml`) : c'est une alerte précoce, elle ne bloque aucune PR.

## Sans écran ni GPU

Sur une machine sans écran (CI, serveur, conteneur sans `/dev/dri`), Gazebo tourne en mode serveur et en rendu logiciel :

```shell
export LIBGL_ALWAYS_SOFTWARE=1
ros2 launch minipock_bringup sim.launch.py headless:=true rviz:=false
```

Le LiDAR simulé (`gpu_lidar`) est alors calculé par le processeur. Mesuré dans le monde `office` avec deux robots, la simulation tourne à environ 3 % du temps réel : les attentes des tests et des scripts doivent compter en temps simulé (`/clock`), pas en temps mur.

Avec un GPU NVIDIA, lancer le conteneur avec `--gpus all` et `/dev/dri` pour garder le rendu matériel.

Pour ne pas parler aux robots réels pendant un essai local, prendre un autre domaine ROS que 10 et limiter la découverte à la machine :

```shell
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
```

## Claude Code

Le dépôt a un `CLAUDE.md` à la racine : paquets, commandes, conventions et pièges connus, tenus à jour à chaque changement. Claude Code le lit au début de chaque session. Trois skills de projet, dans `.claude/skills/`, couvrent les gestes répétitifs : `minipock-test` (compiler et tester dans le conteneur), `minipock-sim` (lancer et sonder la simulation) et `minipock-release` (figer une version).

## Installation sans Docker

Pour travailler hors conteneur, il faut Ubuntu 24.04 et [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html).

Créer un espace de travail et cloner les dépôts MiniPock et micro-ROS :

```shell
mkdir -p ~/colcon_ws/src
cd ~/colcon_ws/src
git clone --recurse-submodules https://github.com/catie-aq/minipock.git
git clone -b jazzy https://github.com/micro-ROS/micro_ros_setup.git
```

Installer les dépendances avec `rosdep` :

```shell
cd ~/colcon_ws
sudo apt update && rosdep update
rosdep install --from-paths src --ignore-src -y
```

Compiler, puis créer et compiler l'agent micro-ROS, comme le fait l'image `real` :

```shell
colcon build --merge-install
source install/setup.bash
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh --merge-install
source install/setup.bash
```

L'image `real` épingle `micro_ros_setup` sur un commit précis de la branche `jazzy` ; ici, la pointe de la branche est utilisée.
