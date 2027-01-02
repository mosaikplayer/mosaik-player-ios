---
title: Privacidad y bloqueo de la app
description: Cómo bloquear un perfil y qué guarda Mosaik en el iPhone.
---

## Bloquear un perfil {#lock-a-profile}

En **Ajustes › Privacidad** puedes bloquear cada perfil. Al principio, estas tres opciones están desactivadas.

| Ajuste | Función |
| --- | --- |
| Face ID o Touch ID | Desbloquea el perfil con el sensor del iPhone. |
| Código | Desbloquea el perfil con un código de 4 o 6 dígitos. |
| Difuminar la app en segundo plano | Oculta el contenido de la app en el selector de apps. |

- Si activas Face ID o Touch ID y también el código, Mosaik pide las dos cosas, una después de la otra.
- El bloqueo vuelve a activarse cuando sales de la app.
- Después de cinco códigos incorrectos, Mosaik te hace esperar antes del siguiente intento, desde 30 segundos hasta 15 minutos.

Un código olvidado no se puede restablecer.
{: .note .warning}

Sin el código no puedes volver a abrir este perfil:

- **Si puedes abrir otro perfil:** toca **Ajustes › Gestionar perfiles › Añadir perfil** y configura un perfil nuevo para el mismo usuario. Tus otros perfiles se conservan. **Eliminar perfiles de este dispositivo**, en el mismo lugar, elimina también el perfil bloqueado.
- **Si Mosaik se abre con el perfil bloqueado:** elimina la app y vuelve a instalarla.

Si eliminas todos los perfiles o la app, se eliminan del iPhone todos los perfiles y sus descargas. Tu servidor y sus bibliotecas no se ven afectados.

## Qué se queda en el iPhone {#what-stays-on-the-iphone}

- **Inicio de sesión:** los datos de inicio de sesión de cada perfil se guardan en el llavero de iOS, solo en este dispositivo. No se sincronizan con otros dispositivos.
- **Código:** Mosaik guarda un valor de comprobación protegido, no el código en sí.
- **Datos de la biblioteca, descargas y ajustes:** se guardan en el iPhone por separado para cada perfil. Consulta [Sincronización y almacenamiento](/es/docs/sync/).

Cuando eliminas un perfil, todo esto se elimina del iPhone. Si eliminas solo la app, iOS puede conservar los datos de inicio de sesión en su llavero. Mosaik no vuelve a usarlos.

## Qué sale del iPhone {#what-leaves-the-iphone}

Mosaik se conecta con Plex y con los servidores Plex que elijas o, en un perfil de Jellyfin, solo con la dirección de tu servidor Jellyfin. Con Plex, algunos tráileres y algunas imágenes se cargan desde otros servidores a los que remite Plex. Cuando abres una foto con ubicación, Mosaik envía la ubicación aproximada a Mapas de Apple para mostrar el nombre del lugar, y la información de la foto muestra un mapa de la zona. **Lugares y mapas de las fotos**, en **Ajustes › Privacidad**, permite desactivar ambas cosas.

Mosaik no contiene funciones de análisis ni publicidad y no usa ningún servidor del desarrollador. En la [política de privacidad](/es/privacy/) encontrarás más información sobre tus datos.

Las conexiones que Mosaik encuentra automáticamente están cifradas. Solo se usa una conexión sin cifrar si escribes tú una dirección de ese tipo, durante la configuración o en **Ajustes › Información del servidor**, y lo confirmas.
