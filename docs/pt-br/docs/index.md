---
title: Primeiros passos
description: Do que você precisa, como conectar o Mosaik ao Plex ou ao Jellyfin e como funcionam os perfis.
---

## Do que você precisa {#what-you-need}

- Um iPhone com iOS 26 ou posterior. O Mosaik só funciona no iPhone.
- Para o Plex: uma conta do Plex e um Plex Media Server que essa conta possa acessar.
- Para o Jellyfin: o endereço de um servidor Jellyfin, versão 12 ou posterior, e um usuário nele.
- No servidor, pelo menos uma biblioteca de filmes, séries, música, fotos ou vídeos.

O Mosaik é um app independente, não afiliado ao Plex nem ao projeto Jellyfin e não endossado por eles.

## Conectar ao Plex {#connect-to-plex}

1. Abra o Mosaik e toque em **Conectar ao Plex**.
2. Entre com sua conta na página do Plex que abre dentro do app. O Mosaik nunca vê sua senha do Plex.
3. Se sua conta tiver usuários do Plex Home, escolha um em **Escolher usuário**. Se o usuário for protegido, será preciso digitar o PIN de 4 dígitos dele.
4. Escolha um servidor em **Escolher servidor**.
5. Em **Escolher bibliotecas**, todas as bibliotecas já estão selecionadas. Desmarque as que você não quer e toque em **Continuar**.
6. Dê um nome ao perfil e salve-o.

## Conectar ao Jellyfin {#connect-to-jellyfin}

1. Abra o Mosaik e toque em **Conectar ao Jellyfin**.
2. Digite o endereço do seu servidor como no navegador. Se faltar o protocolo, `https://` será adicionado. Sem criptografia, digite `http://` e a porta, que geralmente é 8096.
3. Entre com seu nome de usuário e sua senha. O Mosaik envia a senha somente ao seu servidor e não a salva. Se o servidor permitir, você pode, em vez disso, tocar em **Usar conexão rápida** e digitar o código em um app ou navegador em que você já entrou no Jellyfin.
4. Em **Escolher bibliotecas**, todas as bibliotecas já estão selecionadas. Desmarque as que você não quer e toque em **Continuar**.
5. Dê um nome ao perfil e salve-o.

O Mosaik só usa um endereço sem criptografia se for um endereço IP ou um nome na sua rede doméstica, e só depois que você confirmar. Nesse caso, outras pessoas na rede podem ler sua senha e ver o que você reproduz.

## Depois da configuração {#after-setup}

Na primeira vez que o Mosaik acessa um servidor na sua rede doméstica, o iOS pede permissão para usar a rede local. Permita o acesso para que o Mosaik possa se conectar diretamente ao servidor.

Depois da configuração, o Mosaik começa a copiar os dados das bibliotecas para o iPhone. Enquanto essa primeira sincronização não termina, os filtros e a busca podem ficar incompletos. Veja [Sincronização e armazenamento](/pt-br/docs/sync/).

## Perfis {#profiles}

Um perfil é um usuário em um servidor, com as bibliotecas que você selecionou. Cada perfil tem seus próprios ajustes, login, caches, downloads, bloqueio do app e aparência. Você pode criar vários perfis, inclusive para o mesmo usuário e o mesmo servidor.

- **Trocar de perfil ou adicionar um:** toque na foto do perfil, no canto superior direito, e depois em **Trocar de perfil**. A janela que aparece tem o botão **Adicionar**.
- **Mudar o nome de um perfil ou as bibliotecas dele:** abra **Ajustes**. O cartão no topo tem **Alterar nome do perfil** e **Escolher bibliotecas**.
- **Apagar um perfil:** abra **Ajustes › Gerenciar perfis** e toque na lixeira ao lado do perfil. Isso remove do iPhone os dados de login, os ajustes, os dados em cache e os downloads do perfil. Nada muda no seu servidor.

Não é possível mudar o usuário nem o servidor de um perfil. Para outro usuário ou outro servidor, adicione um perfil.

O Mosaik não tem um botão para sair da conta. Para remover os dados de login do iPhone, apague o perfil.

## Verificar a conexão {#check-the-connection}

**Ajustes › Informações do servidor** mostra se o servidor está conectado e de que forma:

| Conexão | Significado |
| --- | --- |
| Rede local | Direta, na mesma rede do servidor. |
| Acesso remoto | Direta, pela internet. |
| Relay | Só no Plex: pelo serviço Relay do Plex. O Plex limita a largura de banda, por isso o vídeo pode travar ou falhar. |

Na mesma página:

- **Endereço personalizado**, no Plex: digite o endereço do servidor se o Mosaik não encontrar uma conexão direta automaticamente. O Mosaik testa esse endereço primeiro e só o mantém se o mesmo servidor responder.
- **Endereço**, no Jellyfin: altere-o quando seu servidor tiver um novo. O Mosaik só o mantém se o mesmo servidor responder.
- **Entrar novamente:** entre de novo com sua conta quando o servidor recusar o login do perfil. Todos os dados do perfil são mantidos.
- **Reconectar:** verifique a conexão de novo.
