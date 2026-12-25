---
title: Composants open source
layout: docs
nav: docs
table:
  component: Composant
  version: Version
  license: Licence
  upstream: Code source d’origine
  changed: Modifié pour Mosaik
  "yes": "Oui"
  "no": "Non"
  build: Build de Mosaik
  archive: Archive du code source
---

Mosaik lit les vidéos avec des logiciels open source. L’app contient la liste de ces composants et le texte complet de leurs licences dans Réglages › Licences open source.

{% include components.html %}

FFmpeg est compilé sans éléments sous licence GPL, sans éléments non libres et sans éléments qui exigent la version 3 de la licence, et il est fourni sous forme de bibliothèques dynamiques séparées.

## Le code source utilisé dans Mosaik {#source-code-as-used-in-mosaik}

Pour chaque build de Mosaik, le code source de ces composants, exactement tel qu’il est intégré à l’app, est proposé en téléchargement sous [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases), avec les modifications de Mosaik, les scripts de compilation et les textes des licences.

{% include source-archives.html %}

Chaque archive contient des instructions de compilation dans `README-SOURCE.txt`. Si l’archive de votre build manque, écrivez à [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

Le tableau présente les composants du build actuel ; chaque archive de code source contient la liste de son propre build.
