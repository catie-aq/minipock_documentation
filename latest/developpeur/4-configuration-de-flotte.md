---
title: Configuration de flotte
sidebar_position: 4
---

Toute la configuration d'un usage (simulation ou robots réels) tient dans un fichier YAML de flotte : préfixe des namespaces, monde, carte, configuration RViz et, pour chaque robot, sa cinématique et sa position de départ. Les fichiers fournis vivent dans `minipock_bringup/config/`, et le fichier est validé au lancement.

:::info À compléter

La phase 2 de la réécriture ajoute :

- le schéma du fichier, champ par champ (types, valeurs par défaut, contraintes) ;
- les fichiers fournis (`minipocks.yaml` pour la simulation, `minipocks_real.yaml` pour les robots réels) ;
- le passage d'un autre fichier au lancement ;
- la surcharge des paramètres Nav2 par robot ;
- les messages d'erreur de validation.

Les champs `bringup` et `use_sim_time` des versions 2.2.x disparaissent : le launch d'entrée les fixe selon le mode.

:::

## Schéma du fichier

## Fichiers fournis

## Utiliser un autre fichier

## Validation
