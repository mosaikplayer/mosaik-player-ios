---
title: Sincronización y almacenamiento
description: Qué copia Mosaik en el iPhone, cómo descargar vídeos y cómo limitar o liberar el espacio utilizado.
---

Mosaik guarda en el iPhone una copia de los datos de tu biblioteca. Así, las cuadrículas, los filtros y la búsqueda son rápidos, y puedes explorar la biblioteca aunque no se pueda acceder al servidor. La sincronización no copia vídeos, música ni fotos. Para ver vídeos sin el servidor, [descárgalos](#downloads).

## Qué se sincroniza {#what-is-synced}

| Proceso | Función |
| --- | --- |
| Metadatos | Copia los títulos, las descripciones, el reparto y otros datos de la biblioteca. Es necesario para los filtros, la búsqueda y Personas. |
| Imágenes | Carga por adelantado los pósteres y otras imágenes de Películas, Series y Vídeos. |
| Barras negras | Comprueba si los vídeos tienen barras negras integradas en la imagen, para que el reproductor pueda omitirlas. |

## Cuándo se sincroniza {#when-it-runs}

- **Después de la configuración:** la sincronización de metadatos empieza de inmediato.
- **Automáticamente:** una vez al día, a una hora que elige iOS, mientras el iPhone se está cargando y tiene conexión a internet. Primero se sincronizan los metadatos y después siguen la sincronización de imágenes y la detección de barras negras. En **Ajustes › Sincronización**, los tres interruptores de **Sincronización programada** activan o desactivan cada proceso. Al principio, todos están activados.
- **Manualmente:** abre un proceso en **Procesos de sincronización** y toca **Iniciar ahora**. La página muestra el progreso y las últimas sincronizaciones. **Cancelar** detiene la sincronización en curso.
- **Para las bibliotecas que estás viendo:** desliza hacia abajo en la biblioteca. Así se sincronizan solo los metadatos. En Fotos se incluyen todas las bibliotecas de fotos.

## Descargas {#downloads}

Puedes descargar películas, episodios, temporadas completas y los vídeos de la pestaña Vídeos, y reproducirlos sin el servidor. La música y las fotos no se pueden descargar.

1. Toca una película, un episodio o un vídeo para abrir sus detalles y después, en el menú **…**, toca **Descargar**. En una temporada, la opción se llama **Descargar temporada**. En el menú **…** del reproductor también está **Descargar**.
2. Elige una calidad. La lista muestra el tamaño de cada una.

| Calidad | Qué obtienes |
| --- | --- |
| **Original** | El archivo sin cambios, con todas sus pistas de audio y todos sus subtítulos. |
| Calidades más bajas, de 1080p a 480p | Un archivo más pequeño, que tu servidor convierte antes. Tiene una sola pista de audio, y los subtítulos que elegiste para el vídeo forman parte de la imagen. La conversión requiere un Plex Pass. |

- El propietario del servidor debe permitir las descargas para tu cuenta de Plex.
- Las descargas continúan cuando sales de Mosaik, pero no si cierras la app en el selector de apps. Es posible que un archivo convertido también tenga que esperar hasta que vuelvas a abrir Mosaik.
- En la vista de miniaturas, las descargas terminadas tienen una flecha en la imagen. El filtro **En el dispositivo** muestra solo las descargas terminadas. En Series, un solo episodio descargado basta para ambas cosas.
- Si ves algo sin conexión, Mosaik comunica más tarde a tu servidor Plex dónde lo dejaste y si llegaste al final.
- Para eliminar una descarga, abre el menú **…** y toca **Eliminar descarga**.

En **Ajustes › Descargas** están estas opciones:

| Ajuste | Función |
| --- | --- |
| Solo con Wi-Fi | Descarga únicamente con conexión Wi-Fi. Al principio, activado. |
| Descargas simultáneas | Una, dos o tres al mismo tiempo. Al principio, una. |
| Espacio máximo | Pausa las descargas antes de que ocupen más espacio del que elijas aquí. Al principio, sin límite. |
| Espacio libre mínimo | Pausa las descargas antes de que el espacio libre del iPhone baje de la cantidad que elijas aquí. Al principio, sin límite. |
| Eliminar después de ver | Elimina una descarga después de que la veas. Al principio, desactivado. |

**Cola de descargas**, en la misma página, muestra lo que aún se está descargando. Allí puedes pausar, reanudar o cancelar las descargas. **Gestionar descargas** muestra las descargas terminadas y el espacio que ocupan. Allí puedes eliminar una o todas.

## Almacenamiento {#storage}

En **Ajustes › Sincronización › Límites de caché** eliges cuánto espacio puede ocupar cada caché: 1 GB, 2 GB, 5 GB, 10 GB o “Sin límite”. Al principio, el límite de cada una es de 5 GB.

| Caché | Contenido |
| --- | --- |
| Vistas previas | Imágenes de vista previa para la barra de reproducción del reproductor |
| Imágenes | Pósteres, portadas y otras imágenes |
| Metadatos | Datos de la biblioteca |

**Información de caché** muestra cuánto espacio ocupa cada caché. Allí puedes borrar las cachés, una por una o todas a la vez. También aparecen allí las letras de canciones guardadas, que no tienen límite de tamaño. Si borras todas las cachés, se borran también las posiciones de reproducción guardadas en el iPhone. Las posiciones que tu servidor Plex ya recibió se conservan en él.

Las descargas no son cachés: los límites de caché no se aplican a ellas, y no se eliminan al borrar las cachés. Las descargas no forman parte de las copias de seguridad del iPhone.

Cada perfil tiene sus propias cachés y descargas. Si eliminas un perfil, se eliminan ambas.
