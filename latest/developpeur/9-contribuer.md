---
title: Contribuer et publier une version
sidebar_position: 9
---

MiniPock tient dans quatre dépôts aux règles de livraison différentes : les paquets ROS (`minipock`), les deux firmwares (`minipock_zephyr-demo` et `minipock_mbed-rbdc`) et cette documentation (`minipock_documentation`).

## Conventions communes

- Code, commentaires et docstrings en anglais ; documentation utilisateur en français.
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/), en anglais : `type(scope): subject`.
- Branches nommées `type/short-description` (`feat/`, `fix/`, `docs/`, `chore/`, `ci/`).
- Chaque dépôt a une configuration pre-commit, à passer avant de pousser :

  ```shell
  uvx pre-commit run --all-files
  ```

## Contribuer au dépôt minipock

1. Créer une branche depuis `main`.
2. Faire les modifications, avec leurs tests, et mettre à jour `CLAUDE.md` si une commande, un launch, un argument, un emplacement de fichier ou une convention change.
3. Avant de pousser, `scripts/gate.sh` rejoue la CI en local sur un commit (voir [Environnement de développement](./2-environnement-de-dev.md#tests)). Ouvrir une PR vers `main` : la CI lance pre-commit, la compilation et les tests des paquets dans l'image ROS, puis le test d'intégration de simulation sur un runner GPU.
4. Une fois la CI verte, fusionner la PR en rebase : c'est la seule méthode permise sur `main`, qui garde un historique linéaire. La relecture n'est pas obligatoire.

Une modification qui touche le contrat avec le firmware (topics, types, frames, services, voir [Système embarqué et contrat firmware](./7-systeme-embarque.md#contrat-micro-ros)) demande la modification correspondante dans le dépôt firmware. La CI de `minipock` ne voit pas le robot réel.

## Contribuer aux firmwares

Pour `minipock_zephyr-demo` et `minipock_mbed-rbdc`, toute modification passe par une PR relue par un collègue avant la fusion. Les essais sur le robot réel se font avec une sonde de programmation à portée, pour pouvoir reflasher un firmware défaillant.

## Contribuer à la documentation

Les pages se modifient dans `latest/` uniquement : les dossiers de version (`2.2.1/`…) sont figés. Les images vont dans `img/`. Le site est publié automatiquement depuis la branche par défaut du dépôt, quelques minutes après chaque push.

Quelques règles, que vérifie la page qualité du site :

- un titre de page avec des espaces, pas en `snake_case` ;
- pas de page vide ni de dossier qui ne contient qu'une page ;
- pas de texte copié d'une page à l'autre : renvoyer par un lien.

## Publier une version de minipock

Les numéros de version suivent [SemVer](https://semver.org/). La version de référence est celle de `minipock/package.xml`.

1. Sur une branche, mettre la nouvelle version dans `minipock/package.xml` et dans les autres `package.xml` et `setup.py` du dépôt : tous les paquets portent la même version, sauf `minipock_fleet_adapter` et `minipock_msgs`, et un test le vérifie.
2. Dans `CHANGELOG.md`, renommer la section `Unreleased` au nom de la version, avec le lien vers sa release.
3. Ouvrir la PR (commit `chore(release): bump version to X.Y.Z`) et la fusionner une fois la CI verte.
4. Au push sur `main`, le workflow de tag lit la version de `minipock/package.xml`. Si elle est nouvelle, il crée le tag `X.Y.Z` et une release en brouillon. Relire la release et la publier sur GitHub.

Le workflow Docker publie les images `base`, `simulation` et `real` à chaque push sur `main` qui touche le `Dockerfile` ou un `package.xml`, et à chaque tag de version.

## Publier une version du firmware Zephyr

1. Mettre la version dans `CONFIG_MCUBOOT_IMGTOOL_SIGN_VERSION` (`app/base_application/prj.conf`) : c'est elle que le robot annonce lors des mises à jour.
2. Compléter `CHANGELOG.md` et faire relire la PR.
3. Après la fusion, pousser le tag `vX.Y.Z`. Le workflow de release compile l'image signée et crée une release en brouillon avec le fichier `.bin`.
4. Publier la release : tant qu'elle est en brouillon, le nœud `firmware_updater` ne la voit pas et les robots ne se mettent pas à jour.

## Publier une version de la documentation

Une version de MiniPock combine une version de la mécanique, du firmware et des paquets ROS. La documentation se fige une fois les trois blocs publiés, comme pour la 2.2.1 :

1. Copier `latest/` dans un dossier au nom de la version (`X.Y.Z/`).
2. Dans `X.Y.Z/index.md`, remplacer le titre `latest` par `X.Y.Z`.
3. Dans le `index.md` à la racine du dépôt, ajouter l'entrée de la version au changelog : tableau des versions des trois blocs, avec leurs liens, et liste des changements.
4. Committer (`docs: freeze documentation as version X.Y.Z`), puis poser le tag `X.Y.Z` sur ce commit.
