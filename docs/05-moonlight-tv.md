# 05. Moonlight na TV

O Moonlight é o aplicativo que **recebe** a transmissão do Sunshine e mostra na TV. Ele é gratuito.

**Caminho principal deste guia: Apple TV.** Alternativas: Fire TV Stick e Samsung Tizen. Outras TVs ficam no final.

| Aparelho | Onde pegar o Moonlight | Dificuldade |
|----------|------------------------|-------------|
| **Apple TV** (tvOS) | App Store do Apple TV | Fácil (app oficial) |
| Fire TV Stick (Fire OS) | Amazon Appstore | Fácil (app oficial) |
| Samsung Tizen | Fora da loja (sideload via modo desenvolvedor) | Trabalhosa |
| LG webOS, Android TV/Google TV, TV box | Ver "Outras TVs" | Varia |

Site oficial com todos os clientes: https://moonlight-stream.org/

---

## Caminho principal: Apple TV

O Moonlight para Apple TV é **oficial** e está na App Store do próprio Apple TV. Não precisa de modo desenvolvedor nem de instalar nada por fora.

### 1. Rede do Apple TV

- **Apple TV 4K com porta Ethernet:** ligue um cabo de rede do roteador até o Apple TV. É a opção mais estável.
  - Atenção: no Apple TV 4K de 3ª geração (2022), só o modelo de **128 GB** tem Ethernet; o de 64 GB é só Wi-Fi. Confira atrás do aparelho se há a porta de rede.
- **Sem porta Ethernet:** use Wi-Fi **5 GHz**, de preferência com o roteador no mesmo ambiente.

### 2. Instalar o Moonlight

1. No Apple TV, abra a **App Store**.
2. Busque **"Moonlight Game Streaming"**.
3. Confirme que o desenvolvedor é do projeto Moonlight (Moonlight Game Streaming Project) e não um app de IPTV com nome parecido.
4. Instale e abra.

Página do app: https://apps.apple.com/app/moonlight-game-streaming/id1000551566

### 3. Configurar o Moonlight no Apple TV

As configurações do Moonlight no Apple TV ficam no app **Ajustes** do próprio Apple TV, rolando até o fim, na seção do app **Moonlight**.

| Configuração | Recomendação |
|--------------|--------------|
| Stream Resolution | **1080p** para começar (e para jogos retrô, que são 1080p ou menos). **4K** só se o PC e o Apple TV estiverem no cabo e a rede for estável |
| Frame Rate | **60 FPS** |
| Bitrate | **20 Mbps** em 1080p60; **50–80 Mbps** em 4K60 no cabo |
| Preferred Codec | **Auto** ou **HEVC**. O Apple TV decodifica HEVC por hardware; HEVC dá mais qualidade por Mbps |
| Play Audio on Host PC | **Desligado** (o som sai na TV) |
| Automatic Game Controller Detection | **Ligado** |
| Statistics Overlay | Ligue só enquanto ajusta (mostra perda de quadros e latência) |
| Request HDR Video | Desligado para jogos retrô |

Jogos retrô têm pouca resolução original, então **1080p60 com HEVC** já fica ótimo e exige menos da rede.

### 4. Parear o controle com o Apple TV

Controles compatíveis com o Apple TV: **Xbox Wireless Controller** (modelos com Bluetooth), **Xbox Elite Series 2**, **PlayStation DualShock 4**, **PlayStation DualSense** e controles MFi.

1. No Apple TV: **Ajustes > Controles Remotos e Dispositivos > Bluetooth**.
2. Coloque o controle em **modo de pareamento**:
   - **Xbox (com Bluetooth):** segure o botão de pareamento na parte de cima do controle até o botão Xbox piscar rápido.
   - **DualShock 4 (PS4):** segure **SHARE + botão PS** até a barra de luz piscar.
   - **DualSense (PS5):** segure **Create (o botão pequeno à esquerda do touchpad) + botão PS** até a barra de luz piscar.
3. Quando o controle aparecer na lista do Apple TV, selecione-o.

O Moonlight envia os comandos desse controle para o PC, onde o Sunshine cria um controle virtual (ver [07-controle.md](07-controle.md)).

### 5. Próximo passo

Parear o Apple TV com o PC: [06-pareamento.md](06-pareamento.md).

Para **sair da transmissão**, dê dois cliques no botão Menu/Voltar do controle remoto do Apple TV.

---

## Alternativa 1: Amazon Fire TV Stick

### 1. Verificar o sistema do Fire TV Stick

**Importante:** os modelos mais novos **Fire TV Stick 4K Select (2025)** e **Fire TV Stick HD (2026)** usam o **Vega OS**, que não roda apps Android. Neles **não há Moonlight oficial** na loja. Os modelos com **Fire OS** (por exemplo, Fire TV Stick 4K, 4K Max, 4K Plus e Fire TV Cube) têm o Moonlight na Amazon Appstore.

Para ver o modelo: *Configurações > My Fire TV > Sobre*.

Se o aparelho for Vega OS, a recomendação é usar o **Apple TV** ou outro aparelho com Moonlight (Android TV box, por exemplo).

### 2. Instalar pela Amazon Appstore (Fire OS)

1. Na tela inicial do Fire TV, vá em **Localizar (Find) > Pesquisar**.
2. Busque **"Moonlight Game Streaming"**.
3. Escolha o app do desenvolvedor **Cameron Gutman** (projeto Moonlight). Cuidado com apps de IPTV chamados "Moonlight Pro/Platinum": **não são** o Moonlight.
4. Selecione **Obter / Baixar**.

Página do app: https://www.amazon.com/Cameron-Gutman-Moonlight-Game-Streaming/dp/B00JK4MFN2

### 3. Se não aparecer na loja (sideload, só Fire OS)

1. Instale o app **Downloader** (desenvolvedor AFTVnews) pela Amazon Appstore.
2. **Peça OK ao irmão** antes de liberar instalação de fontes desconhecidas: *Configurações > My Fire TV > Opções do desenvolvedor > Instalar apps desconhecidos > Downloader = Ativado*. (Se não aparecer "Opções do desenvolvedor", vá em *Sobre* e clique 7 vezes no nome do aparelho.)
3. Baixe o APK **oficial** do Moonlight para Android nas releases do GitHub: https://github.com/moonlight-stream/moonlight-android/releases
4. No Downloader, informe o endereço da release oficial, baixe e instale o APK.

### 4. Rede e controle no Fire TV Stick

- Prefira **Wi-Fi 5 GHz**. Alguns modelos aceitam adaptador Ethernet USB.
- Pareie o controle Bluetooth em *Configurações > Controles e dispositivos Bluetooth > Outros dispositivos Bluetooth > Adicionar dispositivos Bluetooth*.

---

## Alternativa 2: Samsung (Tizen)

O Moonlight **não está na loja de apps da Samsung**. Existe uma versão da comunidade, o **Moonlight Tizen** (https://github.com/brightcraft/moonlight-tizen), para TVs Samsung com **Tizen 5.5 ou mais novo** (em geral, modelos de 2020 em diante). Ela precisa ser instalada por fora da loja (**sideload**), com o **modo desenvolvedor** da TV.

**Se der trabalho, recomende usar o Apple TV** (ou um Fire TV Stick com Fire OS): é bem mais simples.

### Instalar com o Apps2Samsung (jeito mais simples de fazer sideload)

Apps2Samsung: https://github.com/Apps2Samsung/Apps2Samsung (Windows, Linux, macOS, Android e iPhone). Ele encontra a TV, cria o certificado de assinatura e instala, sem precisar do Tizen Studio.

1. **Ativar o modo desenvolvedor na TV** (peça OK ao irmão):
   1. Aperte **Home** no controle e abra **Apps** (em Tizen 10, entre em **App Settings**).
   2. Digite **1 2 3 4 5** (no controle sem números, use o botão **123** para abrir o teclado numérico).
   3. Ligue **Developer Mode**.
   4. Em **Host PC IP**, coloque o IP do computador/celular que vai rodar o Apps2Samsung.
   5. **Reinicie a TV por completo** (segure o botão de ligar até aparecer o logo, ou tire da tomada por 30 s).
2. Abra o Apps2Samsung no computador, na **mesma rede** da TV, e escolha a TV.
3. No catálogo, escolha **Moonlight-Tizen (BrightCraft)** e clique em **Install**.
4. Na primeira instalação, o Apps2Samsung pede login na **conta Samsung** do irmão para criar o certificado. Quem faz o login é ele.
5. Abra o Moonlight pela tela de **Apps** da TV.

Problemas comuns:
- **"Author certificate not match":** o app foi instalado antes com outro certificado. Remova o app da TV e instale de novo.
- **Erro de cadeia de certificado em TVs novas:** deixe o Apps2Samsung criar um certificado Samsung novo.

Depois de instalar, pareie o controle Bluetooth nas configurações da TV Samsung e siga para o [06-pareamento.md](06-pareamento.md).

---

## Outras TVs

- **LG (webOS):** o Moonlight TV (comunidade, https://github.com/mariotaku/moonlight-tv) é instalado pelo **Homebrew Channel**, que exige o app **Developer Mode** da LG. O modo desenvolvedor expira depois de um tempo e precisa ser renovado.
- **Android TV / Google TV / TV box Android:** Moonlight Game Streaming no **Google Play**. É simples.
- **Apple TV:** ver o caminho principal acima.
- **Qualquer TV com HDMI:** um **TV box Android/Google TV** barato resolve, instalando o Moonlight pelo Google Play.
