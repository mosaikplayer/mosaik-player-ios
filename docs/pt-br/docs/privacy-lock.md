---
title: Privacidade e bloqueio do app
description: Como bloquear um perfil e o que o Mosaik armazena no iPhone.
---

## Bloquear um perfil {#lock-a-profile}

Em **Ajustes › Privacidade**, você pode bloquear cada perfil. Estas três opções vêm desativadas.

| Ajuste | O que faz |
| --- | --- |
| Face ID ou Touch ID | Desbloqueia o perfil com o sensor do iPhone. |
| Código | Desbloqueia o perfil com um código de 4 ou 6 dígitos. |
| Desfocar app em segundo plano | Oculta o conteúdo do app no seletor de apps. |

- Se você ativar o Face ID ou o Touch ID e também um código, o Mosaik pede os dois, um depois do outro.
- O bloqueio volta quando você sai do app.
- Depois de cinco códigos incorretos, o Mosaik faz você esperar antes da próxima tentativa, de 30 segundos a 15 minutos.

Não é possível redefinir um código esquecido.
{: .note .warning}

Sem o código, você não consegue mais abrir o perfil:

- **Se você conseguir abrir outro perfil:** toque em **Ajustes › Gerenciar perfis › Adicionar perfil** e configure um novo perfil para o mesmo usuário. Seus outros perfis são mantidos. **Apagar perfis deste dispositivo**, no mesmo lugar, remove também o perfil bloqueado.
- **Se o Mosaik abrir com o perfil bloqueado:** apague o app e instale-o novamente.

Apagar todos os perfis ou o app remove do iPhone todos os perfis e os downloads deles. Seu servidor e as bibliotecas dele não são afetados.

## O que fica no iPhone {#what-stays-on-the-iphone}

- **Dados de login:** os dados de login de cada perfil ficam armazenados nas Chaves do iOS (Keychain), somente neste dispositivo. Eles não são sincronizados com outros dispositivos.
- **Código:** o Mosaik armazena um valor de verificação protegido, não o código em si.
- **Dados das bibliotecas, downloads e ajustes:** ficam armazenados no iPhone, separados por perfil. Veja [Sincronização e armazenamento](/pt-br/docs/sync/).

Apagar um perfil remove tudo isso do iPhone. Se você apagar só o app, o iOS pode manter os dados de login nas Chaves. O Mosaik não volta a usá-los.

## O que sai do iPhone {#what-leaves-the-iphone}

O Mosaik se conecta ao Plex e aos servidores Plex que você escolher ou, em um perfil do Jellyfin, somente ao endereço do seu servidor Jellyfin. No Plex, alguns trailers e imagens são carregados de outros servidores indicados pelo Plex. Quando você abre uma foto com localização, o Mosaik envia a localização aproximada ao Mapas da Apple para mostrar o nome do lugar, e as informações da foto mostram um mapa da região. Para desativar as duas coisas, use **Lugares e mapas das fotos** em **Ajustes › Privacidade**.

O Mosaik não tem ferramentas de análise nem publicidade e não usa nenhum servidor do desenvolvedor. A [política de privacidade](/pt-br/privacy/) traz mais informações sobre seus dados.

As conexões que o Mosaik encontra automaticamente são criptografadas. Uma conexão sem criptografia só é usada quando você digita um endereço desse tipo, durante a configuração ou em **Ajustes › Informações do servidor**, e confirma.
