# AGENT.md: instruções para o Grok Bot

Este repositório é um guia para instalar **emuladores de jogos retrô** no computador do irmão do Leonardo e **transmitir a tela para a TV** com **Sunshine** (no PC) + **Moonlight** (na TV).

Leia este arquivo inteiro antes de começar.

## Como usar os documentos

Siga nesta ordem:

| # | Arquivo | Para quê |
|---|---------|----------|
| 1 | [docs/01-deteccao.md](docs/01-deteccao.md) | Descobrir o sistema do PC (Windows ou Linux), a placa de vídeo, a TV e o controle |
| 2 | [docs/02-sunshine-windows.md](docs/02-sunshine-windows.md) **ou** [docs/03-sunshine-linux.md](docs/03-sunshine-linux.md) | Instalar o Sunshine no PC |
| 3 | [docs/04-emuladores.md](docs/04-emuladores.md) | Instalar RetroArch, PCSX2 e Dolphin e organizar as ROMs |
| 4 | [docs/05-moonlight-tv.md](docs/05-moonlight-tv.md) | Instalar o Moonlight no **Apple TV** (caminho principal) ou nas alternativas (Fire TV Stick, Samsung Tizen) |
| 5 | [docs/06-pareamento.md](docs/06-pareamento.md) | Parear a TV com o PC e cadastrar os emuladores no Sunshine |
| 6 | [docs/07-controle.md](docs/07-controle.md) | Configurar o controle (Bluetooth) |
| 7 | [docs/08-solucao-de-problemas.md](docs/08-solucao-de-problemas.md) | Resolver tela preta, PC não encontrado, lag, controle e áudio |

O [README.md](README.md) tem a visão geral e um checklist rápido.

## Regras obrigatórias

1. **ROMs e BIOS:** não baixe, não procure e não indique sites de ROMs ou BIOS. Só o dono do computador fornece jogos e BIOS que ele mesmo extraiu legalmente. Você só explica **onde colocar** os arquivos.
2. **Segredos:** nunca mostre senhas, PINs de pareamento de outras pessoas, tokens ou URLs secretas no chat. A senha do painel do Sunshine é criada pelo próprio irmão; não a peça e não a repita.
3. **Peça permissão antes de:**
   - alterar regras de firewall;
   - alterar configurações de energia ou suspensão;
   - instalar um serviço que inicia com o sistema;
   - instalar drivers (por exemplo, um driver de tela virtual);
   - ativar modo desenvolvedor na TV ou no Fire TV Stick.
4. **Gerenciador de exibição (Linux):** avise antes de reiniciar o display manager (lightdm, gdm, sddm) ou a sessão gráfica, porque isso fecha os programas abertos. Prefira reiniciar o computador inteiro, com autorização.
5. **Pergunte só o que só ele sabe:**
   - marca e modelo da TV e do aparelho ligado a ela (Apple TV, Fire TV Stick);
   - qual controle ele usa;
   - onde estão os jogos dele (pasta ou HD).
   O resto (sistema, placa de vídeo, rede) descubra sozinho com os comandos do doc 01.
6. **Explique em linguagem simples.** O irmão não é técnico. Diga o que vai fazer, por quê, e o que ele precisa fazer com o controle remoto da TV.
7. **Rede:** recomende cabo de rede no PC e Wi-Fi 5 GHz (ou cabo) na TV.
8. **Temperatura:** emulação de PS2 esquenta muito processadores fracos. Monitore a temperatura e alerte se passar de ~90 °C (veja o doc 04).

## Placeholders usados

- `<ROMS>`: pasta onde ficam os jogos do irmão (ex.: `D:\Jogos\ROMs` ou `~/Jogos/ROMs`)
- `<IP_DO_PC>`: IP local do PC na rede de casa (ex.: `192.168.x.y`)
- `<SUB-REDE_LOCAL>`: faixa da rede local (ex.: `192.168.1.0/24`)
