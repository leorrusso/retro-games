# Retro Games: emuladores no PC transmitidos para a TV

Guia passo a passo para instalar **emuladores de jogos retrô** num computador e jogar na **televisão**, transmitindo a imagem pela rede com:

- **Sunshine**: roda no PC e envia a imagem e o som (servidor de transmissão).
- **Moonlight**: roda na TV (ou no Apple TV / Fire TV Stick) e recebe a transmissão, mandando os comandos do controle de volta para o PC.

> **Para o Grok Bot que vai executar:** comece pelo [AGENT.md](AGENT.md).

## Como funciona

```
[PC com os emuladores + Sunshine] ── rede de casa ──> [Apple TV / TV com Moonlight] ──> controle Bluetooth
```

Os jogos rodam no PC. A TV só mostra a imagem e manda os botões do controle.

## Emuladores usados

| Emulador | Consoles |
|----------|----------|
| **RetroArch** | NES, SNES, Mega Drive, Game Boy / GBA, Nintendo 64, PlayStation 1 e outros clássicos |
| **PCSX2** | PlayStation 2 |
| **Dolphin** | GameCube e Wii |

## Início rápido (checklist)

- [ ] **1. Detectar o ambiente:** sistema do PC, placa de vídeo, TV, controle → [docs/01-deteccao.md](docs/01-deteccao.md)
- [ ] **2. Instalar o Sunshine no PC:**
  - Windows → [docs/02-sunshine-windows.md](docs/02-sunshine-windows.md)
  - Linux → [docs/03-sunshine-linux.md](docs/03-sunshine-linux.md)
- [ ] **3. Instalar os emuladores e organizar os jogos** → [docs/04-emuladores.md](docs/04-emuladores.md)
- [ ] **4. Instalar o Moonlight no Apple TV** (principal) ou na alternativa (Fire TV Stick, Samsung Tizen) → [docs/05-moonlight-tv.md](docs/05-moonlight-tv.md)
- [ ] **5. Parear a TV com o PC e cadastrar os emuladores** → [docs/06-pareamento.md](docs/06-pareamento.md)
- [ ] **6. Configurar o controle** → [docs/07-controle.md](docs/07-controle.md)
- [ ] **7. Se algo falhar** → [docs/08-solucao-de-problemas.md](docs/08-solucao-de-problemas.md)

## Regras importantes

- **Jogos e BIOS:** use apenas jogos e BIOS que você mesmo extraiu dos seus cartuchos, discos ou consoles. Este guia **não** ensina a baixar ROMs ou BIOS; ele só diz **em qual pasta** colocar.
- **Mudanças no sistema:** firewall, energia/suspensão, serviços e drivers só devem ser alterados com o OK do dono do computador.
- **Rede:** o ideal é ligar o PC ao roteador por cabo. O Apple TV / a TV pode usar cabo (se tiver porta) ou Wi-Fi **5 GHz**.

## Fontes oficiais

- Sunshine (LizardByte): https://github.com/LizardByte/Sunshine e https://docs.lizardbyte.dev/projects/sunshine/
- Moonlight: https://moonlight-stream.org/
- RetroArch: https://www.retroarch.com/
- PCSX2: https://pcsx2.net/
- Dolphin: https://dolphin-emu.org/
