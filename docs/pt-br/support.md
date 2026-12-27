---
title: Suporte
layout: support
description: Como relatar um problema, enviar feedback ou falar com o desenvolvedor.
faq_title: Perguntas frequentes
faq:
  - q: "O reprodutor mostra “Reprodução direta indisponível”. O que posso fazer?"
    a: "Ao iniciar um vídeo do seu servidor, o Mosaik usa o arquivo original. A mensagem informa por que isso não funcionou. Não é possível reproduzir filmes divididos em vários arquivos. Quando essa mensagem aparece, **Qualidade do vídeo** não ajuda, porque só é possível alterá-la quando um vídeo já está sendo reproduzido."
  - q: "O vídeo trava ou não começa quando estou fora de casa."
    a: "Abra **Ajustes › Informações do servidor**. No Plex, uma conexão **Relay** tem largura de banda limitada: configure o acesso remoto no seu servidor Plex ou digite o endereço do servidor em **Endereço personalizado**. Nos dois tipos de servidor, uma **Qualidade do vídeo** mais baixa no reprodutor ajuda quando a conexão é lenta."
  - q: "Os filtros ou a busca não encontram tudo."
    a: "Eles usam os dados da biblioteca salvos no iPhone. Abra **Ajustes › Sincronização › Metadados** e verifique se uma sincronização foi concluída, ou toque em **Iniciar agora**."
  - q: "O Mosaik não encontra meu servidor em casa."
    a: "Verifique se o Mosaik pode usar a rede local. No iPhone, abra **Ajustes › Privacidade e Segurança › Rede Local**. Se você já tem um perfil e o servidor ainda não aparece, digite o endereço dele em **Ajustes › Informações do servidor**: **Endereço personalizado** no Plex, **Endereço** no Jellyfin."
  - q: "Esqueci o código de um perfil."
    a: "Não é possível redefinir um código. Se você conseguir abrir outro perfil, configure um novo perfil para o mesmo usuário em **Ajustes › Gerenciar perfis › Adicionar perfil**. Se o Mosaik abrir com o perfil bloqueado, apague o app e instale-o novamente. Isso remove do iPhone todos os perfis e os downloads deles. Consulte [Privacidade e bloqueio do app](/pt-br/docs/privacy-lock/)."
  - q: "Como faço para sair da conta?"
    a: "Apague o perfil em **Ajustes › Gerenciar perfis**. Isso remove do iPhone os dados de login, os ajustes, os dados em cache e os downloads do perfil."
---

## Relatar um problema ou enviar feedback

Use os formulários da página [Issues](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose) no GitHub. Você precisa de uma conta gratuita do GitHub. Para perguntas e ideias, use a página [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions). Você pode escrever em português, inglês ou alemão.

Um bom relato informa:

- o que você fez, o que aconteceu e o que você esperava;
- a versão e o build do app (no Mosaik, em **Ajustes › Sobre o Mosaik**), a versão do iOS e o modelo do iPhone;
- em caso de problemas de reprodução: o tipo de arquivo (contêiner, formato de vídeo e de áudio, resolução) e se o problema acontece com todos os arquivos ou só com alguns.

## O que nunca publicar

Tudo o que você escreve em Issues e Discussions é público. Não publique tokens de acesso, senhas, endereços de servidores, endereços de e-mail de contas nem capturas de tela que mostrem esses dados.

## Outra forma de contato

Se você não puder usar o GitHub, escreva para [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Para problemas de segurança, consulte a [política de segurança](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

O Mosaik é um app independente e não tem nenhum vínculo com o Plex nem com o projeto Jellyfin. Para problemas com seu servidor ou sua conta, consulte o [suporte do Plex](https://support.plex.tv/) ou a [página de ajuda do Jellyfin](https://jellyfin.org/contact/).
