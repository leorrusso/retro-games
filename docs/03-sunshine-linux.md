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
# Baixe o arquivo sunshine_<版本>-1+<distro><版本>_<架构>.deb
```
