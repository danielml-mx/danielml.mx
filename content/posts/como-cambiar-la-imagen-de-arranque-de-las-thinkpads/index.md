---
title: 'Cómo cambiar la imagen de arranque de las Thinkpads (Lenovo)'
date: '2026-12-29T22:42:40-06:00'
tags: ["tecnología 💻"]
              # "tecnología 💻"
              # "favoritos ⭐"
              # "opinión 🤔"
              # "reflexiones 💭"
readingTime: true
comments: true
toc: true
draft: false
image: '/posts/como-cambiar-la-imagen-de-arranque-de-las-thinkpads/cover2.jpg'
---

## Introducción

Lo siguiente es un listado rápido de pasos necesarios para reemplazar la imagen de arranque (*bootsplash*) de las Thinkpads. En realidad debería funcionar para la mayoría de las laptops Lenovo.

El proceso consiste en actualizar el BIOS de la laptop al más reciente, y resulta que Lenovo fue lo suficientemente amable como para permitirnos cambiar de imagen de arranque durante el proceso. Sólo se necesita añadir la imagen al dispositivo/directorio desde el cual se hará la actualización del BIOS y asegurar que dicho archivo siga ciertas especificaciones. Esto se puede hacer desde Windows y Linux, aunque de diferente manera; este artículo se centrará en hacerlo en Linux.

Probablemente también debería comentar que como estarás editando el BIOS de tu laptop, existe una posibilidad de que dejes tu dispositivo inservible si haces algo terriblemente mal. No me responsabilizo, todo lo que hagas lo haces bajo tu propio riesgo.

## Materiales

- Una laptop Lenovo, generalmente con que sea de 2013 o después debe funcionar
- El número de serie de dicha laptop (puedes obtenerlo con `neofetch`)
- Un USB

## Obtener el ISO de actualización del BIOS
El ISO de actualización de BIOS se obtiene directamente de la página de Lenovo, visitando:
https://pcsupport.lenovo.com/.

En la barra de texto podrás buscar el modelo de tu laptop. Para garantizar compatibilidad, es mejor copiar y pegar el número de serie, de tal manera:

<figure class="centerimg">
<img class="img" width="90%" height="auto" src="enter-sn.png" alt="enter-sn.png" >
<figcaption><i>Aun si nada carga, al darle <kbd>Enter</kbd> y buscar debe aparecer el modelo de la computadora.</i></figcaption>
</figure>

<figure class="centerimg">
<img class="img" width="90%" height="auto" src="x1y5.png" alt="x1y5.png" >
<figcaption><i>Mi laptop identificada</i></figcaption>
</figure>

Una vez haya sido identificado tu dispositivo, daremos click en la primera opción **Drivers & Software**. Se abrirá un diálogo adicional, en el cuál deberemos seleccionar, debajo de **Manual Update**, **Select Drivers**.

Con todas las opciones de descarga disponibles visibles, deberemos hacer click en **Download** para la opción que dice **BIOS Update (Bootable CD)**. Este será el archivo ISO que procesaremos en un archivo .img para luego arrancarlo desde nuestro USB.

<figure class="centerimg">
<img class="img" width="90%" height="auto" src="bios-update.png" alt="bios-update.png" >
<figcaption><i>Resaltada está la opción que debemos descargar. El nombre del archivo descargado puede variar, pero este debe ser un ISO.</i></figcaption>
</figure>

### Breve nota sobre Windows

Si quieres hacer esto desde Windows, debes descargar la utilidad de actualización de BIOS, que en la anterior imagen vendría siendo la segunda opción. La ejecutas, tomas nota de dónde se guarda la salida y *no* ejecutes la utilidad inmediatamente después de producir la salida. Puedes omitir la creación del USB de arranque e irte directamente a la preparación de la imagen, guardándola precisamente en el directorio de la salida, ya que la herramienta puede ser ejecutada desde dentro de Windows (es el ejecutable `WINUPTP` también de la salida). 

## Preparar el USB de arranque

Una vez con el ISO descargado, debemos primero convertirlo en un archivo IMG. Para ello utilizaremos una herramienta llamada `geteltorito`, disponible en el AUR.

```sh
# Instalación
yay -S geteltorito

# Para utilizarla como usuario normal debes añadirte al grupo optical.
# Puede que tengas que reiniciar sesión.
sudo usermod -a -G optical daniel
```

El siguiente comando generará un archivo IMG para el ISO descargado. Para este
ejemplo utilizo el nombre del archivo que yo descargué.

```sh
geteltorito.pl -o bios.img n2wur39w.iso
```

Ahora quemamos la imagen al USB para arrancar:

```sh
sudo dd bs=1M if=bios.img of=/dev/[usb] status=progress
```

Todavía no estamos listos para arrancar desde él, ya que debemos copiar la
imagen al USB. Este ahora debería tener una sola partición. Debemos montarla
para poder escribir sobre ella.

```sh
sudo mount /dev/[usb]1 /mnt
```

## Preparar la imagen de arranque

Dentro de la salida deberíamos ver un archivo llamado `Flash/README.TXT` (o
`FLASH/BIOS_LOGO`). Este archivo contiene las especificaciones que debemos
seguir para que nuestra imagen se despliegue correctamente. Debe ser una imagen
en formato JPG, GIF o BMP.

Para algunos sistemas menos modernos puede que exista una regla de nombres
diferente, una restricción de dimensiones y otra de tamaño máximo de 30KB.

Para mi sistema, y lo que debería ser para la gran mayoría, la restricción es
de 60KB y no parece haber restricción de dimensiones (aunque otras fuentes
señalan que estas siempre deben ser <=40% de las dimensiones de la pantalla).

Este es el `README.TXT` para mi sistema.

```
(TO ALL USER)

 **********************************************************************
 *                                                                    *
 *  NOTES ON CUSTOM START UP IMAGES                                   *
 *  -------------------------------                                   *
 *                                                                    *
 *  THIS VERSION OF THE FLASH UPDATE PROGRAM GIVES THE OPTION OF      *
 *  REPLACING (OR ELIMINATING) THE DEFAULT "LENOVO" IMAGE THAT IS     *
 *  DISPLAYED DURING SYSTEM START UP.                                 *
 *                                                                    *
 *  STEPS TO ENABLE CUSTOM START UP IMAGE:                            *
 *                                                                    *
 *  1. PREPARE TWO SAME IMAGE AND COPY IT.                            *
 *  2. RENAME THE IMAGE AS FOLLOWS.                                   *
 *         BITMAP FILE --> LOGO.BMP                                   *
 *         JPEG FILE --> LOGO.JPG                                     *
 *         GIF FILE --> LOGO.GIF                                      *
 *  3. UPDATE ACCORDING TO INSTALLATION INSTRUCTIONS                  *
 *                                                                    *
 *  AFTER YOU UPDATE THE BIOS ON YOUR SYSTEM, YOUR LOGO WILL          *
 *  APPEAR ON THE STARTUP SCREEN.                                     *
 *                                                                    *
 *  GUIDELINES FOR CUSTOM START UP IMAGE:                             *
 *                                                                    *
 *  1. THE TWO IMAGE FILE SIZE ARE LIMITED TO 60KB.                   *
 *  2. VALID FORMATS FOR THE IMAGE ARE AS FOLLOWS:                    *
 *        BITMAP (.BMP) FILE FORMAT                                   *
 *        JPEG (.JPG) FILE FORMAT                                     *
 *        GIF (.GIF) FILE FORMAT                                      *
 *                                                                    *
 **********************************************************************
```

Para generar una imagen que siga estas reglas se puede utilizar GIMP o
cualquier otro software de manipulación de imágenes.
[Aquí](https://github.com/deadbaed/blog/tree/master/content/2019-02-24-thinkpad-custom-boot-logo/boot-logo)
hay algunos GIFs que pueden servir como plantilla sobre los cuales trabajar.

Recomiendo utilizar el formato JPG ya que permite más fácilmente mantenerse
dentro del límite de 60KB sin comprometer tanto la calidad. El siguiente
comando de ImageMagick me permitió convertir un GIF de 365x385 de 64KB en uno
de 569x600 de 28KB. Puedes jugar con el nivel de calidad/compresión si tus
imágenes siguen excediendo el límite.

```sh
magick input.gif \
    -resize 600x600 \
    -strip \
    -sampling-factor 4:2:0 \
    -quality 75 \
    output.jpg
```

Una vez que tengas tu imagen lista, deberás guardarla dentro de `Flash/` siguiendo la convención
establecida en el archivo anterior, que es simplemente llamar la imagen LOGO y especificar
la extensión del archivo en mayúsculas.

Tu USB debería verse algo así:

<figure class="centerimg">
<img class="img" width="90%" height="auto" src="usb.png" alt="usb.png" >
<figcaption><i>Los directorios del USB, los archivos dentro de Flash/ y el logo con el nombre correcto</i></figcaption>
</figure>

Ahora podemos proceder al arranque desde el USB.

## Arrancar desde el USB

Este paso puede ser diferente para cada máquina, sin embargo en principio es lo
mismo: debes reiniciar tu computadora y seleccionar tu USB como medio de
arranque. En mi Thinkpad, ello se logra presionando <kbd>F12</kbd> rápidamente
después de reiniciar, cuando aparece precisamente la imagen de arranque, o bien
presionando <kbd>Enter</kbd> y presionando la tecla indicada para ir para al
menú de selección de medio de arranque.

<figure class="centerimg">
<img class="img" width="80%" height="auto" src="startup-interrupt-menu.jpg" alt="startup-interrupt-menu.jpg" >
<figcaption><i>Menú de interrupción de arranque</i></figcaption>
</figure>

<figure class="centerimg">
<img class="img" width="70%" height="auto" src="boot-menu.jpg" alt="boot-menu.jpg" >
<figcaption><i>Menú de selección de dispositivo de arranque</i></figcaption>
</figure>

Si te enfrentas problemas al iniciar la herramienta o no aparece tu USB como
medio de arranque, puede que tengas que ir a la configuración de BIOS de tu
máquina primero para cambiar algunas opciones de configuración. En particular
querrás desactivar **Secure RollBack Prevention** ya que, si de casualidad
resulta que ya tienes la versión de BIOS más reciente, la herramienta no
ejecutará. Adicionalmente puede que tengas que deshabilitar **Secure Boot** y
permitir el arranque desde dispositivos USB.

<figure class="centerimg">
<img class="img" width="70%" height="auto" src="secure-rollback-prevention.jpg" alt="secure-rollback-prevention.jpg" >
<figcaption><i>Opción "Secure RollBack Prevention" deshabilitada</i></figcaption>
</figure>

Una vez que arranques exitosamente a la herramienta, sólo sigue las
instrucciones y asegúrate de seleccionar sí (Y) cuando se te pregunte que si
quieres utilizar la imagen de arranque personalizada detectada (si no sigue las
especificaciones, es aquí donde te notificará y la herramienta no ejecutará).

<figure class="centerimg">
<img class="img" width="70%" height="auto" src="bios-update-utility.jpg" alt="bios-update-utility.jpg" >
<figcaption><i>Herramienta de actualización de BIOS</i></figcaption>
</figure>

Cuando termine de ejecutar y el BIOS haya sido actualizado exitosamente,
verás tu nueva imagen al reiniciar.

