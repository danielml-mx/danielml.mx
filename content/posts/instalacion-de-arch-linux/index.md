+++
date = '2024-12-10T19:53:49-06:00'
draft = false
title = 'Instalación de Arch Linux'
toc = true
image = "arch-install.png"
tags = ["tecnología 💻"]
+++

A continuación presento una lista de los comandos utilizados en [mi video guía de instalación de Arch Linux](https://youtu.be/rDiilGzZNsE).

### ISO (si es que se está instalando desde una instalación pre-existente de Linux)
```sh
sudo dd if=arch-2024-12-04.iso of=/dev/sdb
```

Nótese que `if` significa "input file", la cual es el ISO descargado, mientras que `of` es "output file" y debe ser el dispositivo USB al cual se le va a quemar el ISO.



### TECLADO (disponibles en /usr/share/kbd/keymaps)
```sh
loadkeys la-latin1
```

### VERIFICAR MODO DE ARRANQUE (GPT/UEFI v MBR)
```sh
cat /sys/firmware/efi/fw_platform_size
```

### CONECTARSE A INTERNET (recomendable conectarse por ethernet)
```sh
ping danielml.mx # si se obtiene información, se está conectado a Internet
ip a # para obtener nombre de la estación
iwctl --passphrase passphrase station name connect SSID
```

### CREAR LAS PARTICIONES
```sh
pacman -Sy gptfdisk     # de ser necesario
cgdisk /dev/sdX
```

- Hacer partición boot
- Hacer partición swap (código 8200)
- Hacer partición root

### FORMATEAR LAS PARTICIONES
```sh
mkfs.vfat [boot]
mkfs.ext4 [/]
mkswap /dev/swap_partition
```

### MONTAR LAS PARTICIONES
 ```sh
cd /mnt
mount /dev/sdXN /mnt
mkdir boot
mount /dev/sdXN boot/
```

### SELECCIONAR MIRRORS (opcional, recomendado)
```sh
vi /etc/pacman.d/mirrorlist
```
Mover mirrors más cercanos geográficamente a la cima del archivo.

### INSTALACIÓN DE PAQUETES BASE
```sh
pacstrap /mnt base base-devel linux linux-firmware wpa_supplicant dhcpcd 
```

### GENERAR TABLA DE FS (FILE SYSTEM TABLE)
#### SI ESTÁS HACIENDO DUAL BOOT CON WINDOWS
```sh
mkdir boot/efi
mount /dev/sda1 boot/efi
```

```sh
genfstab -U /mnt / >> /mnt/etc/fstab
```

### ENTRAR AL SISTEMA
```sh
arch-chroot /mnt
```

### GENERAR LOCALES
```sh
nvim /etc/locale.gen   # descomentar los locales preferidos (ej. en_US.UTF-8)
locale-gen
nvim /etc/locale.conf  # escribir LANG=[locale preferido] (ej. LANG=en_US.UTF-8)
```
 
### ELEGIR ZONA DE TIEMPO
```sh
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
hwclock --systohc
```

### ELEGIR FORMATO DE TECLADO
```sh
nvim /etc/vconsole.conf     # escribir KEYMAP=[teclado preferido] (ej. KEYMAP=la-latin1)
```

### CREAR HOSTNAME
```sh
nvim /etc/hostname      # escribir nombre de máquina de tu elección
```


### ESTABLECER HOSTS
Escribir lo siguiente, reemplazando [hostname] con el nombre de máquina seleccionado

`nvim /etc/hosts`
```
127.0.0.1	localhost
::1		    localhost
127.0.1.1	[hostname].locadomain	[hostname]
```

### COMPILAR MKINITCPIO
```sh
mkinitpcio -p linux
 ```

### INSTALAR BOOTLOADER
```sh
pacman -S grub os-prober efibootmgr
```

#### SI ESTÁS HACIENDO DUAL BOOT CON WINDOWS
```sh
nvim /etc/default/grub      # descomentar GRUB_DISABLE_OS_PROBER=false
```

```sh
grub-install --target=x86_64-efi --efi-directory=boot/efi/ --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

### CREAR CONTRASEÑA
```sh
passwd
```



