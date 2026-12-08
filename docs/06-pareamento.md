# 06. Parear a TV com o PC e cadastrar os emuladores

Pré-requisitos:
- Sunshine instalado e rodando no PC ([02](02-sunshine-windows.md) ou [03](03-sunshine-linux.md)).
- Moonlight instalado no Apple TV / Fire TV Stick / TV ([05](05-moonlight-tv.md)).
- PC e TV na **mesma rede de casa**.

## 1. Parear

1. Abra o **Moonlight** na TV.
2. Se o PC aparecer na lista, selecione-o. Se não aparecer, use a opção de **adicionar PC manualmente (+)** e digite o `<IP_DO_PC>`.
3. O Moonlight mostra um **PIN de 4 dígitos** na TV.
4. No PC, abra o painel do Sunshine: `https://localhost:47990`
   - Entre com o usuário e a senha que o **irmão** criou.
5. No Sunshine, vá na aba **PIN**, digite o PIN que aparece na TV, dê um nome ao aparelho (ex.: "Apple TV da sala") e confirme.
6. O Moonlight mostra que o pareamento deu certo. Isso só precisa ser feito **uma vez por aparelho**.

> O PIN é temporário e vale só para esse pareamento. Mesmo assim, não é preciso repeti-lo em outros lugares.

## 2. Cadastrar os emuladores como "aplicativos" no Sunshine

No painel do Sunshine, aba **Applications**, adicione um aplicativo para cada emulador e mantenha o **Desktop**.

### Linux

| Nome no Sunshine | Comando (pacote Flatpak) | Comando (pacote da distribuição) |
|------------------|--------------------------|----------------------------------|
| RetroArch | `flatpak run org.libretro.RetroArch` | `retroarch` |
| PCSX2 | `flatpak run net.pcsx2.PCSX2` | `pcsx2-qt` |
| Dolphin | `flatpak run org.DolphinEmu.dolphin-emu` | `dolphin-emu` |
| Desktop | (entrada padrão, sem comando) | (entrada padrão) |

Para descobrir o comando certo de um pacote da distribuição:

```bash
command -v retroarch pcsx2-qt dolphin-emu
```

### Windows

Use o caminho completo do executável, entre aspas se tiver espaços. Exemplos comuns (confira no PC):

| Nome no Sunshine | Comando |
|------------------|---------|
| RetroArch | `"C:\RetroArch-Win64\retroarch.exe"` |
| PCSX2 | `"C:\Program Files\PCSX2\pcsx2-qt.exe"` |
| Dolphin | `"C:\Program Files\Dolphin\Dolphin.exe"` |
| Desktop | (entrada padrão) |

Para achar o executável (PowerShell):

```powershell
Get-ChildItem -Path "C:\Program Files","C:\Program Files (x86)","$env:LOCALAPPDATA\Programs" -Recurse -Include retroarch.exe,pcsx2-qt.exe,Dolphin.exe -ErrorAction SilentlyContinue | Select-Object FullName
```

Dica: o Sunshine executa o comando no PC quando o app é escolhido no Moonlight. Se o app não abrir, teste o mesmo comando num terminal do PC.

## 3. Testar

1. No Moonlight da TV, selecione o PC.
2. Escolha **RetroArch** (ou **Desktop**).
3. A tela do PC deve aparecer na TV.
4. Pegue o controle pareado com a TV e navegue pelo RetroArch.
5. Abra um jogo de uma lista (playlist) e jogue.

## 4. Qualidade da imagem

Comece com **1080p, 60 FPS, 20 Mbps, codec HEVC (ou Auto)**. Se a rede aguentar e quiser 4K, veja a tabela do [05](05-moonlight-tv.md). Jogos retrô quase nunca precisam de mais que 1080p.

## 5. Próximo passo

Ajustar o controle: [07-controle.md](07-controle.md).
