---
title: Política de privacidade
---

Somente o [texto em alemão](/de/privacy/) é juridicamente vinculante. A versão em português é uma tradução.

Última atualização: 2 de janeiro de 2027

Esta política de privacidade se aplica ao app Mosaik para iOS, a este site e aos canais de contato com o desenvolvedor. O Mosaik reproduz a mídia do seu próprio Plex Media Server ou servidor Jellyfin.

## 1. Controlador

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Alemanha<br>
E-mail: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Nenhum encarregado da proteção de dados foi nomeado, porque a nomeação não é obrigatória.

## 2. Resumo

O Mosaik não tem funções de análise, rastreamento ou publicidade nem usa nenhum servidor do desenvolvedor. O app não envia nenhum dado ao desenvolvedor. Ele se conecta ao Plex e aos servidores Plex que você escolhe, ou ao servidor Jellyfin cujo endereço você digita. Algumas imagens e alguns vídeos são carregados de outros servidores indicados pelo Plex ou pelo seu servidor Plex. Quando você abre uma foto que contém o lugar onde foi tirada, o app pede à Apple o nome do lugar e um mapa; você pode desativar isso (seção 4). Quando o seu iPhone está conectado ao iCloud, o app lê a lista de perfis que o Mosaik salvou no seu iCloud; se você ativar a sincronização com o iCloud em um perfil, esse perfil e os ajustes dele são salvos no seu próprio iCloud (seção 4). Este site não usa cookies e não carrega conteúdo de terceiros. Ele só salva um valor no seu navegador quando você alterna entre a aparência clara e a escura ou escolhe um idioma (seção 3).

O desenvolvedor só recebe dados pessoais se você escrever para ele, relatar um problema no GitHub ou testar o app pelo TestFlight (seções 5 a 7).

## 3. Este site

Este site é hospedado no GitHub Pages, um serviço da GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, EUA. Quando você abre uma página, o GitHub trata os dados tecnicamente necessários, em especial seu endereço IP, a data e a hora, a página acessada e informações sobre seu navegador. O GitHub declara que armazena o endereço IP por motivos de segurança.

A base legal é o artigo 6, parágrafo 1, alínea f), do Regulamento Geral sobre a Proteção de Dados da União Europeia (RGPD). O legítimo interesse consiste em disponibilizar as páginas de forma segura e confiável. O desenvolvedor não tem acesso a esses registros. A transferência de dados para os EUA se baseia na decisão de adequação da Comissão Europeia sobre a Estrutura de Privacidade de Dados UE-EUA, ou “EU-U.S. Data Privacy Framework” (artigo 45 do RGPD); o GitHub tem a certificação correspondente. Mais informações e prazos de armazenamento: [declaração de privacidade do GitHub](https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement).

### Aparência clara e escura

Se você não fizer nada, o site segue o ajuste do seu dispositivo e não salva nada. Se você escolher a aparência com o botão no cabeçalho, o site salva essa escolha no armazenamento local do seu navegador (`localStorage`), na chave `theme` com o valor `light` ou `dark`, para mantê-la nas páginas seguintes e em visitas futuras. O valor permanece no seu navegador. Ele não é transmitido ao GitHub nem ao desenvolvedor e não contém nenhum identificador.

Salvar esse valor é permitido sem consentimento, de acordo com o artigo 25, parágrafo 2, número 2, da lei alemã de proteção de dados em telecomunicações e serviços digitais (TDDDG), porque é estritamente necessário para oferecer a aparência que você solicitou expressamente. Para remover o valor, apague os dados deste site no seu navegador.

### Idioma do site

Se você não fizer nada, a página inicial abre no primeiro idioma dos ajustes do seu navegador em que o site está disponível ou, se não houver nenhum, em inglês. Se você vier de outra página deste site, a página inicial não troca de idioma; para isso, ela verifica de qual página você veio. O site avalia essas informações somente no seu navegador e não salva nada ao fazer isso. Se você escolher um idioma no menu “Idioma”, no cabeçalho ou no rodapé, o site salva essa escolha no armazenamento local do seu navegador (`localStorage`), na chave `language` com o valor `de`, `en`, `es`, `fr` ou `pt-BR`, para que a página inicial também abra nesse idioma em visitas futuras. O valor salvo permanece no seu navegador. Ele não é transmitido ao GitHub nem ao desenvolvedor e não contém nenhum identificador.

Salvar esse valor também é permitido sem consentimento, de acordo com o artigo 25, parágrafo 2, número 2, da TDDDG, porque é estritamente necessário para oferecer o idioma que você solicitou expressamente. Para remover o valor, apague os dados deste site no seu navegador.

## 4. O app

### Dados que o app envia

- **Login no Plex.** Para fazer o login, o app se conecta ao Plex (`plex.tv`, `clients.plex.tv`) e abre a página de login do Plex (`app.plex.tv`). O Plex recebe o que um app cliente do Plex costuma enviar: um identificador de cliente gerado aleatoriamente, o nome e a versão do app, o tipo de dispositivo (iPhone) e o sistema operacional (iOS). Você digita sua senha do Plex somente na página do Plex; o Mosaik nunca tem acesso a ela. O PIN de um usuário protegido do Plex Home é digitado no Mosaik; o app o envia ao Plex e não o salva.
- **Conexão com o Plex.** Depois do login, o app usa seu token de acesso do Plex para consultar no Plex os usuários e os servidores da sua conta. Mais tarde, ele volta a consultar as informações do seu usuário do Plex e dos servidores, por exemplo quando você abre o app ou troca de rede. O app também pergunta ao Plex qual é o seu endereço IP, para saber se você está na mesma rede que seu servidor.
- **Seus servidores Plex.** O app envia solicitações aos servidores Plex Media Server que você escolhe, para mostrar e sincronizar as bibliotecas, reproduzir e baixar mídia e salvar o progresso de reprodução, o status de assistido ou não assistido, as avaliações, os favoritos, as playlists, as coleções e a escolha da faixa de áudio e das legendas. A sincronização também é feita em segundo plano. Os servidores recebem seu token de acesso do Plex, o identificador de cliente, o nome e a versão do app, o tipo de dispositivo e a versão do iOS e, durante a reprodução, também dados técnicos, como o tempo de carregamento e o tipo de conexão de rede. Esses servidores são administrados por você ou pela pessoa que os compartilha com você. Se não for possível acessar um servidor diretamente, a conexão pode passar pelo serviço Relay do Plex.
- **Seu servidor Jellyfin.** Se você criar um perfil para um servidor Jellyfin, o app se conecta somente ao endereço que você digita; o Plex não participa. Para fazer o login, ele envia seu nome de usuário e sua senha a esse servidor e não salva a senha. Com a conexão rápida (Quick Connect), ele envia, em vez da senha, um identificador ligado ao código mostrado. O servidor também recebe o nome e a versão do app, o tipo de dispositivo (“iPhone”), informações sobre a versão do iOS, um identificador aleatório para cada perfil e, depois do login, o token de acesso que ele mesmo emitiu. O app envia solicitações a ele para mostrar e sincronizar as bibliotecas, também em segundo plano, e para reproduzir e baixar mídia. Durante a reprodução, informa ao servidor quais formatos de vídeo seu dispositivo reproduz, o que está sendo reproduzido, em que posição, se a reprodução está pausada e qual faixa de áudio e quais legendas foram escolhidas. Quando você altera o status de assistido, os favoritos, as playlists ou as coleções, ele também envia essas alterações e os nomes que você dá. O servidor é administrado por você ou pela pessoa que dá acesso a você. Se o endereço dele não for criptografado (`http://`), outras pessoas nas redes por onde a conexão passa podem ler esses dados, inclusive a senha; o app pergunta antes de usar um endereço assim.
- **Imagens, trailers e extras do Plex.** O app carrega pôsteres, outras imagens e vídeos do seu servidor Plex. Alguns endereços fornecidos pelo servidor levam a outros servidores, por exemplo aos servidores de imagens do Plex ou ao provedor de um trailer; nesse caso, o app carrega essas imagens e esses vídeos de lá. O outro servidor fica sabendo o que é solicitado, mas não recebe seu token de acesso do Plex nem o identificador de cliente. Isso também vale para as fotos de perfil de usuários do Plex que não estão armazenadas no próprio Plex.
- **Nomes de lugares e mapas da Apple.** O app mostra o nome do lugar onde uma foto foi tirada. Para isso, ele envia ao serviço de mapas da Apple a localização salva na foto, arredondada para uma precisão de cerca de um quilômetro, assim que você abre a foto. Nada é enviado no caso de fotos que você não abre ou pelas quais só passa rapidamente. Quando você abre as informações da foto ou o mapa grande, o app carrega da Apple a parte do mapa em torno do lugar exato onde a foto foi tirada; com isso, a Apple fica sabendo qual área é mostrada. Você pode desativar os dois recursos em **Ajustes › Privacidade › Lugares e mapas das fotos**. O app não envia à Apple a foto em si, o nome do arquivo, seus dados de login do Plex ou do Jellyfin nem a localização do seu dispositivo.
- **Sincronização com o iCloud.** A sincronização com o iCloud é um ajuste de cada perfil, **Sincronizar este perfil com o iCloud**, em **Ajustes**. Ela fica desativada até você ativá-la; um perfil que você configura pelo iCloud começa com ela ativada. Quando o seu iPhone está conectado ao iCloud, o app lê a lista de perfis que o Mosaik salvou no seu iCloud para poder oferecê-los a você; ele não salva lá nenhum perfil nem nenhum ajuste antes de a sincronização com o iCloud estar ativada em um perfil. Enquanto a sincronização com o iCloud está ativada em um perfil, o app salva esse perfil e os ajustes dele no seu próprio iCloud, na Apple, para que apareçam nos seus outros dispositivos que usam a mesma Conta Apple. De cada perfil são salvos o nome, seu nome de usuário no servidor, os identificadores do usuário e do servidor, os identificadores das bibliotecas que o perfil mostra e, em um servidor Jellyfin, os endereços dele; esses dados são salvos criptografados no seu banco de dados privado do iCloud. Os ajustes são a aparência do app, a ordem das abas, as ordenações e os ajustes de reprodução, do desfoque do app em segundo plano, dos lugares das fotos, da sincronização da biblioteca com os limites de cache e dos downloads. Senhas, PINs, tokens de acesso, o bloqueio do app e endereços de servidores Plex nunca fazem parte disso; você entra uma vez em cada dispositivo. O desenvolvedor não tem acesso a esses dados. **Ajustes › Gerenciar perfis** mostra quais perfis deste dispositivo são sincronizados e quais perfis do seu iCloud não estão neste dispositivo. Se você desativar a sincronização com o iCloud em um perfil, o que já foi salvo continua no seu iCloud. Você apaga isso de lá com **Apagar todos os perfis do iCloud**, que apaga tudo o que o Mosaik guardou no seu iCloud e mantém os perfis nos seus dispositivos, com **Apagar deste dispositivo e do iCloud**, que o app oferece quando você apaga um perfil com a sincronização com o iCloud ativada ou escolhe **Apagar perfis deste dispositivo**, com **Apagar do iCloud** em um perfil que não está neste dispositivo, ou nos ajustes do iCloud do seu iPhone.

Esses dados circulam entre seu dispositivo e os serviços e servidores mencionados; o desenvolvedor não os recebe. Cada um desses serviços e servidores também recebe seu endereço IP. Quem os administra é responsável pelo tratamento posterior; no caso da Apple, a responsável no Espaço Econômico Europeu é a Apple Distribution International Limited, na Irlanda. O Plex e a Apple também podem tratar dados nos EUA. As declarações deles explicam com que base isso acontece e por quanto tempo os dados são armazenados: [política de privacidade do Plex](https://www.plex.tv/about/privacy-legal/) (em inglês), [Mapas da Apple e privacidade](https://www.apple.com/legal/privacy/data/pt-br/apple-maps/) e [política de privacidade da Apple](https://www.apple.com/legal/privacy/br/).

Na medida em que o desenvolvedor for responsável por essas transmissões, elas se baseiam no artigo 6, parágrafo 1, alínea b), do RGPD, porque os recursos que você usa as exigem. Para a transmissão à Apple, vale o artigo 6, parágrafo 1, alínea f), do RGPD; o legítimo interesse consiste em mostrar o lugar onde a foto aberta foi tirada.

### Dados no seu dispositivo

- Nas Chaves do iOS (Keychain): seus dados de login do Plex ou do Jellyfin (os tokens de acesso de cada perfil), o identificador de cliente aleatório, um identificador aleatório próprio para cada perfil do Jellyfin e, se você criar um, o código de bloqueio do app. O código é salvo somente de forma protegida.
- Os ajustes e os perfis, incluindo o nome do usuário do Plex ou do Jellyfin e o nome e os endereços do servidor.
- Os filmes, episódios e outros vídeos que você baixa, com legendas, imagens e informações sobre o título.
- O progresso de reprodução, a escolha da faixa de áudio e das legendas e as alterações no status de assistido ou não assistido que ainda não foram enviadas ao seu servidor.
- As letras de músicas e os caches de dados das bibliotecas, imagens e prévias de vídeo. Os dados das bibliotecas também incluem o status de assistido ou não assistido e as avaliações e, no caso das fotos, a data e a hora em que foram tiradas, os dados da câmera e o lugar.

O app salva e lê informações no seu dispositivo somente para oferecer os recursos que você usa (artigo 25, parágrafo 2, número 2, da TDDDG). O desenvolvedor não recebe esses dados. Se você fizer backup do iPhone, o backup contém os ajustes do app, incluindo o nome do usuário do Plex ou do Jellyfin e os endereços do servidor, mas nenhum vídeo baixado.

Você pode limpar os caches nos ajustes do app. Quando você apaga um perfil, o app remove do dispositivo os dados de login, os ajustes, os downloads e os caches desse perfil. Em um perfil com a sincronização com o iCloud ativada, você também pode remover deste dispositivo só o login dele e manter os dados dele (**Sair neste dispositivo**); caso contrário, não há uma função separada para sair da conta. No caso de um perfil do Jellyfin, o app também encerra a sessão no servidor, se conseguir se conectar a ele. Os cookies da página de login do Plex podem permanecer até você apagar o app.

Quando você apaga o app, o iOS remove os arquivos e os ajustes dele, mas alguns dados podem permanecer nas Chaves. Se você instalar o Mosaik novamente mais tarde, o app remove os dados de login antigos na primeira vez que for aberto. Para que seus dados de login desapareçam imediatamente do dispositivo, apague primeiro todos os perfis em **Ajustes › Gerenciar perfis** e depois o app; assim, resta no máximo o identificador de cliente aleatório. O acesso em si continua válido no Plex até você revogá-lo na sua conta do Plex. Em um servidor Jellyfin, ele termina quando você apaga o perfil; se não foi possível se conectar ao servidor nesse momento, o administrador dele pode remover o acesso em “Dispositivos”.

### Permissões

- O **Face ID** (Touch ID em alguns iPhones) desbloqueia um perfil se você ativar o bloqueio do app para ele. A verificação é feita pelo iOS; o app não recebe dados biométricos, somente o resultado.
- O **acesso à rede local** permite que o app se conecte diretamente a um servidor Plex ou Jellyfin na sua rede.

O app não acessa a localização do seu dispositivo, a câmera, o microfone nem as fotos do seu iPhone.

## 5. TestFlight

Se você testar o Mosaik pelo TestFlight da Apple, a Apple é responsável por esse serviço; valem os termos e a política de privacidade da Apple. A Apple disponibiliza ao desenvolvedor relatórios de falhas, informações de uso (por exemplo, instalações e sessões) e o feedback que você envia, incluindo capturas de tela e o nome ou o endereço de e-mail com que você aparece no TestFlight.

O desenvolvedor usa esses dados somente para encontrar e corrigir erros no app. A base legal é o artigo 6, parágrafo 1, alínea f), do RGPD; o legítimo interesse é um app sem erros. Os dados são usados somente pelo tempo necessário para isso.

## 6. Contato por e-mail

Se você escrever para [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), seu endereço e sua mensagem serão usados somente para responder à sua solicitação. A base legal é o artigo 6, parágrafo 1, alínea b), do RGPD, quando se trata do uso do app; nos demais casos, é o artigo 6, parágrafo 1, alínea f), do RGPD (interesse em responder às solicitações). As mensagens são apagadas quando a solicitação está resolvida, desde que não haja uma obrigação legal de conservá-las.

A caixa de e-mail é mantida pela Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Alemanha (mailbox.org), que trata os dados em nome do desenvolvedor, como operadora, de acordo com o artigo 28 do RGPD.

## 7. Relatos no GitHub

Os relatos de erros, o feedback e as perguntas são atendidos em um [repositório público do GitHub](https://github.com/mosaikplayer/mosaik-player-ios). O que você escreve lá é público. Para sua conta do GitHub e o tratamento feito pelo GitHub, vale a [declaração de privacidade do GitHub](https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement). O desenvolvedor lê e modera as mensagens e responde a elas; a base legal é o artigo 6, parágrafo 1, alínea f), do RGPD (interesse em atender aos relatos). Não publique lá tokens de acesso, endereços de servidores nem outros dados pessoais; essas informações são removidas assim que são notadas.

## 8. Seus direitos

Como titular dos dados, você tem, perante o controlador, o direito de acesso (artigo 15 do RGPD), de retificação (artigo 16), de exclusão (artigo 17), de limitação do tratamento (artigo 18) e de portabilidade dos dados (artigo 20). Para exercer esses direitos, escreva para o endereço indicado acima. Para dados que estão com o Plex, a Apple ou o GitHub, entre em contato com essas empresas; para dados em um servidor Plex ou Jellyfin que alguém compartilha com você, entre em contato com essa pessoa.

**Direito de oposição (artigo 21 do RGPD):** quando um tratamento se baseia no artigo 6, parágrafo 1, alínea f), do RGPD, você pode se opor a ele a qualquer momento, por motivos relacionados à sua situação particular. Para se opor à consulta de nomes de lugares e mapas na Apple, desative-a nos ajustes do app.

Você também tem o direito de apresentar uma reclamação a uma autoridade de proteção de dados (artigo 77 do RGPD), em especial no Estado-membro da União Europeia em que você reside. A autoridade competente para o controlador é o [comissário de proteção de dados e liberdade de informação do estado de Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/) (Landesbeauftragter für den Datenschutz und die Informationsfreiheit Baden-Württemberg, site em alemão).

## 9. Outras informações

- Você não tem a obrigação de fornecer dados pessoais. Sem o login no Plex ou em um servidor Jellyfin, porém, o app não pode reproduzir sua mídia.
- Não há tomada de decisão automatizada nem perfilamento (artigo 22 do RGPD).
- O Mosaik não se destina a crianças e não coleta conscientemente dados de crianças.

## 10. Alterações

As alterações são publicadas nesta página com uma nova data de atualização. As versões anteriores podem ser consultadas no [histórico da página](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/pt-br/privacy.md). As mais antigas, de quando todos os idiomas ficavam em uma única página, existem somente em outros idiomas e estão no [histórico daquela página](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
