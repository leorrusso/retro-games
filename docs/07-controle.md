# 07. Controle

## Onde parear o controle?

**Recomendado: parear o controle com o aparelho da TV** (Apple TV, Fire TV Stick ou a própria TV). Assim o controle fica perto de quem está jogando no sofá, e o Moonlight manda os botões pela rede para o PC, onde o Sunshine cria um **controle virtual**.

| Aparelho | Onde parear (Bluetooth) |
|----------|--------------------------|
| Apple TV | Ajustes > Controles Remotos e Dispositivos > Bluetooth |
| Fire TV Stick | Configurações > Controles e dispositivos Bluetooth > Outros dispositivos Bluetooth |
| Samsung | Configurações > Geral / Conexão > Gerenciador de Dispositivos Externos > Gerenciador de Dispositivos de Entrada > Lista de Dispositivos Bluetooth |

A outra opção é parear o controle **direto no PC** (por Bluetooth, cabo ou dongle USB). Funciona, mas o Bluetooth pode não alcançar bem se o PC estiver longe da sala.

## Modo de pareamento por controle

| Controle | Como colocar em pareamento |
|----------|----------------------------|
| Xbox (modelos com Bluetooth) | Segure o botão de pareamento na parte de cima, perto da porta USB, até o botão Xbox piscar rápido |
| DualShock 4 (PS4) | Segure **SHARE + PS** até a barra de luz piscar |
| DualSense (PS5) | Segure **Create + PS** até a barra de luz piscar |
| 8BitDo | Depende do modelo; veja o manual (geralmente segurar o botão de pareamento) |

## Controle virtual no PC

- **Linux:** o usuário do Sunshine precisa estar no grupo `input` (ver [03](03-sunshine-linux.md)).
- **Windows:** precisa de um driver de controle virtual (ViGEmBus, gratuito, ou Virtual HID Driver, pago). Instale só com OK do irmão (ver [02](02-sunshine-windows.md)).

## Configurar nos emuladores

Com a transmissão aberta e o controle ligado:

### RetroArch

1. *Main Menu > Settings > Input > RetroPad Binds > Port 1 Controls*.
2. Se os botões estiverem trocados, use *Save Controller Profile* depois de ajustar, ou escolha o perfil certo em *Port 1 Controls*.
3. Atalho útil no RetroArch: o botão **Menu/Guide** do controle (ou segurar Select + Start) abre o menu rápido.

### PCSX2

1. *Settings > Controllers*.
2. Em **Controller Port 1**, confirme que está em **DualShock 2**.
3. Use **Automatic Mapping** se os botões estiverem errados.

### Dolphin

1. *Controllers*.
2. Em **GameCube Controllers > Port 1**, escolha **Standard Controller** e clique em **Configure**.
3. Em **Device**, selecione o controle virtual criado pelo Sunshine e use o mapeamento padrão ou refaça botão por botão.

## Mais de um jogador

O Moonlight aceita vários controles ao mesmo tempo (até 4). Pareie todos no aparelho da TV e configure as portas 2, 3 e 4 nos emuladores.

## Teste rápido

1. Abra o **Desktop** no Moonlight.
2. Aperte botões e mexa no direcional. Se nada acontecer, veja [08-solucao-de-problemas.md](08-solucao-de-problemas.md).
3. Abra o RetroArch e navegue pelos menus com o direcional.
