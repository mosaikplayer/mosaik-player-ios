---
title: Open-Source Components
layout: docs
nav: docs
table:
  component: Component
  version: Version
  license: License
  upstream: Upstream source
  changed: Changed for Mosaik
  "yes": "Yes"
  "no": "No"
  build: Mosaik build
  archive: Source archive
---

Mosaik plays video with open-source software. The app lists these components and their full license texts under Settings › Open Source Licenses.

{% include components.html %}

FFmpeg is built without GPL, non-free or version-3 parts and is shipped as separate dynamic libraries.

## Source code as used in Mosaik

For each Mosaik build, the source of these components exactly as built into the app, including Mosaik's changes, the build scripts and the license texts, is published as a download under [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases).

{% include source-archives.html %}

Each archive contains build instructions in `README-SOURCE.txt`. If the archive for your build is missing, write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

The table shows the components of the current build; each source archive carries the list for its own build.
