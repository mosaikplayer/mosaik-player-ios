---
title: Primeros pasos
description: Qué necesitas, cómo conectar Mosaik con Plex y cómo funcionan los perfiles.
---

## Qué necesitas {#what-you-need}

- Un iPhone con iOS 26 o posterior. Mosaik solo funciona en el iPhone.
- Una cuenta de Plex.
- Un Plex Media Server al que esa cuenta tenga acceso, con al menos una biblioteca de películas, series, música, fotos o vídeos.

Mosaik es una app independiente: no está afiliada a Plex ni cuenta con su respaldo.

## Conectar con Plex {#connect-to-plex}

1. Abre Mosaik y toca **Conectar con Plex**.
2. Inicia sesión en la página de Plex que se abre dentro de la app. Mosaik nunca ve tu contraseña de Plex.
3. Si tu cuenta tiene usuarios de Plex Home, elige uno en **Elegir usuario**. Si el usuario está protegido, se pide su PIN de 4 dígitos.
4. Elige un servidor en **Elegir servidor**.
5. En **Elegir bibliotecas**, todas las bibliotecas están seleccionadas. Anula la selección de las que no quieras y toca **Continuar**.
6. Ponle un nombre al perfil y guárdalo.

La primera vez que Mosaik accede a un servidor de tu red doméstica, iOS pide permiso para usar la red local. Permítelo para que Mosaik pueda conectarse directamente con el servidor.

Después de la configuración, Mosaik empieza a copiar los datos de la biblioteca en el iPhone. Hasta que termine esta primera sincronización, los filtros y la búsqueda pueden estar incompletos. Consulta [Sincronización y almacenamiento](/es/docs/sync/).

## Perfiles {#profiles}

Un perfil es un usuario de Plex en un servidor, con las bibliotecas que seleccionaste. Cada perfil tiene sus propios ajustes, datos de inicio de sesión, cachés, descargas, bloqueo de la app y aspecto. Puedes crear varios perfiles, incluso para el mismo usuario y el mismo servidor.

- **Cambiar de perfil o añadir uno:** toca la foto de perfil, arriba a la derecha, y después **Cambiar de perfil**. En la ventana que se abre está el botón **Añadir**.
- **Cambiar el nombre de un perfil o sus bibliotecas:** abre **Ajustes**. En la tarjeta de arriba están **Cambiar nombre del perfil** y **Elegir bibliotecas**.
- **Eliminar un perfil:** **Ajustes › Gestionar perfiles › Eliminar perfil actual**. Así se eliminan del iPhone los datos de inicio de sesión, los ajustes, los datos en caché y las descargas del perfil. En tu servidor Plex no cambia nada.

El usuario de Plex y el servidor de un perfil no se pueden cambiar. Para otro usuario u otro servidor, añade un perfil.

Mosaik no tiene un botón para cerrar sesión. Para eliminar del iPhone los datos de inicio de sesión, elimina el perfil.

## Comprobar la conexión {#check-the-connection}

**Ajustes › Información del servidor** muestra si el servidor está conectado y de qué forma:

| Conexión | Significado |
| --- | --- |
| Red local | Directamente, en la misma red que el servidor. |
| Acceso remoto | Directamente, a través de internet. |
| Relay | A través del servicio Relay de Plex. Plex limita su ancho de banda, así que el vídeo puede entrecortarse o fallar. |

En la misma página:

- **Dirección personalizada:** escribe la dirección del servidor si Mosaik no encuentra automáticamente una conexión directa. Mosaik prueba primero esta dirección y solo la conserva si responde el mismo servidor.
- **Volver a iniciar sesión:** inicia sesión de nuevo si el servidor rechaza los datos de inicio de sesión del perfil. Todos los datos del perfil se conservan.
- **Volver a conectar:** comprueba de nuevo la conexión.
