---
title: Componentes de código aberto
layout: docs
nav: docs
table:
  component: Componente
  version: Versão
  license: Licença
  upstream: Código-fonte original
  changed: Modificado para o Mosaik
  "yes": "Sim"
  "no": "Não"
  build: Build do Mosaik
  archive: Pacote de código-fonte
---

O Mosaik reproduz vídeos com software de código aberto. O app lista esses componentes e os textos completos das licenças em Ajustes › Licenças de código aberto.

{% include components.html %}

O FFmpeg é compilado sem partes sob a licença GPL, sem partes não livres e sem partes que exigem a versão 3 da licença, e é incluído como bibliotecas dinâmicas separadas.

## Código-fonte usado no Mosaik {#source-code-as-used-in-mosaik}

Para cada build do Mosaik, o código-fonte desses componentes é publicado para download em [Releases](https://github.com/mosaikplayer/mosaik-player-ios/releases), exatamente como foi incorporado ao app, com as alterações do Mosaik, os scripts de compilação e os textos das licenças.

{% include source-archives.html %}

Cada pacote contém instruções de compilação em `README-SOURCE.txt`. Se o pacote do seu build não estiver lá, escreva para [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org).

A tabela mostra os componentes do build atual; cada pacote de código-fonte traz a lista do respectivo build.
