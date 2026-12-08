# 04. Emuladores e organização dos jogos

| Emulador | Consoles | Linux (Flathub) | Windows (winget) |
|----------|----------|-----------------|------------------|
| RetroArch | NES, SNES, Mega Drive, GB/GBA, N64, PS1 etc. | `org.libretro.RetroArch` | `Libretro.RetroArch` |
| PCSX2 | PlayStation 2 | `net.pcsx2.PCSX2` | `PCSX2Team.PCSX2` |
| Dolphin | GameCube e Wii | `org.DolphinEmu.dolphin-emu` | `DolphinEmulator.Dolphin` |

> **ROMs e BIOS:** este guia **não** fornece e **não** indica onde baixar jogos ou BIOS. O irmão deve usar apenas cópias que ele mesmo extraiu dos seus cartuchos, discos ou consoles. Aqui só explicamos **onde colocar** os arquivos.

## 1. Organizar a pasta de jogos

Pergunte ao irmão onde estão os jogos dele (`<ROMS>`). Dentro dessa pasta, use uma subpasta por console:

```
<ROMS>/
├── nes/
├── snes/
├── megadrive/
├── n64/
├── gba/
├── psx/         (PlayStation 1; imagens .bin/.cue, .chd, .pbp)
├── ps2/         (PlayStation 2; .iso, .chd)
├── gamecube/    (.iso, .rvz, .gcm)
└── wii/         (.iso, .rvz, .wbfs)
```

Linux:

```bash
mkdir -p "<ROMS>"/{nes,snes,megadrive,n64,gba,psx,ps2,gamecube,wii}
```

Windows (PowerShell):

```powershell
"nes","snes","megadrive","n64","gba","psx","ps2","gamecube","wii" | ForEach-Object { New-Item -ItemType Directory -Force -Path (Join-Path "<ROMS>" $_) }
```

Se os jogos estiverem num HD externo, confirme que ele é montado automaticamente ao ligar o PC.

## 2. Instalar os emuladores

### Linux

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y flathub org.libretro.RetroArch net.pcsx2.PCSX2 org.DolphinEmu.dolphin-emu
```

Se os jogos estiverem fora da pasta pessoal (HD externo), libere o acesso do Flatpak a essa pasta:

```bash
flatpak override --user --filesystem="<ROMS>" org.libretro.RetroArch net.pcsx2.PCSX2 org.DolphinEmu.dolphin-emu
```

### Windows

```powershell
winget install --exact --id Libretro.RetroArch
winget install --exact --id PCSX2Team.PCSX2
winget install --exact --id DolphinEmulator.Dolphin
```

## 3. RetroArch (até PS1 / N64 / GBA)

1. Abra o RetroArch.
2. **Baixar núcleos (cores):** *Main Menu > Online Updater > Core Downloader*. Baixe os núcleos dos consoles que o irmão vai jogar, por exemplo:
   - NES: *Nintendo - NES / Famicom (Nestopia UE)*
   - SNES: *Nintendo - SNES / SFC (Snes9x - Current)*
   - Mega Drive: *Sega - Mega Drive / Genesis (Genesis Plus GX)*
   - GBA: *Nintendo - Game Boy Advance (mGBA)*
   - N64: *Nintendo - Nintendo 64 (Mupen64Plus-Next)*
   - PS1: *Sony - PlayStation (Beetle PSX HW)* ou *(SwanStation)*
3. **BIOS:** alguns núcleos (PS1, por exemplo) precisam de BIOS para funcionar bem. Se o irmão tiver o BIOS que ele mesmo extraiu, coloque na pasta de sistema do RetroArch:
   - Linux (Flatpak): `~/.var/app/org.libretro.RetroArch/config/retroarch/system/`
   - Windows: pasta `system` dentro da pasta de instalação do RetroArch
   - Confira o caminho em *Settings > Directory > System/BIOS*.
4. **Criar as listas de jogos (playlists):** *Main Menu > Import Content > Scan Directory* e escolha a pasta do console (ex.: `<ROMS>/snes`). Repita para cada console. Cada console aparece como uma lista no menu lateral.
5. **Tela cheia:** *Settings > Video > Fullscreen Mode > Start in Fullscreen Mode* = ligado.

## 4. PCSX2 (PlayStation 2)

Objetivo: abrir direto na lista de jogos, **em tela cheia**, sem o assistente de primeira configuração.

1. Abra o PCSX2 uma vez e feche, para ele criar o arquivo de configuração.
2. **BIOS do PS2:** se o irmão tiver o BIOS que ele mesmo extraiu do console dele, coloque na pasta de BIOS do PCSX2 (*Settings > BIOS > Open BIOS Folder*).
3. Configure pelo próprio programa:
   - *Settings > Interface*: idioma e **Start Fullscreen** ligado.
   - *Settings > Game List > Search Directories*: adicione `<ROMS>/ps2`.
   
   Ou edite o arquivo `PCSX2.ini` (com o PCSX2 fechado):
   - Linux (Flatpak): `~/.var/app/net.pcsx2.PCSX2/config/PCSX2/inis/PCSX2.ini`
   - Windows: `Documentos\PCSX2\inis\PCSX2.ini`

   ```ini
   [UI]
   SetupWizardIncomplete = false
   StartFullscreen = true

   [GameList]
   RecursivePaths = <ROMS>/ps2
   ```

4. Reabra o PCSX2 e confirme que ele mostra a lista de jogos do PS2 sem o assistente.

## 5. Dolphin (GameCube e Wii)

1. Abra o Dolphin.
2. Clique em **Config > Paths** (ou no botão de adicionar pasta) e adicione `<ROMS>/gamecube` e `<ROMS>/wii`.
3. Em **Graphics**, ative **Start in Fullscreen**.
4. Em **Controllers**, escolha o tipo de controle para cada porta (ver [07-controle.md](07-controle.md)).
5. GameCube/Wii não precisam de BIOS separado.

## 6. Temperatura e desligamentos

Emulação de **PS2** (e GameCube/Wii em PCs fracos) exige muito do processador. Num caso real, um PC fraco passou cerca de 100 minutos acima de 90 °C jogando PS2 e **desligou sozinho**. Em outro momento, um **cabo de força frouxo** também causou desligamentos.

Monitore a temperatura:

Linux:

```bash
sudo apt install -y lm-sensors 2>/dev/null; sensors 2>/dev/null || \
  for z in /sys/class/thermal/thermal_zone*; do echo "$z: $(( $(cat $z/temp) / 1000 )) °C"; done
```

Para acompanhar durante o jogo (a cada 5 s):

```bash
watch -n 5 sensors
```

Windows (PowerShell como administrador; leitura pode não estar disponível em todos os PCs):

```powershell
Get-CimInstance -Namespace root/wmi -ClassName MSAcpi_ThermalZoneTemperature |
  Select-Object InstanceName, @{n='Temp_C';e={[math]::Round(($_.CurrentTemperature/10)-273.15,1)}}
```

| Temperatura do processador | O que fazer |
|----------------------------|-------------|
| Até ~80 °C | Normal em jogo |
| 80–90 °C | Atenção: limpe a poeira e melhore a ventilação |
| Acima de 90 °C | Pare de jogar PS2 nesse PC até resolver a refrigeração (troca de pasta térmica, cooler, limpeza) |

Também confira se o cabo de força está bem encaixado.

## 7. Próximo passo

Instale o Moonlight na TV: [05-moonlight-tv.md](05-moonlight-tv.md).
