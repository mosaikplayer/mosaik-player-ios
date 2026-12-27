---
title: Support
layout: support
description: Fehler melden, Feedback senden oder den Entwickler erreichen.
faq_title: Häufige Fragen
faq:
  - q: Der Player meldet „Direct Play ist nicht verfügbar“. Was kann ich tun?
    a: "Mosaik startet ein Video von deinem Server mit der Originaldatei. Die Meldung nennt den Grund, warum das nicht ging. Filme, die auf mehrere Dateien verteilt sind, werden nicht unterstützt. **Videoqualität** hilft hier nicht, weil sich die Qualität erst ändern lässt, wenn ein Video läuft."
  - q: Das Video stockt oder startet unterwegs nicht.
    a: "Öffne **Einstellungen › Server-Info**. Bei Plex hat eine Verbindung über **Relay** nur eine begrenzte Bandbreite: Richte auf deinem Plex-Server den Fernzugriff ein oder trage unter **Eigene Adresse** die Adresse des Servers ein. Bei beiden Arten von Servern hilft bei einer langsamen Verbindung eine niedrigere **Videoqualität** im Player."
  - q: Filter oder Suche finden nicht alles.
    a: "Beide nutzen die Mediathek-Daten auf dem iPhone. Öffne **Einstellungen › Mediathek-Sync › Metadaten-Sync** und prüfe, ob ein Sync abgeschlossen ist, oder tippe auf **Jetzt starten**."
  - q: Mosaik findet meinen Server zu Hause nicht.
    a: "Prüfe, ob Mosaik das lokale Netzwerk nutzen darf: iOS-**Einstellungen › Datenschutz & Sicherheit › Lokales Netzwerk**. Wird der Server trotzdem nicht gefunden und hast du schon ein Profil, trage seine Adresse unter **Einstellungen › Server-Info** ein: bei Plex unter **Eigene Adresse**, bei Jellyfin unter **Adresse**."
  - q: Ich habe den Code eines Profils vergessen.
    a: "Ein Code lässt sich nicht zurücksetzen. Wenn du ein anderes Profil öffnen kannst, lege unter **Einstellungen › Profile verwalten › Profil hinzufügen** ein neues Profil für dieselbe Person an. Öffnet sich Mosaik mit dem gesperrten Profil, lösche die App und installiere sie neu. Das entfernt alle Profile und ihre Downloads vom iPhone. Siehe [Datenschutz und App-Sperre](/de/docs/privacy-lock/)."
  - q: Wie melde ich mich ab?
    a: "Lösche das Profil unter **Einstellungen › Profile verwalten**. Das entfernt die Anmeldung, die Einstellungen, die gespeicherten Daten und die Downloads vom iPhone."
---

## Fehler melden oder Feedback senden

Nutze die Formulare im [Issue-Tracker](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). Du brauchst dafür ein kostenloses GitHub-Konto. Fragen und Ideen passen gut in die [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions). Du kannst auf Deutsch oder Englisch schreiben.

Eine gute Fehlermeldung enthält:

- was du getan hast, was passiert ist und was du erwartet hast;
- App-Version und Build (in Mosaik unter **Einstellungen › Über Mosaik**), deine iOS-Version und dein iPhone-Modell;
- bei Problemen mit der Wiedergabe: die Art der Datei (Container, Video- und Audioformat, Auflösung) und ob es bei jeder Datei passiert oder nur bei einigen.

## Was du nie veröffentlichen solltest

Issues und Discussions sind öffentlich. Veröffentliche keine Zugangstokens, Passwörter, Serveradressen oder E-Mail-Adressen von Konten und keine Screenshots, die so etwas zeigen.

## Anderer Kontakt

Wenn du GitHub nicht nutzen kannst, schreib an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Für Sicherheitsprobleme gilt die [Security Policy](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik ist eine unabhängige App und steht in keiner Verbindung zu Plex oder zum Jellyfin-Projekt. Bei Problemen mit deinem Server oder Konto hilft der [Support von Plex](https://support.plex.tv/) oder die [Hilfeseite von Jellyfin](https://jellyfin.org/contact/).
