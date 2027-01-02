---
title: Política de privacidad
---

Solo el [texto alemán](/de/privacy/) es jurídicamente vinculante. La versión española es una traducción.

Última actualización: 2 de enero de 2027

Esta política de privacidad se aplica a la app Mosaik para iOS, a este sitio web y a los medios de contacto con el desarrollador. Con Mosaik puedes ver y escuchar los contenidos de tu propio Plex Media Server o servidor Jellyfin.

## 1. Responsable del tratamiento

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Alemania<br>
Correo electrónico: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

No se ha designado un delegado de protección de datos, porque la ley no lo exige.

## 2. Resumen

Mosaik no contiene funciones de análisis, de seguimiento ni de publicidad y no usa ningún servidor del desarrollador. La app no envía ningún dato al desarrollador. Se conecta con Plex y con los servidores Plex que elijas, o con el servidor Jellyfin cuya dirección escribas. Carga algunas imágenes y algunos vídeos desde otros servidores a los que remite Plex o tu servidor Plex. Cuando abres una foto que tiene guardado el lugar donde se tomó, la app pide a Apple el nombre de ese lugar y un mapa; puedes desactivarlo (sección 4). Cuando tu iPhone tiene la sesión de iCloud iniciada, la app lee la lista de perfiles que Mosaik guardó en tu iCloud; si activas la sincronización con iCloud en un perfil, ese perfil y sus ajustes se guardan en tu propio iCloud (sección 4). Este sitio web no usa cookies y no carga contenidos de terceros. El sitio web guarda un valor en tu navegador solo si eliges tú el aspecto claro o el oscuro, o un idioma (sección 3).

El desarrollador solo recibe datos personales si le escribes, si informas de un problema en GitHub o si pruebas la app con TestFlight (secciones 5 a 7).

## 3. Este sitio web

Este sitio web está alojado en GitHub Pages, un servicio de GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, EE. UU. Cuando abres una página, GitHub trata los datos técnicamente necesarios, en particular tu dirección IP, la fecha y la hora, la página solicitada e información sobre tu navegador. GitHub indica que guarda la dirección IP por motivos de seguridad.

La base jurídica es el artículo 6, apartado 1, letra f), del Reglamento General de Protección de Datos de la Unión Europea (RGPD). El interés legítimo consiste en ofrecer las páginas de forma segura y fiable. El desarrollador no tiene acceso a estos registros. La transferencia de datos a los Estados Unidos se basa en la decisión de adecuación de la Comisión Europea relativa al Marco de Privacidad de Datos UE-EE. UU., o “EU-U.S. Data Privacy Framework” (artículo 45 del RGPD); GitHub está certificado conforme a este marco. Más información y plazos de conservación: [declaración de privacidad de GitHub](https://docs.github.com/es/site-policy/privacy-policies/github-general-privacy-statement).

### Aspecto claro y oscuro

Si no haces nada, el sitio web sigue el ajuste de tu dispositivo y no guarda nada. Si eliges tú el aspecto con el botón de la cabecera, el sitio web guarda esta elección en el almacenamiento local de tu navegador (`localStorage`), con la clave `theme` y el valor `light` o `dark`, para mantenerla en las páginas siguientes y en visitas posteriores. El valor permanece en tu navegador. No se transmite ni a GitHub ni al desarrollador y no contiene ningún identificador.

Guardar este valor está permitido sin consentimiento en virtud del artículo 25, apartado 2, punto 2, de la ley alemana de protección de datos en las telecomunicaciones y los servicios digitales (TDDDG), porque es estrictamente necesario para ofrecer el aspecto que has solicitado expresamente. Para eliminarlo, borra los datos de este sitio web en tu navegador.

### Idioma del sitio web

Si no haces nada, la página de inicio se abre en el primer idioma de los ajustes de tu navegador en el que está disponible el sitio web o, si no hay ninguno, en inglés. Si vienes de otra página de este sitio web, la página de inicio no cambia de idioma; para saberlo, comprueba desde qué página llegas. El sitio web evalúa esta información solo en tu navegador y no guarda nada al hacerlo. Si eliges tú un idioma en el menú “Idioma” de la cabecera o del pie de página, el sitio web guarda esta elección en el almacenamiento local de tu navegador (`localStorage`), con la clave `language` y el valor `de`, `en`, `es`, `fr` o `pt-BR`, para que la página de inicio se abra también en ese idioma en visitas posteriores. El valor guardado permanece en tu navegador. No se transmite ni a GitHub ni al desarrollador y no contiene ningún identificador.

Guardar este valor también está permitido sin consentimiento en virtud del artículo 25, apartado 2, punto 2, de la TDDDG, porque es estrictamente necesario para ofrecer el idioma que has solicitado expresamente. Para eliminarlo, borra los datos de este sitio web en tu navegador.

## 4. La app

### Datos que envía la app

- **Inicio de sesión en Plex.** Para iniciar sesión, la app contacta con Plex (`plex.tv`, `clients.plex.tv`) y abre la página de inicio de sesión de Plex (`app.plex.tv`). Plex recibe lo que suele enviar una app cliente de Plex: un identificador de cliente generado al azar, el nombre y la versión de la app, el tipo de dispositivo (iPhone) y el sistema operativo (iOS). Tu contraseña de Plex la escribes solo en la página de Plex; Mosaik no la ve nunca. El PIN de un usuario protegido de Plex Home lo escribes en Mosaik; la app lo envía a Plex y no lo guarda.
- **Conexión con Plex.** Después de iniciar sesión, la app usa tu token de acceso de Plex para pedir a Plex la lista de usuarios y servidores de tu cuenta. Más adelante vuelve a pedir la información de tu usuario de Plex y de los servidores, por ejemplo cuando abres la app o cambias de red. También pide a Plex tu dirección IP, para saber si estás en la misma red que tu servidor.
- **Tus servidores Plex.** La app envía solicitudes a los servidores Plex Media Server que elijas, para mostrar y sincronizar las bibliotecas, reproducir y descargar contenidos y guardar la posición de reproducción, el estado de reproducción (visto o no visto), las puntuaciones, los favoritos, las playlists, las colecciones y la elección de la pista de audio y de los subtítulos. La sincronización también se realiza en segundo plano. Los servidores reciben tu token de acceso de Plex, el identificador de cliente, el nombre y la versión de la app, el tipo de dispositivo y la versión de iOS y, durante la reproducción, también datos técnicos como el tiempo de carga y el tipo de conexión de red. Estos servidores los gestionas tú o la persona que los comparte contigo. Si no se puede acceder directamente a un servidor, la conexión puede pasar por el servicio Relay de Plex.
- **Tu servidor Jellyfin.** Si creas un perfil para un servidor Jellyfin, la app se conecta solo con la dirección que escribas; Plex no interviene. Para iniciar sesión, envía tu nombre de usuario y tu contraseña a ese servidor y no guarda la contraseña. Con la conexión rápida (Quick Connect) envía, en lugar de la contraseña, un identificador asociado al código que se muestra. El servidor recibe además el nombre y la versión de la app, el tipo de dispositivo (“iPhone”), datos sobre la versión de iOS, un identificador aleatorio para cada perfil y, después de iniciar sesión, el token de acceso que él mismo ha emitido. La app le envía solicitudes para mostrar y sincronizar las bibliotecas, también en segundo plano, y para reproducir y descargar contenidos. Durante la reproducción le comunica qué formatos de vídeo puede reproducir tu dispositivo, qué se reproduce, en qué posición, si la reproducción está en pausa y qué pista de audio y qué subtítulos se han elegido. Cuando cambias el estado de reproducción (visto o no visto), los favoritos, las playlists o las colecciones, envía también esos cambios y los nombres que pones. El servidor lo gestionas tú o la persona que te da acceso. Si su dirección no está cifrada (`http://`), otras personas en las redes por las que pasa la conexión pueden leer estos datos, incluida la contraseña; la app te pregunta antes de usar una dirección así.
- **Imágenes, tráileres y extras de Plex.** La app carga los pósteres, las demás imágenes y los vídeos desde tu servidor Plex. Algunas direcciones que proporciona el servidor remiten a otros servidores, por ejemplo a los servidores de imágenes de Plex o al proveedor de un tráiler; en ese caso, la app carga esas imágenes y esos vídeos desde allí. El otro servidor sabe qué se ha solicitado, pero no recibe ni tu token de acceso de Plex ni el identificador de cliente. Lo mismo ocurre con las fotos de perfil de usuarios de Plex que no están alojadas en Plex.
- **Nombres de lugares y mapas de Apple.** La app muestra el nombre del lugar donde se tomó una foto. Para ello envía al servicio de mapas de Apple la ubicación guardada en la foto, redondeada a un kilómetro aproximadamente, en cuanto abres la foto. No se envía nada de las fotos que no abres o que solo pasas rápidamente. Cuando abres la información de la foto o el mapa a pantalla completa, la app carga de Apple la parte del mapa situada alrededor del lugar exacto donde se tomó la foto; de este modo, Apple sabe qué zona se muestra. Puedes desactivar ambas funciones en **Ajustes › Privacidad › Lugares y mapas de las fotos**. La app no envía a Apple la foto, ni el nombre del archivo, ni tus datos de inicio de sesión en Plex o Jellyfin, ni la ubicación de tu dispositivo.
- **Sincronización con iCloud.** La sincronización con iCloud es un ajuste de cada perfil, **Sincronizar este perfil con iCloud**, en **Ajustes**. Está desactivada hasta que la activas; un perfil que configuras desde iCloud empieza con ella activada. Cuando tu iPhone tiene la sesión de iCloud iniciada, la app lee la lista de perfiles que Mosaik guardó en tu iCloud para poder ofrecértelos; no guarda allí ningún perfil ni ningún ajuste antes de que la sincronización con iCloud esté activada en un perfil. Mientras la sincronización con iCloud está activada en un perfil, la app guarda ese perfil y sus ajustes en tu propio iCloud, en Apple, para que aparezcan en tus otros dispositivos que usan la misma cuenta de Apple. De cada perfil se guardan su nombre, tu nombre de usuario en el servidor, los identificadores del usuario y del servidor, los identificadores de las bibliotecas que muestra el perfil y, en un servidor Jellyfin, sus direcciones; estos datos se guardan cifrados en tu base de datos privada de iCloud. Los ajustes son el aspecto de la app, el orden de las pestañas, los criterios de orden y los ajustes de reproducción, del difuminado de la app en segundo plano, de los lugares de las fotos, de la sincronización de la biblioteca con sus límites de caché y de las descargas. Las contraseñas, los PIN, los tokens de acceso, el bloqueo de la app y las direcciones de los servidores Plex nunca forman parte de ello; inicias sesión una vez en cada dispositivo. El desarrollador no tiene acceso a estos datos. **Ajustes › Gestionar perfiles** muestra qué perfiles de este dispositivo se sincronizan y qué perfiles de tu iCloud no están en este dispositivo. Si desactivas la sincronización con iCloud en un perfil, lo que ya está guardado sigue en tu iCloud. Lo eliminas de allí con **Eliminar todos los perfiles de iCloud**, que elimina todo lo que Mosaik guardó en tu iCloud y conserva los perfiles en tus dispositivos, con **Eliminar de este dispositivo y de iCloud**, que la app ofrece cuando eliminas un perfil con la sincronización con iCloud activada o eliges **Eliminar perfiles de este dispositivo**, con **Eliminar de iCloud** en un perfil que no está en este dispositivo, o en los ajustes de iCloud de tu iPhone.

Estos datos circulan entre tu dispositivo y los servicios y servidores mencionados; el desarrollador no los recibe. Cada uno de estos servicios y servidores recibe también tu dirección IP. Quienes los gestionan son responsables del tratamiento que hacen después; en el caso de Apple, el responsable dentro del Espacio Económico Europeo es Apple Distribution International Limited, en Irlanda. Plex y Apple también pueden tratar datos en los Estados Unidos. En sus declaraciones explican con qué base lo hacen y durante cuánto tiempo conservan los datos: [política de privacidad de Plex](https://www.plex.tv/about/privacy-legal/) (en inglés), [Mapas de Apple y la privacidad](https://www.apple.com/legal/privacy/data/es/apple-maps/) y [política de privacidad de Apple](https://www.apple.com/legal/privacy/es/).

En la medida en que el desarrollador sea responsable de estos envíos de datos, estos se basan en el artículo 6, apartado 1, letra b), del RGPD, porque las funciones que usas los requieren. Para el envío a Apple se aplica el artículo 6, apartado 1, letra f), del RGPD; el interés legítimo consiste en mostrar el lugar donde se tomó la foto abierta.

### Datos en tu dispositivo

- En el llavero de iOS: tus datos de inicio de sesión en Plex o Jellyfin (los tokens de acceso de cada perfil), el identificador de cliente generado al azar, un identificador aleatorio propio para cada perfil de Jellyfin y el código de bloqueo de la app, si creas uno. El código solo se guarda de forma protegida.
- Los ajustes y los perfiles, incluidos el nombre del usuario de Plex o Jellyfin y el nombre y las direcciones del servidor.
- Las películas, los episodios y otros vídeos que descargas, con sus subtítulos, imágenes y metadatos.
- La posición de reproducción, la elección de la pista de audio y de los subtítulos y los cambios en el estado de reproducción que aún no se han enviado a tu servidor.
- Las letras de las canciones y las cachés con datos de las bibliotecas, imágenes y vistas previas de vídeo. Los datos de las bibliotecas incluyen también el estado de reproducción y las puntuaciones y, en el caso de las fotos, la fecha y la hora en que se tomaron, los datos de la cámara y el lugar.

En tu dispositivo, la app guarda y lee información solo para ofrecerte las funciones que usas (artículo 25, apartado 2, punto 2, de la TDDDG). El desarrollador no recibe estos datos. Si haces una copia de seguridad de tu iPhone, esta contiene los ajustes de la app, incluidos el nombre del usuario de Plex o Jellyfin y las direcciones del servidor, pero ningún vídeo descargado.

Puedes borrar las cachés en los ajustes de la app. Cuando eliminas un perfil, la app elimina del dispositivo los datos de inicio de sesión, los ajustes, las descargas y las cachés de ese perfil. En un perfil con la sincronización con iCloud activada, también puedes eliminar de este dispositivo solo su inicio de sesión y conservar sus datos (**Cerrar sesión en este dispositivo**); si no, no hay una función aparte para cerrar sesión. En un perfil de Jellyfin, la app cierra también la sesión en el servidor si puede conectarse con él. Las cookies de la página de inicio de sesión de Plex pueden permanecer hasta que elimines la app.

Cuando eliminas la app, iOS elimina los archivos y los ajustes de la app, pero algunos datos pueden permanecer en el llavero. Si vuelves a instalar Mosaik más adelante, la app elimina los datos de inicio de sesión antiguos la primera vez que se abre. Para que tus datos de inicio de sesión desaparezcan del dispositivo de inmediato, elimina primero todos los perfiles en **Ajustes › Gestionar perfiles** y después la app; así, como máximo queda el identificador de cliente generado al azar. El acceso en sí sigue siendo válido en Plex hasta que lo revoques en tu cuenta de Plex. En un servidor Jellyfin termina cuando eliminas el perfil; si en ese momento no se podía acceder al servidor, su administrador puede eliminar el acceso en “Dispositivos”.

### Permisos

- **Face ID** (Touch ID en algunos iPhone) desbloquea un perfil si activas el bloqueo de la app para ese perfil. La comprobación la realiza iOS; la app no recibe datos biométricos, solo el resultado.
- **El acceso a la red local** permite a la app conectarse directamente con un servidor Plex o Jellyfin de tu red.

La app no accede a la ubicación, la cámara, el micrófono ni las fotos de tu iPhone.

## 5. TestFlight

Si pruebas Mosaik con TestFlight, el responsable de este servicio es Apple; se aplican las condiciones y la política de privacidad de Apple. Apple pone a disposición del desarrollador informes de fallos, información de uso (por ejemplo, instalaciones y sesiones) y los comentarios que envías, incluidas las capturas de pantalla y el nombre o la dirección de correo electrónico que te identifican en TestFlight.

El desarrollador usa estos datos solo para encontrar y corregir errores de la app. La base jurídica es el artículo 6, apartado 1, letra f), del RGPD; el interés legítimo consiste en ofrecer una app sin errores. Los datos se usan solo durante el tiempo necesario para ello.

## 6. Contacto por correo electrónico

Si escribes a [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), tu dirección y tu mensaje se usan solo para responder a tu consulta. La base jurídica es el artículo 6, apartado 1, letra b), del RGPD en la medida en que la consulta se refiera al uso de la app; en los demás casos, el artículo 6, apartado 1, letra f), del RGPD (interés en responder a las consultas). Los mensajes se eliminan cuando la consulta está resuelta, salvo que la ley obligue a conservarlos.

El buzón de correo lo aloja Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Alemania (mailbox.org), como encargado del tratamiento conforme al artículo 28 del RGPD.

## 7. Mensajes en GitHub

Los informes de errores, los comentarios y las preguntas se atienden en un [repositorio público de GitHub](https://github.com/mosaikplayer/mosaik-player-ios). Lo que escribas allí es público. Tu cuenta de GitHub y el tratamiento que realiza GitHub se rigen por la [declaración de privacidad de GitHub](https://docs.github.com/es/site-policy/privacy-policies/github-general-privacy-statement). El desarrollador lee, responde y modera los mensajes; la base jurídica es el artículo 6, apartado 1, letra f), del RGPD (interés en atender los mensajes). No publiques allí tokens de acceso, direcciones de servidores ni otros datos personales; esa información se elimina en cuanto se detecta.

## 8. Tus derechos

Frente al responsable del tratamiento tienes derecho de acceso (artículo 15 del RGPD), de rectificación (artículo 16), de supresión (artículo 17), a la limitación del tratamiento (artículo 18) y a la portabilidad de los datos (artículo 20). Para ejercer estos derechos, escribe a la dirección indicada arriba. Para los datos que están en poder de Plex, Apple o GitHub, dirígete a esas empresas; para los datos de un servidor Plex o Jellyfin que alguien comparte contigo, dirígete a esa persona.

**Derecho de oposición (artículo 21 del RGPD):** cuando un tratamiento se basa en el artículo 6, apartado 1, letra f), del RGPD, puedes oponerte a él en cualquier momento por motivos relacionados con tu situación particular. Para oponerte a que se pidan a Apple nombres de lugares y mapas, desactiva esta función en los ajustes de la app.

También tienes derecho a presentar una reclamación ante una autoridad de control de protección de datos (artículo 77 del RGPD), en particular en el Estado miembro de la UE en el que tengas tu residencia habitual. La autoridad competente para el responsable del tratamiento es el [comisionado de protección de datos y libertad de información del estado federado de Baden-Wurtemberg](https://www.baden-wuerttemberg.datenschutz.de/) (Landesbeauftragter für den Datenschutz und die Informationsfreiheit Baden-Württemberg, sitio web en alemán).

## 9. Otra información

- No tienes la obligación de facilitar datos personales. Sin embargo, si no inicias sesión en Plex o en un servidor Jellyfin, la app no puede reproducir tus contenidos.
- No se toman decisiones automatizadas ni se elaboran perfiles (artículo 22 del RGPD).
- Mosaik no se dirige a niños y no recoge a sabiendas datos de niños.

## 10. Cambios

Los cambios se publican en esta página con una nueva fecha de actualización. Las versiones anteriores se pueden seguir consultando en el [historial de la página](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/es/privacy.md), y las más antiguas, con todos los idiomas en una sola página, en el [historial de aquella página](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
