# 01. Detecção do ambiente

**Objetivo:** descobrir sozinho o que dá para descobrir e perguntar ao irmão só o que apenas ele sabe.

## 1. Perguntas para o irmão (só estas)

1. **TV:** "Qual a marca e o modelo da TV? Você vai usar um Apple TV ou um Fire TV Stick? Qual modelo?"
   - Modelo do Apple TV: *Ajustes > Geral > Sobre* (veja se é "Apple TV 4K" e se tem porta Ethernet).
   - Modelo do Fire TV Stick: *Configurações > My Fire TV > Sobre*.
2. **Controle:** "Qual controle você usa? Xbox, PlayStation, 8BitDo, genérico? Ele é Bluetooth ou com cabo/dongle USB?"
3. **Jogos:** "Onde estão os seus jogos? Em qual pasta ou HD?"

## 2. Detectar o sistema do PC

### Se o terminal for Linux (bash)

```bash
uname -a
cat /etc/os-release | grep -E '^(NAME|VERSION|ID)='
echo "Sessão gráfica: $XDG_SESSION_TYPE"
echo "Desktop: $XDG_CURRENT_DESKTOP"
```

- `XDG_SESSION_TYPE` = `x11` ou `wayland`: isso muda como o Sunshine captura a tela (ver [03-sunshine-linux.md](03-sunshine-linux.md)).
- Desktop `XFCE`, `MATE` e `LXQt` normalmente usam X11. GNOME e KDE recentes costumam usar Wayland.

### Se o terminal for Windows (PowerShell)

```powershell
Get-ComputerInfo | Select-Object OsName, OsVersion, OsArchitecture
```

### Placa de vídeo

Linux:

```bash
lspci -nnk | grep -iA3 -E 'vga|3d|display'
```

Windows (PowerShell):

```powershell
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
```

| Placa | Encoder que o Sunshine usa |
|-------|----------------------------|
| NVIDIA | NVENC (melhor opção) |
| AMD | AMF (Windows) / VA-API (Linux) |
| Intel | Quick Sync (Windows) / VA-API (Linux) |

### Processador e memória (para saber se aguenta PS2)

Linux:

```bash
lscpu | grep -E 'Model name|^CPU\(s\)'
free -h
```

Windows:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB,1)}}
```

PS2, GameCube e Wii pedem um processador razoável. Consoles até PS1/N64/GBA rodam quase em qualquer PC.

## 3. Detectar a rede

Linux:

```bash
ip -brief addr
nmcli -t -f ACTIVE,SSID,FREQ dev wifi 2>/dev/null | grep '^yes'   # Wi-Fi: mostra SSID e frequência (5 GHz ~ 5000+)
```

Windows:

```powershell
Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } | Select-Object InterfaceAlias, IPv4Address
netsh wlan show interfaces   # mostra SSID e banda (2.4 GHz / 5 GHz)
```

- Anote o **IP do PC** (`<IP_DO_PC>`) e a **sub-rede** (`<SUB-REDE_LOCAL>`, ex.: troque o último número do IP por `0/24`).
- Se o PC estiver em Wi-Fi **2.4 GHz**, recomende trocar para **5 GHz** ou usar **cabo**.

## 4. Detectar o tipo de TV

Use a resposta do irmão. Depois siga a seção correspondente em [05-moonlight-tv.md](05-moonlight-tv.md):

| Resposta | Caminho |
|----------|---------|
| "Apple TV" | **Caminho principal: Apple TV** |
| "Fire TV Stick" / "Amazon" | Alternativa: Fire TV Stick |
| "Samsung" (Tizen) | Alternativa: Samsung Tizen |
| LG, Android TV, Google TV, outra | Seção "Outras TVs" do doc 05 |

## 5. Resumo para registrar

Antes de seguir, registre (sem senhas):

```
Sistema: Windows 11 / Ubuntu 24.04 / ...
Sessão gráfica (Linux): X11 / Wayland
GPU: NVIDIA / AMD / Intel
CPU / RAM: ...
Rede do PC: cabo / 5 GHz / 2.4 GHz
IP do PC: <IP_DO_PC>
TV: Apple TV (modelo, tem Ethernet?) / Fire TV Stick (modelo) / Samsung Tizen / outra
Controle: ...
Pasta dos jogos: <ROMS>
```
