---
title: Configuration de flotte
sidebar_position: 4
---

Toute la configuration d'un usage (simulation ou robots réels) tient dans un fichier YAML de flotte : préfixe des namespaces, monde, carte, configuration RViz et, pour chaque robot, sa cinématique et sa position de départ. Les fichiers fournis vivent dans `minipock_bringup/config/`, et le fichier est validé au lancement.

Le fichier est lu une seule fois, par le launch d'entrée (`sim.launch.py` ou `real.launch.py`), qui transmet ensuite des valeurs simples aux launches par robot. Un autre usage se décrit dans un autre fichier : il n'y a pas de surcharge champ par champ en ligne de commande.

Les champs `bringup` et `use_sim_time` des versions 2.2.x n'existent plus : le launch d'entrée fixe `use_sim_time` selon le mode, et un fichier qui contient encore l'un de ces champs est refusé.

## Schéma du fichier

```yaml
namespace: minipock_
world: "office"
map: "office"
rviz: "fleet"
fleet:
  "0":
    mode: holonomic
    position: [6.2, -5.5]
  "1":
    mode: differential
    position: [8.05, -6.3, 1.57]
    nav2_params: "mon_reglage.yaml"
```

### Champs de premier niveau

Tous sont obligatoires, et aucun autre champ n'est accepté.

| Champ | Type | Rôle |
| --- | --- | --- |
| `namespace` | texte, minuscules, chiffres et `_`, commence par une lettre | préfixe des namespaces des robots |
| `world` | texte | monde Gazebo, nom d'un fichier de `minipock_gz/worlds` sans `.sdf` ; ignoré par `real.launch.py` mais obligatoire |
| `map` | texte | carte de la navigation, nom d'un fichier de `minipock_navigation2/map` sans `.yaml` |
| `rviz` | texte | configuration RViz, nom d'un fichier de `minipock_navigation2/rviz` sans `.rviz` |
| `fleet` | dictionnaire, au moins un robot | robots de la flotte, indexés par leur identifiant |

`world`, `map` et `rviz` désignent des fichiers installés : une carte ou une configuration RViz ajoutée doit être copiée dans le paquet `minipock_navigation2`, puis l'espace de travail recompilé.

### Champs d'un robot

L'identifiant d'un robot est une clé de `fleet` faite de minuscules et de chiffres. Il s'écrit entre guillemets (`"0":`) : sans guillemets, YAML lit `0` comme un nombre et le fichier est refusé. Le namespace du robot est le préfixe suivi de l'identifiant : `minipock_` et `"0"` donnent `minipock_0`.

| Champ | Obligatoire | Type | Rôle |
| --- | --- | --- | --- |
| `mode` | oui | `differential` ou `holonomic` | cinématique du robot |
| `position` | oui | `[x, y]`, `[x, y, yaw]` ou `null` | position de départ dans le repère `map`, en mètres et en radians (`yaw` vaut 0 s'il est absent) |
| `nav2_params` | non | texte | surcouche de paramètres Nav2 propre au robot : chemin d'un fichier, ou nom d'un fichier de `minipock_navigation2/param` |

La position de départ sert deux fois : en simulation, c'est l'endroit où le robot apparaît dans Gazebo ; dans les deux modes, c'est la pose initiale donnée à l'AMCL du robot. Elle doit donc correspondre à l'endroit où le robot réel est posé au lancement, sinon il faut lui redonner sa position dans RViz (voir [Naviguer](../utilisateur/5-naviguer.md)).

Avec `position: null`, le robot est placé automatiquement : à l'origine de la carte, puis sur des cercles de rayon 1 m, 2 m… autour d'elle (8 positions par cercle), à au moins 0,5 m de chaque position déclarée. Ce placement ne regarde pas la carte : une position automatique peut tomber dans un mur.

`nav2_params` est décrit dans [Navigation](./6-navigation.md#surcouche-dun-robot).

## Fichiers fournis

| Fichier | Usage | Monde | Carte | Robots |
| --- | --- | --- | --- | --- |
| `minipocks.yaml` | défaut de `sim.launch.py` | `office` | `office` | `minipock_0` holonome en (6,2 ; -5,5), `minipock_1` différentiel en (8,05 ; -6,3) |
| `minipocks_real.yaml` | défaut de `real.launch.py` | `empty_room_world` (non utilisé) | `catie` | `minipock_0` holonome et `minipock_1` différentiel, tous deux en (0 ; 0) |

Les positions de `minipocks_real.yaml` sont à renseigner selon l'endroit où les robots sont posés.

## Utiliser un autre fichier

L'argument `config` des launches d'entrée accepte un chemin ou le nom d'un fichier installé dans `minipock_bringup/config` :

```shell
ros2 launch minipock_bringup sim.launch.py config:=/workspaces/minipock/ma_flotte.yaml
ros2 launch minipock_bringup real.launch.py config:=minipocks_real.yaml
```

Un fichier passé par son chemin n'a pas besoin d'être installé ni recompilé. Le plus simple est de partir d'une copie d'un fichier fourni.

## Validation

Le fichier est validé par un schéma JSON (`minipock_bringup.config`) avant le lancement de quoi que ce soit. Une erreur arrête le launch avec un message qui désigne le champ fautif :

| Message | Cause |
| --- | --- |
| `Fleet file 'nope.yaml' not found. Installed files in …: minipocks.yaml, minipocks_real.yaml` | `config` n'est ni un chemin existant ni un fichier installé |
| `Field(s) use_sim_time are removed: they are set by the entry launch` | champ `bringup` ou `use_sim_time` d'une version 2.2.x |
| `Fleet id 0 is not a string: quote it in the YAML (e.g. "0":)` | identifiant de robot sans guillemets |
| `Invalid fleet file at robot 0 mode: 'omni' is not one of ['differential', 'holonomic']` | valeur hors schéma, ici une cinématique inconnue |
| `Invalid fleet file at <root>: 'map' is a required property` | champ obligatoire absent |

En simulation, une flotte de plus de 18 robots est refusée (voir [Simulation](./5-simulation.md#apparition-dun-robot)).

Une erreur de `nav2_params` (fichier introuvable, clé sans valeur) arrête aussi le launch, au moment du rendu des paramètres Nav2.
