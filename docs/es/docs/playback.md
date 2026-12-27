---
title: Reproducción
description: Cómo reproduce Mosaik los vídeos y la música, y para qué sirven los controles del reproductor.
---

## Primero, el archivo original {#original-files-first}

Cuando inicias un vídeo, Mosaik reproduce el archivo original de tu servidor y lo decodifica en el iPhone. Un [vídeo descargado](/es/docs/sync/#downloads), en cambio, se reproduce desde el iPhone.

- Si el servidor rechaza la reproducción del archivo original, el reproductor muestra **Reproducción directa no disponible**.
- No se admiten películas divididas en varios archivos.

### Calidad de vídeo {#video-quality}

Si tu conexión es demasiado lenta para el original, abre el menú **…** del reproductor, toca **Calidad de vídeo** y elige una calidad más baja. Tu servidor convierte entonces el vídeo a 1080p, 720p o 480p mientras lo ves.

- En la lista, **Reproducción directa** es el original. Las demás calidades aparecen solo si necesitan menos datos.
- Tu elección se mantiene para los siguientes vídeos de la cola. El próximo vídeo que inicies tú empieza otra vez con el original.
- El servidor incrusta los subtítulos seleccionados en la imagen. El botón del tamaño de la imagen aparece entonces en gris hasta que desactives los subtítulos o vuelvas a **Reproducción directa**.
- Si el servidor rechaza el cambio, un mensaje lo indica y el vídeo continúa con la calidad que tenía.

## Reproductor de vídeo {#video-player}

**Toca** la imagen para mostrar u ocultar los controles.

| Control | Función |
| --- | --- |
| Barra de reproducción | Arrastra para moverte por el vídeo. Sube el dedo, alejándolo de la barra, para moverte con más precisión. Si el servidor tiene miniaturas de vista previa, aparece una imagen de vista previa, pero no en los vídeos descargados. |
| Botones de salto | Retroceden o avanzan 15 segundos. |
| Botones de vídeo anterior y siguiente | Aparecen mientras se reproduce una cola. Pasan al vídeo anterior o al siguiente. |
| **Saltar intro**, **Saltar créditos** | Consulta [Saltar intros y créditos](#skip-intros-and-credits). |
| Título | Abre los detalles de la película o del episodio. |
| Botón de bloqueo | Mantiene la orientación actual. |
| Botón del tamaño de la imagen | “Imagen completa” muestra toda la imagen. “Pantalla llena” ocupa toda la pantalla. |
| Menú **…** | **Pista de audio**, **Subtítulos**, **Calidad de vídeo**, **Puntuar** (con Jellyfin, **Añadir a favoritos**), **Descargar**, **Ver información del archivo** y **Ver detalles de la película** o **Ver detalles del episodio**. |
| Botón de la cola | Aparece mientras se reproduce una cola, por ejemplo un episodio y los que lo siguen. Abre la lista; toca un vídeo para saltar a él. |

Gestos sobre la imagen:

- **Pellizca** para ampliar y después **arrastra** para mover la imagen.
- **Desliza hacia abajo** para reducir el reproductor a un minirreproductor situado encima de la barra de pestañas.

El reproductor no tiene control de velocidad ni temporizador de apagado.

### Saltar intros y créditos {#skip-intros-and-credits}

**Saltar intro** aparece durante la intro de un episodio, y **Saltar créditos**, durante los créditos de cualquier vídeo. Tu servidor debe haber marcado estas partes. Con Plex, para eso se necesita un Plex Pass en el servidor; con Jellyfin, un complemento que las encuentre.

- El botón se muestra durante 5 segundos y vuelve a aparecer siempre que los controles están visibles.
- Si hay una escena después de los créditos, **Saltar créditos** te lleva a ella.
- Si no hay nada después de los créditos, **Saltar créditos** marca el vídeo como visto e inicia el siguiente vídeo de la cola. Si no hay un vídeo siguiente, el botón no aparece.
- Para desactivar los botones, usa **Mostrar “Saltar intro” y “Saltar créditos”** en **Ajustes › Reproducción**.

### Audio y subtítulos {#audio-and-subtitles}

- Mosaik guarda la pista de audio y los subtítulos que eliges. En una serie, el idioma elegido se aplica también a los episodios posteriores. Mientras se reproduce un vídeo descargado, tu elección no se guarda y solo se aplica hasta que detienes la reproducción.
- Los subtítulos pueden ser texto, como SRT o ASS, o imágenes, como PGS o VobSub. Pueden estar dentro del archivo o en archivos separados.

### Barras negras {#black-bars}

Algunos vídeos tienen barras negras arriba y abajo que forman parte de la imagen. Mosaik las detecta. “Imagen completa” y “Pantalla llena” se basan entonces en la imagen real, así que “Pantalla llena” ocupa toda la pantalla sin las barras.

- Las barras encontradas durante la reproducción se tienen en cuenta la próxima vez que toques el botón del tamaño de la imagen.
- Mosaik también puede comprobar tus bibliotecas de antemano. Consulta [Sincronización y almacenamiento](/es/docs/sync/).

### Los episodios y la cola {#episodes-and-the-queue}

Cuando reproduces un episodio, los siguientes se añaden a la cola, y el reproductor continúa automáticamente con el próximo. Mientras se reproduce un vídeo, puedes añadir otros: abre sus detalles y, en el menú **…**, toca **Reproducir a continuación** o **Añadir a la cola**.

## Reanudar {#resume}

Mosaik comunica la posición de reproducción a tu servidor mientras ves un vídeo, para que puedas continuar en otras apps. Con un vídeo descargado, Mosaik envía la posición cuando detienes la reproducción, o más tarde si no hay conexión.

Puedes reanudar un título si detuviste la reproducción al menos 15 segundos después del principio y más de 20 segundos antes del final. En una serie, el botón indica con qué episodio continúa, por ejemplo **Reanudar (S01E02)**.

## Salir de la app {#leaving-the-app}

Con tres interruptores en **Ajustes › Reproducción** decides qué ocurre cuando sales de Mosaik durante la reproducción. Al principio, todos están activados.

| Ajuste | Cuando está activado |
| --- | --- |
| Controles de reproducción de iOS | Los vídeos y la música aparecen en la pantalla de bloqueo y en el centro de control, con sus controles. |
| Seguir reproduciendo en segundo plano | El sonido continúa cuando sales de la app o bloqueas el iPhone. |
| Imagen dentro de imagen al salir de la app | El vídeo en reproducción continúa en una ventana pequeña cuando sales de la app. |

Cada interruptor depende del que tiene encima. Si desactivas uno, se desactivan también los que están debajo.

La función Imagen dentro de imagen se activa automáticamente; el reproductor no tiene un botón para ella. Muestra el vídeo sin subtítulos, salvo que el servidor haya convertido el vídeo y los haya incrustado en la imagen.

**Búfer**, en la misma página, determina cuánto vídeo carga Mosaik por adelantado: 1, 2, 5 o 10 minutos.

## Música {#music}

- Toca una canción para reproducirla. En un álbum, **Reproducir álbum** lo reproduce en orden y **Aleatorio** lo reproduce en orden aleatorio. Si tocas una canción del álbum, se reproduce el álbum a partir de ella.
- **Crear radio** reproduce canciones que encajan con una canción, un álbum, un artista, un género, una colección o una playlist. Aparece en gris en las bibliotecas que guardan el progreso de cada canción, como las de audiolibros.
- El minirreproductor, encima de la barra de pestañas, muestra la canción actual. Tócalo para abrir el reproductor completo.
- En el reproductor completo están **Letra**, el selector de la salida de audio para AirPlay y Bluetooth, y la **Cola**.
- En el menú **…** del reproductor completo están **Crear radio**, **Puntuar canción**, **Puntuar álbum**, **Puntuar artista**, **Ir al álbum**, **Ir al artista** y **Mostrar información** y, en los audiolibros, **Mostrar capítulos**.

Las letras de canciones vienen de tu servidor o del archivo. Las letras sincronizadas siguen la canción, y al tocar una línea saltas a ese punto.

Cuando inicias un álbum, una canción o una reproducción aleatoria, se reemplaza la cola actual. El reproductor no tiene un botón para repetir.

La música se reproduce desde el archivo original con el reproductor de audio de iOS. Si iOS no puede reproducir el formato de un archivo, aparece un mensaje.

## Cuando falla la reproducción {#when-playback-fails}

- Si se pierde la conexión, el reproductor indica que está cargando mientras Mosaik intenta volver a conectarse. Si no lo consigue, aparece un mensaje con **Reintentar**.
- Si un vídeo falla por otro motivo, aparece un mensaje con **Reintentar**. **Reintentar** vuelve a cargar el mismo vídeo.
- Si falla una canción, toca **Reintentar** en la página o la flecha circular en el reproductor completo.
- Si el vídeo se entrecorta cuando no estás en casa, elige una [calidad de vídeo](#video-quality) más baja y comprueba **Ajustes › Información del servidor**. Con Plex, las conexiones **Relay** tienen un ancho de banda limitado.
