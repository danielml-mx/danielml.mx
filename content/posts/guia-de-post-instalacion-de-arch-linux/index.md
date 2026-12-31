---
title: 'Guía de post-instalación de Arch Linux'
date: '2025-02-12T23:35:49-06:00'
tags: ["tecnología 💻"]     
              # "linux 🐧"
              # "tecnología 💻"
              # "religión ✝️"
              # "personal"
              # "filosofía 🤔"
              # "política 📜"
toc: true
draft: false
image: 'screenshot-072425-094459.png'
---

Esta página es material complementario de [mi video explicando la post-instalación de Arch Linux](https://www.youtube.com/watch?v=ucm74RJzdnk). Para más información puedes consultar la [guía de recomendaciones generales](https://wiki.archlinux.org/title/General_recommendations) de Arch Linux.

### Crear un nuevo usuario
- `useradd -m -G wheel <usuario>`
- `passwd <usuario>`

#### Establecer privilegios sudo
- `visudo`

#### Entrar como usuario

### Conectarse a internet

#### Generar estanza de red
```sh
wpa_passphrase "Mi Red" "m¡-c0ntr45eña"`
wpa_passphrase "Mi Red" "m¡-c0ntr45eña" >> /etc/wpa-supplicant/wpa-supplicant.conf
```

#### Habilitar e iniciar servicios
SystemD:
```sh
sudo systemctl enable wpa_supplicant.service dhcpcd.service
sudo systemctl start wpa_supplicant.service dhcpcd.service
```

OpenRC:
```sh
sudo rc-update add wpa_supplicant default
sudo rc-update add dhcpcd default

sudo rc-service wpa_supplicant start
sudo rc-service dhcpcd start
```


### Instalar entorno gráfico

#### Toma una decisión...
- Entorno de escritorio
    - KDE
    - xfce
- Manejador de ventanas (Xorg) / Compositor (Wayland)
    - dwm
    - i3
    - hyprland
    - sway

### Instalar paquetes básicos
- Audio
    - PipeWire
    - PulseAudio
- Gráficos
    - Nvidia...
- Fuentes de texto
    - `sudo pacman -S ttf-liberation`
    - `sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji`
- Página de manuales
    - `sudo pacman -S man`
- Navegador web
    - Firefox
- Explorador de archivos
    - Dolphin
- Terminal
    - alacritty
- Editor de texto
    - neovim

#### Comandos corridos

Recomendado para principiantes:

```sh
sudo pacman -S neovim alacritty dolphin firefox man ttf-liberation \
noto-fonts-cjk noto-fonts-emoji pipewire pipewire-pulse wireplumber git
```

Personal:

```sh
sudo pacman -S neovim man ttf-jetbrains-mono-nerd ttf-roboto-mono-nerd \
ttf-liberation cantarell-fonts texlive-fontsextra noto-fonts-cjk \
noto-fonts-emoji pipewire pipewire-alsa pipewire-pulse pipewire-jack \
wireplumber git zsh rsync lf fzf pass pass-otp ueberzugpp bat librewolf \
xdg-utils newsboat wget hsetroot dunst imagemagick ffmpegthumbnailer \
unrar-free unzip libreoffice linux-headers

# dwm, dmenu y st los jalo de mis repositorios
# fonts, librewolf, lf, pass, nvim y otros los configuro con mis dotfiles

# este me ha ayudado a resolver problemas de audio
sudo pacman -S sof-firmware

# (algunos) paquetes de AUR que utilizo
yay -S epub-thumbnailer-git

# xorg
sudo pacman -S xorg xorg-xinit xclip xdotool
yay -S i3lock-color-git

# wayland
sudo pacman -S wayland wayland-protocols xorg-xwayland wlroots swaybg swaylock \
wl-clipboard dotool grim slurp
```

### Repositorio de usuarios
- yay
    - `git clone https://aur.archlinux.org/yay-git.git && cd yay-git/`
    - `makepkg -si`


### Pacman
Para mayor facilidad, también es buena idea [configurar `pacman`](https://www.youtube.com/watch?v=wAjimDblk_4)

### Cambiar de Bash a Zsh
```sh
chsh -s /bin/zsh
```

Dado que `zsh` es muy básico por predeterminado, lo mejor es traer consigo un archivo de configuración anteriormente preparado.
