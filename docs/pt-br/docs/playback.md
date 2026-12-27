---
title: Reprodução
description: Como o Mosaik reproduz vídeos e músicas e o que fazem os controles do reprodutor.
---

## Primeiro, o arquivo original {#original-files-first}

Quando você inicia um vídeo, o Mosaik reproduz o arquivo original do seu servidor e o decodifica no iPhone. Já um [vídeo baixado](/pt-br/docs/sync/#downloads) é reproduzido a partir do iPhone.

- Se o servidor recusar a reprodução do arquivo original, o reprodutor mostra **Reprodução direta indisponível**.
- O Mosaik não é compatível com filmes divididos em vários arquivos.

### Qualidade do vídeo {#video-quality}

Se sua conexão for lenta demais para o original, abra o menu **…** do reprodutor, toque em **Qualidade do vídeo** e escolha uma qualidade mais baixa. O servidor então converte o vídeo para 1080p, 720p ou 480p enquanto você assiste.

- Na lista, **Reprodução direta** é o original. As outras qualidades só aparecem se precisarem de menos dados.
- Sua escolha vale também para os próximos vídeos da fila. O próximo vídeo que você iniciar manualmente começa de novo com o original.
- O servidor insere as legendas selecionadas na imagem. Com isso, o botão do tamanho da imagem fica em cinza até você desativar as legendas ou voltar para **Reprodução direta**.
- Se o servidor recusar a mudança, uma mensagem avisa, e o vídeo continua na qualidade em que estava.

## Reprodutor de vídeo {#video-player}

**Toque** na imagem para mostrar ou ocultar os controles.

| Controle | O que faz |
| --- | --- |
| Barra de progresso | Arraste para avançar ou voltar no vídeo. Para ter mais precisão, afaste o dedo da barra, movendo-o para cima. Uma imagem de prévia aparece quando o servidor tem essas imagens, mas não em um vídeo baixado. |
| Botões de voltar e avançar | Voltam ou avançam 15 segundos. |
| Botões de vídeo anterior e próximo vídeo | Aparecem durante a reprodução de uma fila. Passam para o vídeo anterior ou para o próximo. |
| **Pular abertura**, **Pular créditos** | Veja [Pular abertura e créditos](#skip-intros-and-credits). |
| Título | Abre os detalhes do filme ou do episódio. |
| Botão do cadeado | Mantém a orientação atual. |
| Botão do tamanho da imagem | “Imagem inteira” mostra a imagem completa. “Tela preenchida” ocupa a tela toda. |
| Menu **…** | **Faixa de áudio**, **Legendas**, **Qualidade do vídeo**, **Avaliar** (no Jellyfin, **Adicionar aos favoritos**), **Baixar**, **Ver informações do arquivo** e **Ver detalhes do filme** ou **Ver detalhes do episódio**. |
| Botão da fila | Aparece durante a reprodução de uma fila, por exemplo um episódio e os seguintes. Abre a lista; toque em um vídeo para ir até ele. |

Gestos na imagem:

- Faça o gesto de **pinça** para ampliar e depois **arraste** para mover a imagem.
- **Deslize para baixo** para reduzir o reprodutor a um minirreprodutor acima da barra de abas.

O reprodutor não tem controle de velocidade nem timer de repouso.

### Pular abertura e créditos {#skip-intros-and-credits}

**Pular abertura** aparece durante a abertura de um episódio, e **Pular créditos**, durante os créditos de qualquer vídeo. Seu servidor precisa ter marcado esses trechos. No Plex, isso exige um Plex Pass no servidor; no Jellyfin, um plugin que encontre os trechos.

- O botão aparece por 5 segundos e volta sempre que os controles estão visíveis.
- Se houver uma cena depois dos créditos, **Pular créditos** vai direto para ela.
- Se não houver nada depois dos créditos, **Pular créditos** marca o vídeo como assistido e inicia o próximo vídeo da fila. Sem um próximo vídeo, o botão não aparece.
- Para desativar os botões, use **Mostrar “Pular abertura” e “Pular créditos”** em **Ajustes › Reprodução**.

### Áudio e legendas {#audio-and-subtitles}

- O Mosaik salva a faixa de áudio e as legendas que você escolhe. Em uma série, o idioma escolhido vale também para os episódios seguintes. Durante a reprodução de um vídeo baixado, sua escolha não é salva e só vale até você parar a reprodução.
- As legendas podem ser texto, como SRT ou ASS, ou imagens, como PGS ou VobSub. Podem estar dentro do arquivo ou em arquivos separados.

### Barras pretas {#black-bars}

Alguns vídeos têm barras pretas em cima e embaixo que fazem parte da imagem. O Mosaik detecta essas barras. “Imagem inteira” e “Tela preenchida” passam então a considerar só a imagem real, de modo que “Tela preenchida” ocupa a tela toda sem as barras.

- As barras encontradas durante a reprodução só são consideradas na próxima vez que você tocar no botão do tamanho da imagem.
- O Mosaik também pode verificar suas bibliotecas com antecedência. Veja [Sincronização e armazenamento](/pt-br/docs/sync/).

### Os episódios e a fila {#episodes-and-the-queue}

Quando você reproduz um episódio, os seguintes entram na fila, e o reprodutor continua automaticamente com o próximo. Durante a reprodução de um vídeo, você pode adicionar outros: abra os detalhes deles e, no menu **…**, toque em **Reproduzir a seguir** ou **Adicionar à fila**.

## Retomar {#resume}

O Mosaik informa a posição da reprodução ao seu servidor enquanto você assiste, para que outros apps possam continuar dali. No caso de um vídeo baixado, o Mosaik envia a posição depois que você para, ou mais tarde, se não houver conexão.

É possível retomar um título quando você parou pelo menos 15 segundos depois do início e mais de 20 segundos antes do fim. Em uma série, o botão mostra com qual episódio a reprodução continua, por exemplo **Retomar (S01E02)**.

## Sair do app {#leaving-the-app}

Três opções em **Ajustes › Reprodução** definem o que acontece quando você sai do Mosaik durante a reprodução. Todas vêm ativadas.

| Ajuste | Quando está ativado |
| --- | --- |
| Controles de reprodução do iOS | Os vídeos e as músicas aparecem, com seus controles, na Tela Bloqueada e na Central de Controle. |
| Reproduzir em segundo plano | O som continua quando você sai do app ou bloqueia o iPhone. |
| PIP ao sair do app | O vídeo em reprodução continua em uma janela pequena quando você sai do app. |

Cada opção depende da que está acima dela. Se você desativar uma, as que estão abaixo também serão desativadas.

O PIP (Picture in Picture) começa automaticamente; o reprodutor não tem um botão para isso. O vídeo aparece sem legendas, a não ser que o servidor tenha convertido o vídeo e inserido as legendas na imagem.

**Buffer**, na mesma página, define quanto do vídeo o Mosaik carrega com antecedência: 1, 2, 5 ou 10 minutos.

## Música {#music}

- Toque em uma música para reproduzi-la. Em um álbum, **Reproduzir álbum** segue a ordem das músicas, e **Aleatório** reproduz o álbum em ordem aleatória. Se você tocar em uma música do álbum, a reprodução começa a partir dela.
- **Criar rádio** reproduz músicas que combinam com uma música, um álbum, um artista, um gênero, uma coleção ou uma playlist. A opção fica em cinza em bibliotecas que salvam o progresso de cada faixa, como as de audiolivros.
- O minirreprodutor acima da barra de abas mostra a música atual. Toque nele para abrir o reprodutor completo.
- O reprodutor completo tem **Letra**, o seletor da saída de áudio para AirPlay e Bluetooth e a **Fila**.
- O menu **…** do reprodutor completo tem **Criar rádio**, **Avaliar música**, **Avaliar álbum**, **Avaliar artista**, **Ver álbum**, **Ver artista** e **Mostrar informações** e, nos audiolivros, **Mostrar capítulos**.

As letras vêm do seu servidor ou do arquivo. As letras sincronizadas acompanham a música, e um toque em uma linha leva até aquele trecho.

Quando você inicia um álbum, uma música ou uma reprodução aleatória, a fila atual é substituída. O reprodutor não tem um botão para repetir.

A música é reproduzida a partir do arquivo original pelo reprodutor de áudio do iOS. Se o iOS não puder reproduzir o formato de um arquivo, aparece uma mensagem.

## Quando a reprodução falha {#when-playback-fails}

- Se a conexão cair, o reprodutor mostra que está carregando enquanto o Mosaik tenta reconectar. Se isso não funcionar, aparece uma mensagem com **Tentar novamente**.
- Se um vídeo falhar por outro motivo, aparece uma mensagem com **Tentar novamente**. **Tentar novamente** carrega o mesmo vídeo outra vez.
- Se uma música falhar, toque em **Tentar novamente** na página ou na seta circular do reprodutor completo.
- Se o vídeo travar quando você estiver fora de casa, escolha uma [qualidade de vídeo](#video-quality) mais baixa e verifique **Ajustes › Informações do servidor**. No Plex, as conexões **Relay** são limitadas.
