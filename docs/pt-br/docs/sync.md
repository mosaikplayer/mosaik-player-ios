---
title: Sincronização e armazenamento
description: O que o Mosaik copia para o iPhone, como baixar vídeos e como limitar ou liberar o espaço usado.
---

O Mosaik mantém no iPhone uma cópia dos dados das suas bibliotecas. Com isso, as miniaturas, os filtros e a busca respondem rápido, e você pode navegar mesmo quando não é possível acessar o servidor. A sincronização não copia vídeos, músicas nem fotos. Para assistir a vídeos sem o servidor, [baixe-os](#downloads).

## O que é sincronizado {#what-is-synced}

| Processo | O que faz |
| --- | --- |
| Metadados | Copia títulos, descrições, elenco e outros dados da biblioteca. É necessário para os filtros, a busca e Pessoas. |
| Imagens | Carrega com antecedência os pôsteres e outras imagens de Filmes, Séries e Vídeos. |
| Barras pretas | Verifica se os vídeos têm barras pretas gravadas na imagem, para que o reprodutor possa deixá-las de fora. |

## Quando a sincronização acontece {#when-it-runs}

- **Depois da configuração:** a sincronização de metadados começa imediatamente.
- **Automaticamente:** uma vez por dia, em um horário escolhido pelo iOS, enquanto o iPhone está carregando e conectado à internet. Primeiro vem a sincronização de metadados, depois a sincronização de imagens e a detecção de barras pretas. Em **Ajustes › Sincronização**, as três opções em **Sincronização agendada** ativam ou desativam cada processo. Todas vêm ativadas.
- **Manualmente:** abra um processo em **Processos de sincronização** e toque em **Iniciar agora**. A página mostra o progresso e as últimas execuções. **Cancelar** interrompe uma execução.
- **Para as bibliotecas que você está vendo:** puxe para baixo na biblioteca. Isso inicia só a sincronização de metadados. Em Fotos, ela inclui todas as bibliotecas de fotos.

## Downloads {#downloads}

Você pode baixar filmes, episódios, temporadas inteiras e os vídeos da aba Vídeos e reproduzi-los sem o servidor. Não é possível baixar músicas nem fotos.

1. Toque em um filme, episódio ou vídeo para abrir os detalhes e, no menu **…**, toque em **Baixar**. Em uma temporada, a opção se chama **Baixar temporada**. O menu **…** do reprodutor também tem **Baixar**.
2. Escolha uma qualidade. A lista mostra o tamanho de cada uma.

| Qualidade | O que você recebe |
| --- | --- |
| **Original** | O arquivo sem alterações, com todas as faixas de áudio e legendas. |
| Qualidades mais baixas, de 1080p a 480p | Um arquivo menor, que seu servidor converte antes. Ele tem uma única faixa de áudio, e as legendas que você selecionou para o vídeo fazem parte da imagem. A conversão exige um Plex Pass. |

- O proprietário do servidor precisa permitir downloads para sua conta do Plex.
- Os downloads continuam quando você sai do Mosaik, mas não quando você fecha o app no seletor de apps. Um arquivo convertido também pode ter que esperar até você abrir o Mosaik de novo.
- Na visualização com miniaturas, um download concluído tem uma seta na capa. O filtro **No dispositivo** mostra só os downloads concluídos. Em Séries, um único episódio baixado basta para as duas coisas.
- Se você assistir a algo sem conexão, o Mosaik informa mais tarde ao seu servidor Plex onde você parou e se chegou ao fim.
- Para remover um download, toque em **Remover download** no menu **…**.

**Ajustes › Downloads** tem estas opções:

| Ajuste | O que faz |
| --- | --- |
| Somente por Wi-Fi | Baixa apenas por Wi-Fi. Vem ativado. |
| Downloads simultâneos | Um, dois ou três ao mesmo tempo. Por padrão, um. |
| Espaço máximo | Pausa os downloads antes que eles ultrapassem o espaço que você escolher aqui. Por padrão, sem limite. |
| Espaço livre mínimo | Pausa os downloads antes que o espaço livre no iPhone fique abaixo do valor que você escolher aqui. Por padrão, sem limite. |
| Remover após assistir | Remove um download depois que você assiste ao vídeo. Vem desativado. |

**Fila de downloads**, na mesma página, mostra o que ainda está sendo baixado. Ali você pode pausar, retomar ou cancelar os downloads. **Gerenciar downloads** lista os downloads concluídos e o espaço que eles ocupam. Ali você pode remover um ou todos.

## Armazenamento {#storage}

**Ajustes › Sincronização › Limites do cache** define quanto espaço cada cache pode ocupar: 1 GB, 2 GB, 5 GB, 10 GB ou “Sem limite”. Por padrão, o limite de cada um é de 5 GB.

| Cache | Conteúdo |
| --- | --- |
| Prévias | Imagens de prévia para a barra de progresso do reprodutor |
| Imagens | Pôsteres, capas e outras imagens |
| Metadados | Dados da biblioteca |

**Informações do cache** mostra quanto espaço cada cache ocupa. Ali você pode limpar os caches, um por um ou todos de uma vez. As letras de músicas salvas também aparecem ali; elas não têm limite de tamanho. Limpar todos os caches também apaga as posições de reprodução salvas no iPhone. As posições já informadas ao seu servidor Plex continuam nele.

Os downloads não são caches: os limites do cache não se aplicam a eles, e limpar os caches não os remove. Os downloads não fazem parte do backup do iPhone.

Cada perfil tem seus próprios caches e downloads. Apagar um perfil apaga os dois.
