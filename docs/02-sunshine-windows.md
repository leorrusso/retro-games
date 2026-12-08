# 02. Sunshine no Windows

**Antes de começar:** o Sunshine instala um **serviço** que inicia com o Windows e pode criar regras de **firewall**. **Peça autorização ao irmão** antes de instalar.

Fonte oficial: https://github.com/LizardByte/Sunshine/releases

## 1. Instalar

No PowerShell ou Terminal do Windows:

```powershell
winget install --id LizardByte.Sunshine --exact
```

Ou baixe o instalador **MSI** (`Sunshine-Windows-AMD64-installer.msi`) na página de releases do GitHub.

- Prefira o instalador **MSI**: ele já configura o Sunshine como serviço automático.
- Se o instalador perguntar sobre componentes, leia antes de marcar. Não é preciso instalar extras.

Confira se o serviço existe e está rodando:

```powershell
Get-Service -Name "*sunshine*" | Select-Object Name, Status, StartType
```

Para iniciar automaticamente com o Windows (pedir OK antes):

```powershell
Set-Service -Name SunshineService -StartupType Automatic
Start-Service -Name SunshineService
```

## 2. Criar o usuário do painel

1. Abra no navegador do PC: `https://localhost:47990`
2. O navegador vai avisar que o certificado não é confiável. É normal (certificado próprio); prossiga.
3. Na primeira vez, o Sunshine pede para **criar um usuário e uma senha de administrador**. Quem cria é o **irmão**. Não peça, não anote e não repita a senha no chat.

## 3. Firewall (pedir OK antes)

A TV precisa conseguir falar com o Sunshine. Se o Windows perguntar "permitir acesso" ao abrir o Sunshine, permita na **rede privada**.

Para limitar o acesso **somente à rede local** (mais seguro), em PowerShell **como administrador**:

```powershell
# Ver as regras atuais do Sunshine
Get-NetFirewallRule -DisplayName "*Sunshine*" | Select-Object DisplayName, Enabled, Direction

# Restringir a origem à rede local (troque <SUB-REDE_LOCAL>, ex.: 192.168.1.0/24)
Get-NetFirewallRule -DisplayName "*Sunshine*" | Set-NetFirewallRule -RemoteAddress "<SUB-REDE_LOCAL>"
```

Se não existir nenhuma regra do Sunshine:

```powershell
New-NetFirewallRule -DisplayName "Sunshine (rede local) TCP" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 47984,47989,47990,48010 -RemoteAddress "<SUB-REDE_LOCAL>"
New-NetFirewallRule -DisplayName "Sunshine (rede local) UDP" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 47998-48000 -RemoteAddress "<SUB-REDE_LOCAL>"
```

Nunca libere essas portas para "Qualquer" origem nem configure redirecionamento de portas no roteador.

## 4. Energia: não suspender (pedir OK antes)

Para o PC continuar transmitindo:

```powershell
powercfg /change standby-timeout-ac 0
```

**Notebook com a tampa fechada:** para continuar ligado ao fechar a tampa, **na tomada**:

```powershell
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setactive SCHEME_CURRENT
```

Mostre ao irmão o que muda ("na tomada, fechar a tampa não vai mais suspender") e só aplique com o OK dele.

## 5. Tela virtual (notebook sem monitor ou com a tampa fechada)

O Sunshine só transmite se houver uma tela ativa. Em notebook com a tampa fechada, o Windows desliga a tela e a transmissão fica preta. A solução é um **driver de tela virtual**.

Projeto usado: **Virtual Display Driver** (VirtualDrivers): https://github.com/VirtualDrivers/Virtual-Display-Driver

1. **Peça OK** (é instalação de driver).
2. Baixe a versão mais recente na página de releases do projeto (opção com o app *Virtual Driver Control*, x64).
3. No app, em **Dashboard > Display driver lifecycle**, clique em **Download & install** e aceite o pedido do Windows.
4. Defina **1** tela virtual e, em *Configurações do Windows > Sistema > Tela*, ajuste para **1920x1080**.
5. No painel do Sunshine: **Configuration > Audio/Video > Output Name** e escolha a tela virtual, se quiser que ele use sempre essa tela.

Alternativa sem driver: um "HDMI dummy plug" (adaptador HDMI falso, barato) ligado na saída HDMI.

## 6. Controle virtual

Para o controle da TV funcionar no PC como um controle de Xbox, o Sunshine precisa de um driver de controle virtual:

- **ViGEmBus**: gratuito, suporta controles Xbox 360 e DualShock 4 (suficiente para emuladores). O projeto não recebe mais atualizações, mas ainda funciona.
- **Virtual HID Driver** (LizardByte): mais completo, mas exige licença paga. **Não compre nada** sem o irmão decidir.

Se o painel do Sunshine mostrar aviso de driver de gamepad ausente, avise o irmão e instale o ViGEmBus só com o OK dele.

## 7. Próximo passo

Instale os emuladores: [04-emuladores.md](04-emuladores.md).
