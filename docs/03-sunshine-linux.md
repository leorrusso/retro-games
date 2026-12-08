# 03. Sunshine no Linux

Receita já testada: PC Linux com desktop **Xfce (X11)** transmitindo para a TV com Moonlight. O Sunshine inicia junto com a sessão gráfica.

Fonte oficial: https://docs.lizardbyte.dev/projects/sunshine/latest/md_docs_2getting__started.html

## 1. Escolher o pacote

A documentação do Sunshine recomenda o **pacote da distribuição** quando existir, porque o Flatpak não suporta captura KMS.

| Distribuição | Instalação |
|--------------|------------|
| Debian / Ubuntu / Linux Mint | pacote `.deb` da release do GitHub, ou repositório Cloudsmith |
| Fedora / openSUSE | pacote `.rpm` da release do GitHub |
| Qualquer uma com Flatpak | Flatpak do Flathub |
| Outras | AppImage da release do GitHub |

Releases: https://github.com/LizardByte/Sunshine/releases (prefira a versão **estável**, não as *pre-release*).

### Debian / Ubuntu (.deb da release)

```bash
# Baixe o arquivo sunshine_<versão>-1+<distro><versão>_<arquitetura>.deb da página de releases
sudo apt install ./sunshine_<versão>-1+<distro><versão>_amd64.deb
```

Ou pelo repositório estável da LizardByte:

```bash
curl -1sLf 'https://dl.cloudsmith.io/public/lizardbyte/stable/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt update
sudo apt install sunshine
```

### Flatpak (qualquer distribuição)

```bash
flatpak install --system flathub dev.lizardbyte.app.Sunshine
flatpak run --command=additional-install.sh dev.lizardbyte.app.Sunshine   # obrigatório: regras udev
```

## 2. Permissão para controle virtual

O Sunshine cria um controle virtual no PC para receber os botões do controle da TV. Isso usa `/dev/uinput`:

```bash
sudo usermod -aG input $USER
```

Depois é preciso **sair e entrar** na sessão (ou reiniciar) para valer. Avise o irmão antes.

## 3. Criar o usuário do painel

1. Inicie o Sunshine (pelo menu de aplicativos ou pelo terminal).
2. Abra no navegador do PC: `https://localhost:47990`
3. Ignore o aviso de certificado (é certificado próprio).
4. Na primeira vez, crie o **usuário e a senha de administrador**. Quem cria é o **irmão**; não peça e não repita a senha.

## 4. Iniciar automaticamente (pedir OK antes)

### Opção A: entrada de autostart da sessão (testada no Xfce)

Pacote da distribuição:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/sunshine.desktop <<'DESKTOP'
[Desktop Entry]
Type=Application
Name=Sunshine
Comment=Servidor de transmissão para o Moonlight
Exec=sunshine
X-GNOME-Autostart-enabled=true
DESKTOP
```

Se instalou pelo Flatpak, use `Exec=flatpak run dev.lizardbyte.app.Sunshine`.

### Opção B: serviço systemd do usuário (pacotes .deb/.rpm)

```bash
systemctl --user --now enable app-dev.lizardbyte.app.Sunshine
systemctl --user status sunshine.service
```

**Observação:** se depois de reiniciar o Sunshine não subir, confira se a sessão gráfica faz login automático e se a entrada de autostart existe. Isso já aconteceu numa instalação real.

## 5. Firewall (pedir OK antes)

Descubra qual firewall está ativo:

```bash
sudo ufw status 2>/dev/null
sudo firewall-cmd --state 2>/dev/null
```

Liberar **somente para a rede local**:

```bash
# ufw (Ubuntu/Debian)
sudo ufw allow from <SUB-REDE_LOCAL> to any port 47984,47989,47990,48010 proto tcp
sudo ufw allow from <SUB-REDE_LOCAL> to any port 47998:48000 proto udp

# firewalld (Fedora)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUB-REDE_LOCAL>" port port="47984" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUB-REDE_LOCAL>" port port="47989" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUB-REDE_LOCAL>" port port="47990" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUB-REDE_LOCAL>" port port="48010" protocol="tcp" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUB-REDE_LOCAL>" port port="47998-48000" protocol="udp" accept'
sudo firewall-cmd --reload
```

Se nenhum firewall estiver ativo, não precisa fazer nada.

## 6. Energia e bloqueio de tela (pedir OK antes)

O PC não pode suspender nem bloquear a tela enquanto transmite.

```bash
# Não suspender quando ocioso (sistema)
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target

# Xfce: desligar proteção de tela e DPMS
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/dpms-enabled -s false
xfconf-query -c xfce4-screensaver -p /saver/enabled -s false 2>/dev/null
```

Para desfazer a máscara de suspensão: `sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target`.

## 7. PC sem monitor (headless)

Sem monitor ligado, pode não existir tela para capturar. Opções:

1. **HDMI dummy plug** (adaptador HDMI falso): o sistema acha que há um monitor 1080p. É a opção mais simples.
2. **Tela virtual no X11 (driver modesetting da AMD/Intel):** crie a configuração abaixo. **Peça OK** e **avise que o X precisa reiniciar** (reiniciar o computador é o mais seguro):

```bash
sudo mkdir -p /etc/X11/xorg.conf.d
sudo tee /etc/X11/xorg.conf.d/10-virtual-display.conf > /dev/null <<'CONF'
Section "Device"
    Identifier "VirtualGPU"
    Driver "modesetting"
    Option "VirtualHeads" "1"
EndSection
CONF
```

Depois, para forçar 1920x1080 na saída virtual (ex.: `HDMI-1`), crie um autostart:

```bash
xrandr   # veja o nome da saída virtual
cat > ~/.config/autostart/resolucao-1080p.desktop <<'DESKTOP'
[Desktop Entry]
Type=Application
Name=Resolucao 1080p
Exec=xrandr --output HDMI-1 --mode 1920x1080
DESKTOP
```

(Substitua `HDMI-1` pelo nome real da saída.)

## 8. Wayland

- O Sunshine captura Wayland pelo **XDG Desktop Portal** ou KMS.
- Se a transmissão ficar preta no Wayland, tente entrar numa sessão **X11** na tela de login (ícone de engrenagem), se a distribuição oferecer.
- Numa instalação real com Xfce/X11 funcionou sem ajustes.

## 9. Próximo passo

Instale os emuladores: [04-emuladores.md](04-emuladores.md).
