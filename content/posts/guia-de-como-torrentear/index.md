---
title: 'Guía de cómo torrentear'
date: '2026-12-11T09:00:42-06:00'
lastmod: '2026-12-21'
tags: ["tecnología 💻"]
              # "tecnología 💻"
              # "favoritos ⭐"
              # "opinión 🤔"
              # "reflexiones 💭"
readingTime: true
toc: true
draft: false
image: '/posts/guia-de-como-torrentear/cover.jpg'
---

*Nota: Los torrents son un servicio peer-to-peer, que quiere decir que no
existe validación de por medio sobre la seguridad de los contenidos
descargados. Esto abre la puerta a inserciones potencialmente maliciosas.
Operas bajo tu propio riesgo.*

*Nota #2: La falta de validación también ha hecho que los torrents sean una
manera popular de compartir contenido ilegal o que de otra manera estaría
sujeto a prohibiciones de reproducción y distribución. Operas bajo las reglas
de tu proveedor de internet y las leyes aplicables a tu jurisdicción.*

Ya en más de una ocasión me han preguntado cómo ~~piratear~~ torrentear
contenido de internet, entonces pensé que sería buena idea hacer este artículo
para compartir. En realidad es bastante más fácil de lo que uno pensaría, sólo
se requiere de una conexión de internet y un poco de cerebro.

### Software necesario
- Un cliente de BitTorrent. En lo personal uso `transmission-cli`, pero ello puede
  resultar demasiado técnico para muchos. Recomiendo entonces usar [la versión
  GUI de Transmission](https://transmissionbt.com/).

### Obtener el torrent
[No voy a citar las ligas de los sitios
directamente](https://torrentfreak.com/top-torrent-sites/) para evitar
públicamente admitir algo que probablemente no debería admitir públicamente.
Sin embargo, puedo decir que en general el sitio que utilices no importa, ya
que el contenido generalmente se comparte en todos. El del barquito y el *leet*
se ven interesantes...

Cuando explico esta parte en realidad el obstáculo mayor que he visto que la
gente enfrenta es caer presa a los anuncios. Es casi 2027 y pensarías que el
sentido común o un bloqueador de anuncios evitaría esto, pero no. Si no tienes
este primero puedes esperar que cualquier página de contenido que estés a punto de 
descargar se vea algo así:

<p style="text-align:center">
<img class="img" width="70%" height="auto" src="download-ads.jpg" alt="download-ads.jpg" >
</p>

Generalmente los botones de descarga verdaderos mantienen la misma fuente y
estilo gráfico que el resto del sitio web. En lo personal, evito descargar
torrents directamente, ya que prefiero simplemente dar click izquierdo en el
botón correcto, copiar la liga magnet y pegarla en mi cliente de torrent.
Algunos de los sitios mencionados arriba ofrecen esta opción. Una liga
magnet **nunca** abre propiamente en un navegador y siempre comienza con el
siguiente formato:

```
magnet:?xt=urn:btih:[...]
```

La velocidad de la descarga dependerá obviamente de tu internet, sin embargo,
como es un servicio *peer-to-peer*, también depende mucho de la cantidad de
personas que que estén compartiendo el contenido (*seeders*, SE). En algunos de
los sitios antes mencionados se muestra cuántos *seeders* hay para cada
torrent. Generalmente quieres elegir el que tenga la mayor cantidad de
*seeders*.

### Descargar el torrent

Para descargar el contenido de un torrent en Transmission, debes seleccionar
`File > Open` (para archivos torrent) o `File > Open URL` (para ligas magnet).
Para estas últimas se te abrirá una ventana de diálogo en la cual deberás pegar
la liga que anteriormente habías copiado. 

<figure class="centerimg">
<img class="img" width="80%" height="auto" src="transmission.png" alt="transmission.png" >
<figcaption><i>Vista inicial de Transmission. Selecciona "File" de la esquina superior izquierda.</i></figcaption>
</figure>

<figure class="centerimg">
<img class="img" width="70%" height="auto" src="add-magnet.png" alt="add-magnet.png" >
<figcaption><i>Diálogo para añadir un torrent via liga magnet.</i></figcaption>
</figure>

Da click en Open para continuar. Selecciona el folder en el cual quieres que se
descargue el contenido.

<figure class="centerimg">
<img class="img" width="70%" height="auto" src="download.png" alt="download.png" >
<figcaption><i>Algunos torrents (archivos, no ligas magnet) listarán de antemano su contenido aquí.</i></figcaption>
</figure>

De nuevo da click en Open para comenzar la descarga. Deberías ver cómo esta comienza.

<p style="text-align:center">
<img class="img" width="70%" height="auto" src="downloading-torrent.png" alt="downloading-torrent.png" >
</p>

### Sobre seeding
Hasta ahora lo que hemos hecho es descargar el contenido, o bien *leech*. Sin
embargo, en el momento en el cual termine la descarga, tu cliente de torrent
comenzará a *seed*, que quiere decir que comenzará compartir el contenido con
otros usuarios como tú que tengan acceso al torrent. Como cortesía generalmente
se recomienda dejarlo *seeding* aunque sea un rato, a fin de compartir el
contenido con la mayor cantidad de personas, sin embargo esto es totalmente
opcional y puedes detener el *seed* una vez que tu torrent termine de
descargarse.

Happy hacking.

*Nota final: Respecto de las consideraciones morales de recibir y distribuir
contenido sujeto a prohibiciones, si bien no profeso haber participado en
dichos actos, opino que en la era digital, la cual se caracteriza precisamente
por un sobrealcance de los proveedores de servicios ---a tal grado de volver
prácticamente imposible el dominio digital---, la distribución mesurada de
dicho contenido puede considerarse una forma de resistencia civil. En otras
palabras, si comprar no implica adueñar, distribuir no implica piratear.*

### Actualización 21/12/2026

Anteriormente utilizaba [Anna's Archive](https://annas-archive.pk/) para
acceder a cualquier libro que gustara, y más que torrentear en realidad ello es
lo que más hacía con lo que respecta la difusión... controversial... de
contenido. Sin embargo, desafortunadamente y probablemente por la tonta
decisión de integrar música a sus archivos, hace cinco días los administradores
fueron bloqueados fuera de sus propios servidores. Esto representa una tremenda
pérdida para quienes apoyamos la difusión de contenido libre.

La emergente alternativa es
[ATor](https://project-elyx.github.io/ATor/search/), donde próximamente se
podrá buscar libros de una manera similar a como se hacía en AA. Si de pura
casualidad resulta que tienes tiempo, ancho de banda y almacenamiento en
exceso, te exhortaría a apoyar los esfuerzos de preservación al [*seedear* los
torrents más necesitados](https://project-elyx.github.io/ATor/). Por ahora he
regresado a utilizar [LibGen](https://libgen.li/index.php).

Finalmente, retomando a la cuestión moral, si las [empresas pueden argumentar
uso
libre](https://torrentfreak.com/meta-torrented-over-81-tb-of-data-through-annas-archive-despite-few-seeders-250206/)
al descargar este contenido ---aprovechándose de su libre disponibilidad sin siquiera
impulsar los esfuerzos de difusión a fin de vendernos la información de vuelta---, ¿por qué nosotros no?
