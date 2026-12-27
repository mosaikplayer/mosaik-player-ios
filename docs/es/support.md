---
title: Ayuda
layout: support
description: Informar de un problema, enviar comentarios o contactar con el desarrollador.
faq_title: Preguntas frecuentes
faq:
  - q: "El reproductor dice “Reproducción directa no disponible”. ¿Qué puedo hacer?"
    a: "Mosaik empieza a reproducir los vídeos de tu servidor con el archivo original. El mensaje indica por qué no funcionó. No se pueden reproducir películas divididas en varios archivos. Cuando aparece este mensaje, **Calidad de vídeo** no ayuda, porque solo se puede cambiar cuando un vídeo ya se está reproduciendo."
  - q: "El vídeo se entrecorta o no empieza cuando no estoy en casa."
    a: "Abre **Ajustes › Información del servidor**. Con Plex, una conexión **Relay** tiene un ancho de banda limitado: configura el acceso remoto en tu servidor Plex o escribe la dirección del servidor en **Dirección personalizada**. Con ambos tipos de servidor, elegir una **Calidad de vídeo** más baja en el reproductor ayuda cuando la conexión es lenta."
  - q: "La búsqueda o los filtros no lo encuentran todo."
    a: "Ambos usan los datos de la biblioteca guardados en el iPhone. Abre **Ajustes › Sincronización › Metadatos** y comprueba que haya terminado una sincronización, o toca **Iniciar ahora**."
  - q: "Mosaik no encuentra mi servidor en casa."
    a: "En los ajustes del iPhone, comprueba que Mosaik pueda usar la red local: **Privacidad y seguridad › Red local**. Si el servidor sigue sin aparecer y ya tienes un perfil, escribe su dirección en **Ajustes › Información del servidor**: en **Dirección personalizada** para Plex o en **Dirección** para Jellyfin."
  - q: "Olvidé el código de un perfil."
    a: "Un código no se puede restablecer. Si puedes abrir otro perfil, crea un perfil nuevo para el mismo usuario en **Ajustes › Gestionar perfiles › Añadir perfil**. Si Mosaik se abre con el perfil bloqueado, elimina la app y vuelve a instalarla. Así se eliminan del iPhone todos los perfiles y sus descargas. Consulta [Privacidad y bloqueo de la app](/es/docs/privacy-lock/)."
  - q: "¿Cómo cierro sesión?"
    a: "Elimina el perfil en **Ajustes › Gestionar perfiles**. Así se eliminan del iPhone los datos de inicio de sesión, los ajustes, los datos guardados y las descargas del perfil."
---

## Informar de un problema o enviar comentarios

Usa los formularios del [sistema de incidencias](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). Necesitas una cuenta gratuita de GitHub. Para preguntas e ideas, usa las [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions). Puedes escribir en español, inglés o alemán.

Un buen informe indica:

- qué hiciste, qué pasó y qué esperabas;
- la versión y el build de la app (en Mosaik, en **Ajustes › Acerca de Mosaik**), tu versión de iOS y tu modelo de iPhone;
- en caso de problemas de reproducción: el tipo de archivo (contenedor, formato de vídeo y de audio, resolución) y si el problema ocurre con todos los archivos o solo con algunos.

## Lo que nunca debes publicar

Las incidencias y las Discussions son públicas. No publiques tokens de acceso, contraseñas, direcciones de servidores ni direcciones de correo electrónico de cuentas, ni capturas de pantalla donde se vean estos datos.

## Otra forma de contacto

Si no puedes usar GitHub, escribe a [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Para problemas de seguridad, consulta la [política de seguridad](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik es una app independiente y no tiene ninguna relación con Plex ni con el proyecto Jellyfin. Para problemas con tu servidor o tu cuenta, consulta la [ayuda de Plex](https://support.plex.tv/) o la [página de ayuda de Jellyfin](https://jellyfin.org/contact/).
