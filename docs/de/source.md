---
title: Open-Source-Komponenten
layout: docs
nav: docs
table:
  component: Komponente
  version: Version
  license: Lizenz
  upstream: Originalquelle
  changed: Für Mosaik geändert
  "yes": "Ja"
  "no": "Nein"
  build: Mosaik-Build
  archive: Quellcode-Archiv
---

Mosaik spielt Videos mit Open-Source-Software ab. Die App zeigt diese Komponenten und ihre vollständigen Lizenztexte unter Einstellungen › Open-Source-Lizenzen.

{% include components.html %}

FFmpeg ist ohne GPL-, Non-free- und Version-3-Bestandteile gebaut und wird in Form separater dynamischer Bibliotheken ausgeliefert.

## Quellcode, wie er in Mosaik verwendet wird {#source-code-as-used-in-mosaik}

Für jeden Mosaik-Build steht der Quellcode dieser Komponenten unter [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases) zum Download bereit, und zwar genau so, wie er in die App eingebaut ist, mit den Änderungen von Mosaik, den Build-Skripten und den Lizenztexten.

{% include source-archives.html %}

Jedes Archiv enthält eine Build-Anleitung in `README-SOURCE.txt`. Fehlt das Archiv für deinen Build, schreib an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

Die Tabelle zeigt die Komponenten des aktuellen Builds. Jedes Quellcode-Archiv enthält die Liste für seinen eigenen Build.
