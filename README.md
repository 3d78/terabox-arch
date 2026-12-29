# TeraBox para Arch Linux (pacote não-oficial)

PKGBUILD para instalar o cliente oficial do **TeraBox** no Arch Linux e derivados (CachyOS, Manjaro, EndeavourOS, etc.) a partir do pacote `.deb` oficial.

O TeraBox distribui o cliente Linux apenas em `.deb` e `.rpm`. Este repositório converte o `.deb` oficial em um pacote nativo do Arch (`terabox-bin`), instalável e removível pelo `pacman`.

## O que este pacote faz

- Baixa o `.deb` oficial do CDN do TeraBox (`data.nephobox.com`) e verifica o SHA-256
- Instala os arquivos em `/opt/TeraBox`, a entrada no menu (`/usr/share/applications/terabox.desktop`) e o ícone
- Usa apenas bibliotecas disponíveis nos repositórios oficiais do Arch: `gtkmm3`, `nspr`, `nss`, `alsa-lib`
  - O PKGBUILD do AUR (`terabox-bin`) também lista `gtkmm` (GTK2, só no AUR) e `nodejs`; **nenhum dos dois é necessário em runtime** (conferido com `ldd` em todos os binários e `.so` do pacote)

## Instalação

### Opção 1 — compilar a partir do PKGBUILD (recomendado)

```bash
git clone https://github.com/3d78/terabox-arch.git
cd terabox-arch
makepkg -si
```

### Opção 2 — pacote pré-compilado (GitHub Releases)

Baixe o arquivo `terabox-bin-1.49.5-1-x86_64.pkg.tar.zst` na aba **Releases** e instale:

```bash
sudo pacman -U terabox-bin-1.49.5-1-x86_64.pkg.tar.zst
```

## Uso

- Menu de aplicativos → **TeraBox**
- Ou pelo terminal:

```bash
/opt/TeraBox/terabox --no-sandbox
```

> O `--no-sandbox` já vem incluído no `.desktop` — o sandbox do Chromium não funciona com o `chrome-sandbox` sem setuid e o próprio pacote oficial do TeraBox já usa essa flag.

## Desinstalar

```bash
sudo pacman -Rns terabox-bin
```

## Detalhes técnicos

| Item | Valor |
|---|---|
| Versão testada | 1.49.5 |
| Arquitetura | x86_64 |
| Sistema testado | CachyOS (Arch Linux), KDE Plasma 6 Wayland |
| Tamanho instalado | ~800 MiB |
| Dependências | `gtkmm3`, `nspr`, `nss`, `alsa-lib` |
| Opcional | `libappindicator-gtk3` (ícone de bandeja) |

### O `.deb` e o `.rpm` oficiais

Os dois pacotes oficiais (`.deb` 249 MB e `.rpm` 181 MB) têm conteúdo **idêntico** (mesmos 138 arquivos em `/opt/TeraBox`). Este packaging usa o `.deb`, que é o formato de referência.

URLs oficiais:

- DEB: `https://data.nephobox.com/issue/terabox/Linux/1.49.5/TeraBox_1.49.5_amd64.deb`
- RPM: `https://data.nephobox.com/issue/terabox/Linux/1.49.5/TeraBox-1.49.5.x86_64.rpm`

## Aviso legal

TeraBox é um produto proprietário da Flextech/Baidu. Este repositório contém apenas arquivos de empacotamento (PKGBUILD e metadados) e **não** redistribui o aplicativo. Todos os direitos do software pertencem aos seus autores.
