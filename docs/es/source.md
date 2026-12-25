---
title: Componentes de código abierto
layout: docs
nav: docs
table:
  component: Componente
  version: Versión
  license: Licencia
  upstream: Código fuente original
  changed: Modificado para Mosaik
  "yes": "Sí"
  "no": "No"
  build: Build de Mosaik
  archive: Paquete de código fuente
---

Mosaik reproduce los vídeos con software de código abierto. La app muestra estos componentes y los textos completos de sus licencias en Ajustes › Licencias de código abierto.

{% include components.html %}

FFmpeg se compila sin partes con licencia GPL, sin partes no libres y sin partes que exijan la versión 3 de la licencia, y se incluye en forma de bibliotecas dinámicas separadas.

## El código fuente tal como se usa en Mosaik {#source-code-as-used-in-mosaik}

Para cada build de Mosaik, el código fuente de estos componentes se publica como descarga en [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases), exactamente como está integrado en la app, con los cambios de Mosaik, los scripts de compilación y los textos de las licencias.

{% include source-archives.html %}

Cada paquete contiene instrucciones de compilación en `README-SOURCE.txt`. Si falta el paquete de tu build, escribe a [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

La tabla muestra los componentes del build actual; cada paquete de código fuente contiene la lista de su propio build.
