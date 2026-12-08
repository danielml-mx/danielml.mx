---
title: 'Instalación encriptada de Artix Linux'
date: '2026-12-08T02:35:21-06:00'
tags: [ "tecnología 💻"]
              # "tecnología 💻"
              # "favoritos ⭐"
              # "opinión 🤔"
              # "reflexiones 💭"
readingTime: true
toc: true
draft: false
image: '/posts/instalacion-encriptada-de-artix-linux/cover.jpg'
---

Lo siguiente son más que nada notas rápidas para hacer la instalación de Artix Linux. No es una guía completa. Para eso está [esta guía](https://wiki.artixlinux.org/Main/Installation).

### ISO + USB

Obtener del [sitio web oficial de Artix](https://artixlinux.org/download.php). En lo personal uso la ISO base con OpenRC.

```sh
sudo dd if=artix-base-openrc-20261102-x86_64.iso of=/dev/[usb]
```

### TECLADO 
```sh
loadkeys la-latin1
```

### VERIFICAR MODO DE ARRANQUE (GPT/UEFI v MBR)
```sh
cat /sys/firmware/efi/fw_platform_size
```

### CREAR LAS PARTICIONES
```sh
pacman -Sy gptfdisk     # de ser necesario
cgdisk /dev/sdX
```

- Hacer partición boot (1G) (nvme0n1p5)
- Hacer partición root (nvme0n1p6)

### ENCRIPTAR PARTICIÓN PRINCIPAL
Antes de encriptar, recuerda utilizar el formato de teclado que quieras configurar para la consola. Por predeterminado será `us` y el hecho de que estés usando otro (como `la-latin1`) no significa que hayas hecho el cambio permanentemente.
```sh
dd if=/dev/urandom of=/dev/nvme0n1p6    # opcional, limpia datos, toma muuucho tiempo
cryptsetup -y --use-random luksFormat /dev/nvme0n1p6    # establecerás contraseña
cryptsetup luksOpen /dev/nvmen0n1p6 cryptroot   # abrir partición recién encriptada
```

### FORMATEAR LAS PARTICIONES
```sh
mkfs.vfat /dev/nvme0n1p5           # boot
mkfs.ext4 /dev/mapper/cryptroot    # /
```

### MONTAR LAS PARTICIONES
 ```sh
mount /dev/mapper/cryptroot /mnt
mkdir /mnt/boot 
mount /dev/nvme0n1p5 /mnt/boot/
```

### INSTALACIÓN DE PAQUETES BASE
```sh
basestrap /mnt linux linux-firmware base base-devel cryptestup openrc elogind-openrc refind wpa_supplicant wpa_supplicant-openrc dhcpcd dhcpcd-openrc neovim
```

### GENERAR TABLA DE FS (FILE SYSTEM TABLE)
```sh
# si estás haciendo dual boot con windows
mkdir /mnt/boot/efi
mount /dev/[efi-part] /mnt/boot/efi

fstabgen -U /mnt >> /mnt/etc/fstab
```

### ENTRAR AL SISTEMA
```sh
artix-chroot /mnt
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
Esto sólo afecta el teclado de la consola, no el de la desencriptación ni el del
entorno gráfico.

```sh
nvim /etc/conf.d/keymaps     # escribir keymap=[teclado preferido] (ej. keymap=la-latin1)
```

### CREAR HOSTNAME
```sh
nvim /etc/hostname      # escribir nombre de máquina de tu elección
```

### ESTABLECER HOSTS
Escribir lo siguiente, reemplazando [hostname] con el nombre de máquina seleccionado

`nvim /etc/hosts`
```
127.0.0.1   localhost
::1         localhost
127.0.1.1   [hostname].locadomain   [hostname]
```

### EDITAR MKINITCPIO
Debemos editar los `hooks` de arranque para permitir que el de encriptación corra (primero) al arrancar el sistema. Se añade el hook `encrypt` a la lista de hooks.

`nvim /etc/mkinitcpio.conf`
```
HOOKS=(base udev autodetect keyboard modconf block encrypt filesystems fsck)
```

Puede que la lista se vea diferente en otras versiones de Arch/Artix, pero lo importante es que esté el hook de encriptación. Ahora se debe compilar las nuevas imágenes con estos hooks.

```sh
mkinitpcio -p linux
```

### BOOTLOADER (refind)
Instalar:
```sh
refind-install
blkid >> /boot/efi/EFI/refind/refind.conf
```

Configurar:

`nvim /boot/efi/EFI/refind.conf`

La estanza de boot que crees debería verse algo así:

```
menuentry "Artix Linux" {
    icon     /EFI/refind/icons/os_arch.png
    volume   "317fc432-acab-27d0-bb24-856c361b54bd"     # partuuid de /boot
    loader   vmlinuz-linux
    initrd   initramfs-linux.img

    # uuid de la partición encriptada real (no mappeada/cryptroot)
    options  "cryptdevice=UUID=4324a17d-7066-504c-1f67-daed7841cd59:cryptroot root=/dev/mapper/cryptroot rw add_efi_memmap "
    enabled
}

# salida de blkid que appendeamos al archivo para copiar fácilmente los ids

# ...
#/dev/nvme0n1p5: UUID="..." BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="317fc432-acab-27d0-bb24-856c361b54bd"
#/dev/nvme0n1p6: UUID="4324a17d-7066-504c-1f67-daed7841cd59" TYPE="crypto_LUKS" PARTUUID="..."
# ...

```

Es necesario crear también un [hook](https://wiki.archlinux.org/title/REFInd#Pacman_hook) de `pacman` para que `refind` se actualice localmente cada vez que se actualice el paquete.

`nvim /etc/pacman.d/hooks/refind.hook`

```ini
[Trigger]
Operation=Upgrade
Type=Package
Target=refind

[Action]
Description = Updating rEFInd on ESP
When=PostTransaction
Exec=/usr/bin/refind-install
```

### CREAR CONTRASEÑA
```sh
passwd
```

Ahora se puede proceder a la [post-instalación](http://localhost:1313/posts/guia-de-post-instalacion-de-arch-linux/), considerando que los servicios se inicializan con el sistema de arranque OpenRC.
