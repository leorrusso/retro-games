# 08. Solução de problemas

## A TV não encontra o PC

1. Confirme que o PC e a TV/Apple TV/Fire TV Stick estão na **mesma rede** (mesmo roteador, sem rede de visitantes).
2. Confirme que o Sunshine está rodando no PC:
   - Windows: `Get-Service -Name "*sunshine*"`
   - Linux: `systemctl --user status sunshine.service` ou `pgrep -a sunshine`
3. No Moonlight, adicione o PC manualmente com o `<IP_DO_PC>`.
4. Firewall: veja se há regra liberando o Sunshine **para a rede local** ([02](02-sunshine-windows.md) / [03](03-sunshine-linux.md)). Alterar firewall exige OK do irmão.
5. Roteadores com "isolamento de clientes" (AP isolation) impedem que aparelhos Wi-Fi se vejam. Desligar isso é mudança no roteador: só com OK do irmão.

## Tela preta na transmissão

1. O PC precisa ter uma **tela ativa**. Notebook com tampa fechada ou PC sem monitor: use **tela virtual** ou HDMI dummy plug ([02](02-sunshine-windows.md) / [03](03-sunshine-linux.md)).
2. No Sunshine, em **Configuration > Audio/Video**, confira qual tela está selecionada em **Output Name**.
3. Linux com **Wayland**: tente uma sessão **X11**.
4. Se o app do emulador abre numa tela diferente da transmitida, ajuste a tela no Sunshine ou mova a janela.
5. Tente transmitir o **Desktop** primeiro. Se o Desktop aparece e o emulador não, o problema é o comando do app no Sunshine.

## O emulador não abre pelo Moonlight

- Teste o comando cadastrado no Sunshine num terminal do PC.
- Flatpak: use `flatpak run <id>` e confirme que está instalado com `flatpak list | grep -iE 'retroarch|pcsx2|dolphin'`.
- Windows: use o caminho completo do `.exe` entre aspas.

## Travando / lag / imagem "pixelada"

1. **Rede:** PC no **cabo**; TV/Apple TV no cabo (se tiver porta) ou Wi-Fi **5 GHz**. Wi-Fi 2.4 GHz costuma dar lag.
2. **Bitrate:** diminua (ex.: de 20 para 10 Mbps) se houver travadas; aumente se a imagem estiver borrada e a rede estiver estável.
3. **Resolução:** mantenha **1080p60** para retrô.
4. **Codec:** use **HEVC** ou Auto.
5. Veja o **Statistics Overlay** do Moonlight: se mostrar quadros perdidos pela rede, o problema é a rede; se mostrar tempo de decodificação alto, é o aparelho da TV.
6. PC fraco: feche outros programas. PS2/GameCube pesam mais.

## Controle não é detectado

1. Confirme que o controle está pareado **com o aparelho da TV** (Apple TV: *Ajustes > Controles Remotos e Dispositivos > Bluetooth*).
2. No Moonlight, confira se **Automatic Game Controller Detection** está ligado.
3. Controle virtual no PC:
   - Linux: usuário no grupo `input`? `groups $USER`. Depois de adicionar, é preciso sair e entrar na sessão.
   - Windows: driver ViGEmBus instalado? Veja avisos na aba **Troubleshooting** do Sunshine.
4. Dentro do emulador, selecione o dispositivo de entrada correto (o controle virtual do Sunshine) e refaça o mapeamento ([07](07-controle.md)).
5. Botões trocados (A/B): no Moonlight há a opção **Swap A/B and X/Y Buttons**.

## Sem som / som no lugar errado

1. No Moonlight, **Play Audio on Host PC** deve estar **desligado**.
2. No PC, confira se a saída de áudio padrão é a que o Sunshine captura.
   - Linux: `pactl info | grep -i 'default sink'` (PipeWire/PulseAudio).
3. Na TV/Apple TV, confira o volume e a saída de áudio (TV, soundbar).
4. Apple TV: se não houver som em 5.1, volte **Audio Configuration** para **Stereo**.

## PCSX2 abre o assistente de primeira configuração

- Com o PCSX2 fechado, edite o `PCSX2.ini` e coloque em `[UI]`: `SetupWizardIncomplete = false` (ver [04](04-emuladores.md)).
- Se pedir BIOS, o irmão precisa colocar o BIOS que ele mesmo extraiu na pasta de BIOS do PCSX2.

## O PC desliga sozinho

1. **Temperatura:** monitore durante o jogo (ver [04](04-emuladores.md)). Acima de 90 °C por muito tempo pode causar desligamento, principalmente com PS2.
2. **Energia:** confira se o cabo de força está bem encaixado; cabo frouxo já causou desligamentos num caso real.
3. **Suspensão:** confira se o PC não está configurado para suspender quando ocioso.

## Sunshine não inicia depois de reiniciar (Linux)

1. Confira a entrada `~/.config/autostart/sunshine.desktop`.
2. Confira se o login automático da sessão gráfica está ativo.
3. Inicie manualmente uma vez para ver mensagens de erro: `sunshine` (ou `flatpak run dev.lizardbyte.app.Sunshine`).

## Moonlight sumiu da TV Samsung / LG

Apps instalados por modo desenvolvedor podem ser removidos quando o modo desenvolvedor é desligado ou expira. Reative o modo desenvolvedor e reinstale.
