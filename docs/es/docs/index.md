---
title: Primeros pasos
description: Qué necesitas, cómo conectar Mosaik con Plex o Jellyfin y cómo funcionan los perfiles.
---

## Qué necesitas {#what-you-need}

- Un iPhone con iOS 26 o posterior. Mosaik solo funciona en el iPhone.
- Para Plex: una cuenta de Plex y un Plex Media Server al que esa cuenta tenga acceso.
- Para Jellyfin: la dirección de un servidor Jellyfin con la versión 12 o posterior y un usuario en él.
- En el servidor, al menos una biblioteca de películas, series, música, fotos o vídeos.

Mosaik es una app independiente: no está afiliada a Plex ni al proyecto Jellyfin, ni cuenta con su respaldo.

## Conectar con Plex {#connect-to-plex}

1. Abre Mosaik y toca **Conectar con Plex**.
2. Inicia sesión en la página de Plex que se abre dentro de la app. Mosaik nunca ve tu contraseña de Plex.
3. Si tu cuenta tiene usuarios de Plex Home, elige uno en **Elegir usuario**. Si el usuario está protegido, se pide su PIN de 4 dígitos.
4. Elige un servidor en **Elegir servidor**.
5. En **Elegir bibliotecas**, todas las bibliotecas están seleccionadas. Anula la selección de las que no quieras y toca **Continuar**.
6. Ponle un nombre al perfil y guárdalo.

## Conectar con Jellyfin {#connect-to-jellyfin}

1. Abre Mosaik y toca **Conectar con Jellyfin**.
2. Escribe la dirección de tu servidor como en el navegador. Se añade `https://` si falta el protocolo. Sin cifrado, escribe `http://` y el puerto, que suele ser 8096.
3. Inicia sesión con tu nombre de usuario y tu contraseña. Mosaik envía la contraseña solo a tu servidor y no la guarda. Si tu servidor lo permite, también puedes tocar **Usar conexión rápida** y escribir el código en un dispositivo o navegador donde ya tengas iniciada la sesión de Jellyfin.
4. En **Elegir bibliotecas**, todas las bibliotecas están seleccionadas. Anula la selección de las que no quieras y toca **Continuar**.
5. Ponle un nombre al perfil y guárdalo.

Mosaik solo usa una dirección sin cifrar si es una dirección IP o un nombre de tu red doméstica, y solo después de que lo confirmes. En ese caso, otras personas en la red pueden leer tu contraseña y ver lo que reproduces.

## Después de la configuración {#after-setup}

La primera vez que Mosaik accede a un servidor de tu red doméstica, iOS pide permiso para usar la red local. Permítelo para que Mosaik pueda conectarse directamente con el servidor.

Después de la configuración, Mosaik empieza a copiar los datos de la biblioteca en el iPhone. Hasta que termine esta primera sincronización, los filtros y la búsqueda pueden estar incompletos. Consulta [Sincronización y almacenamiento](/es/docs/sync/).

## Perfiles {#profiles}

Un perfil es un usuario en un servidor, con las bibliotecas que seleccionaste. Cada perfil tiene sus propios ajustes, datos de inicio de sesión, cachés, descargas, bloqueo de la app y aspecto. Puedes crear varios perfiles, incluso para el mismo usuario y el mismo servidor.

- **Cambiar de perfil o añadir uno:** toca la foto de perfil, arriba a la derecha, y después **Cambiar de perfil**. En la ventana que se abre está el botón **Añadir**.
- **Cambiar el nombre de un perfil o sus bibliotecas:** abre **Ajustes**. En la tarjeta de arriba están **Cambiar nombre del perfil** y **Elegir bibliotecas**.
- **Eliminar un perfil:** abre **Ajustes › Gestionar perfiles** y toca la papelera que está junto al perfil. Así se eliminan del iPhone los datos de inicio de sesión, los ajustes, los datos en caché y las descargas del perfil. En tu servidor no cambia nada.

El usuario y el servidor de un perfil no se pueden cambiar. Para otro usuario u otro servidor, añade un perfil.

Mosaik no tiene un botón para cerrar sesión. Para eliminar del iPhone los datos de inicio de sesión, elimina el perfil.

## Comprobar la conexión {#check-the-connection}

**Ajustes › Información del servidor** muestra si el servidor está conectado y de qué forma:

| Conexión | Significado |
| --- | --- |
| Red local | Directamente, en la misma red que el servidor. |
| Acceso remoto | Directamente, a través de internet. |
| Relay | Solo con Plex: a través del servicio Relay de Plex. Plex limita su ancho de banda, así que el vídeo puede entrecortarse o fallar. |

En la misma página:

- **Dirección personalizada**, para Plex: escribe la dirección del servidor si Mosaik no encuentra automáticamente una conexión directa. Mosaik prueba primero esta dirección y solo la conserva si responde el mismo servidor.
- **Dirección**, para Jellyfin: cámbiala si tu servidor tiene una nueva. Mosaik solo la conserva si responde el mismo servidor.
- **Volver a iniciar sesión:** inicia sesión de nuevo si el servidor rechaza los datos de inicio de sesión del perfil. Todos los datos del perfil se conservan.
- **Volver a conectar:** comprueba de nuevo la conexión.
