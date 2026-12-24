---
title: Support
layout: support
description: How to report a bug, send feedback, or reach the developer.
heading: false
lang: de
faq_de:
  - q: Das Video stockt oder startet unterwegs nicht.
    a: "Öffne **Einstellungen › Server-Info**. Steht dort **Relay**, begrenzt Plex die Bandbreite. Richte auf deinem Plex-Server den Fernzugriff ein oder trage unter **Eigene Adresse** die Adresse des Servers ein."
  - q: Filter oder Suche finden nicht alles.
    a: "Beide nutzen die Mediathek-Daten auf dem iPhone. Öffne **Einstellungen › Mediathek-Sync › Metadaten-Sync** und prüfe, ob ein Sync abgeschlossen ist, oder tippe auf **Jetzt starten**."
  - q: Mosaik findet meinen Server zu Hause nicht.
    a: "Prüfe, ob Mosaik das lokale Netzwerk nutzen darf: iOS-**Einstellungen › Datenschutz & Sicherheit › Lokales Netzwerk**. Wird der Server trotzdem nicht gefunden, trage seine Adresse unter **Einstellungen › Server-Info › Eigene Adresse** ein."
  - q: Ich habe den Code eines Profils vergessen.
    a: "Ein Code lässt sich nicht zurücksetzen. Lösche das Profil und richte es neu ein."
  - q: Wie melde ich mich ab?
    a: "Lösche das Profil unter **Einstellungen › Profile verwalten**. Das entfernt die Anmeldung und die gespeicherten Daten vom iPhone."
faq_en:
  - q: The player says "Direct Play unavailable". What can I do?
    a: "Mosaik starts every video with the original file. The message names the reason why that did not work. A movie split into several files is not supported. Once a video plays, **Video Quality** in the player's **…** menu can let your server convert it to a lower quality."
  - q: Video stutters or does not start when I am away from home.
    a: "Open **Settings › Server Info**. If the connection is **Relay**, Plex limits its bandwidth. Set up remote access on your Plex server, or enter the server's address under **Custom Address**."
  - q: Filters or search miss items.
    a: "They use the library data on the iPhone. Open **Settings › Library Sync › Metadata Sync** and check that a sync has finished, or tap **Run Now**."
  - q: Mosaik does not find my server at home.
    a: "Check that Mosaik may use the local network: iOS **Settings › Privacy & Security › Local Network**. If the server is still not found, enter its address under **Settings › Server Info › Custom Address**."
  - q: I forgot the passcode of a profile.
    a: "A passcode cannot be reset. Delete the profile and set it up again. See [Privacy and app lock](/docs/privacy-lock/)."
  - q: How do I sign out?
    a: "Delete the profile under **Settings › Manage Profiles**. This removes its sign-in and cached data from the iPhone."
---

# Support {#deutsch}

[Deutsch](#deutsch) · [English](#english)

Fehler melden, Feedback senden oder den Entwickler erreichen.

## Fehler melden oder Feedback senden

Nutze die Formulare im [Issue-Tracker](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). Du brauchst dafür ein kostenloses GitHub-Konto. Fragen und Ideen passen gut in die [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions). Du kannst auf Deutsch oder Englisch schreiben.

Eine gute Fehlermeldung enthält:

- was du getan hast, was passiert ist und was du erwartet hast;
- App-Version und Build (in Mosaik unter **Einstellungen › Über Mosaik**), deine iOS-Version und dein iPhone-Modell;
- bei Problemen mit der Wiedergabe: die Art der Datei (Container, Video- und Audioformat, Auflösung) und ob es bei jeder Datei passiert oder nur bei einigen.

## Was du nie veröffentlichen solltest

Issues und Discussions sind öffentlich. Veröffentliche keine Plex-Tokens, Passwörter, Serveradressen oder E-Mail-Adressen von Konten und keine Screenshots, die so etwas zeigen.

## Anderer Kontakt

Wenn du GitHub nicht nutzen kannst, schreib an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Für Sicherheitsprobleme gilt die [Security Policy](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik ist eine unabhängige App und steht in keiner Verbindung zu Plex. Bei Problemen mit deinem Plex-Server oder Plex-Konto hilft der [Support von Plex](https://support.plex.tv/).

## Häufige Fragen

{% include theme/faq.html items=page.faq_de %}

---

<div class="prose" lang="en" markdown="1">

# Support {#english}

[Deutsch](#deutsch) · [English](#english)

How to report a bug, send feedback, or reach the developer.

## Report a bug or send feedback

Use the forms in the [issue tracker](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). You need a free GitHub account. For questions and ideas, use [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions).

A good bug report says:

- what you did, what happened, and what you expected;
- the app version and build (shown in TestFlight or in iOS Settings), your iOS version and iPhone model;
- for playback problems: the kind of file (container, video and audio format, resolution) and whether it happens with every file or only some.

## What never to post

Issues and discussions are public. Do not post Plex tokens, passwords, server addresses, account email addresses, or screenshots that show them.

## Other contact

If you cannot use GitHub, write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Security problems: see the [security policy](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik is an independent app and is not affiliated with Plex. For problems with your Plex server or Plex account, use [Plex support](https://support.plex.tv/).

## Common questions

{% include theme/faq.html items=page.faq_en %}

</div>
