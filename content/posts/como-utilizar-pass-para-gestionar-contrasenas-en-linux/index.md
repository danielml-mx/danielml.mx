---
title: 'Cómo utilizar pass para gestionar contraseñas en Linux'
date: '2026-12-24T18:41:03-06:00'
tags: [ "tecnología 💻"]
              # "tecnología 💻"
              # "favoritos ⭐"
              # "opinión 🤔"
              # "reflexiones 💭"
readingTime: true
comments: true
toc: false
draft: false
image: '/posts/como-utilizar-pass-para-gestionar-contrasenas-en-linux/cover.png'
---

Lo siguiente es, más que una guía, un listado de comandos para
inicializar el gestor de contraseñas `pass` y configurarlo.

## Instalar e inicializar

```sh
sudo pacman -S pass xdotool qrencode 

gpg --full-gen-key
export PASSWORD_STORE_DIR="${XDG_DATA_HOME:-$HOME/.local/share}/password-store"

```

## Añadir nuevas contraseñas
```sh
# Contraseña existente
pass add [contra]

# Generar contraseña
pass generate [contra]

# Generar contraseña de 9 caracteres
pass generate [contra] 9

# Generar contraseña de 9 caracteres sin símbolos
pass generate [contra] -n 9
```

## Ver y acceder contraseñas

```sh
# Listar todas las contraseñas
pass ls

# Ver en terminal
pass [contra]

# Seleccionar una contraseña para copiar mediante un menú
# (requiere dmenu, xdotool/ydotool)
passmenu

# Seleccionar una contraseña para escribir mediante un menú
passmenu --type
```

## Desbloquear automáticamente al ingresar
Si la contraseña del *keyring* generado por `gpg` es la misma que la inicio de sesión, se puede "pasar" automáticamente de este último al primero para no tener que teclearla.

### Paquetes necesarios

```sh
yay -S pam-gnupg
```

### Configuración
Se debe editar el archivo `/etc/pam.d/system-local-login` para que incluya lo siguiente:

```
...

auth     required  pam_env.so 
auth     optional  pam_gnupg.so store-only
session  optional  pam_gnupg.so

```

Adicionalmente se debe editar `/etc/security/pam_env.conf` para que incluya lo siguiente:

```
GNUPGHOME DEFAULT=@{HOME}/.local/share/gnupg
XDG_CONFIG_HOME DEFAULT=@{HOME}/.config
```

<!---
MOVING PASS FROM ONE SYSTEM TO ANOTHER

You can copy your password as usual in .local/share/password-store
Copy the config file for PAM as well, which is usually in ~/.config/pam-gnupg

Make sure you're gpg keys are the same, though I've never tested without different GPG keys I'm pretty sure this is a necessary step. If yours is default should be ~/.gnupg or if yours is XDG compliant, ~/.local/share/gnupg


If you get an error that says
gpg: decryption failed: No secret key

when you try to use pass for the first time, make sure you

pass init <email of your GPG key>


then

gpgconf --kill gpg-agent
killall gpgagent

you might need to do those last two a couple of times
-->
