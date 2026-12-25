---
title: Erste Schritte
description: Was du brauchst, wie du Mosaik mit Plex verbindest und wie Profile funktionieren.
---

## Was du brauchst {#what-you-need}

- Ein iPhone mit iOS 26 oder neuer. Mosaik läuft nur auf dem iPhone.
- Ein Plex-Konto.
- Einen Plex Media Server, auf den dieses Konto zugreifen kann, mit mindestens einer Film-, Serien-, Musik-, Foto- oder Videomediathek.

Mosaik ist eine unabhängige App. Sie steht in keiner Verbindung zu Plex und wird nicht von Plex unterstützt.

## Mit Plex verbinden {#connect-to-plex}

1. Öffne Mosaik und tippe auf **Mit Plex verbinden**.
2. Melde dich auf der Seite von Plex an, die sich in der App öffnet. Mosaik sieht dein Plex-Passwort nie.
3. Gehören zu deinem Konto Personen in Plex Home, wähle unter **Benutzer:in wählen** eine aus. Ist ihr Zugang geschützt, fragt Mosaik nach der 4-stelligen PIN.
4. Wähle unter **Plex-Server wählen** einen Server aus.
5. Unter **Mediatheken wählen** sind alle Mediatheken ausgewählt. Hebe die Auswahl bei denen auf, die du nicht möchtest, und tippe auf **Weiter**.
6. Gib dem Profil einen Namen und sichere es.

Wenn Mosaik zum ersten Mal einen Server in deinem Heimnetz anspricht, fragt iOS, ob die App das lokale Netzwerk nutzen darf. Erlaube es, damit sich Mosaik direkt mit dem Server verbinden kann.

Nach der Einrichtung beginnt Mosaik, die Mediathek-Daten auf das iPhone zu kopieren. Bis dieser erste Sync abgeschlossen ist, können Filter und Suche unvollständig sein. Siehe [Synchronisierung und Speicher](/de/docs/sync/).

## Profile {#profiles}

Ein Profil gehört zu einer Person und einem Server in Plex und umfasst die Mediatheken, die du ausgewählt hast. Einstellungen, Anmeldung, Caches, Downloads, App-Sperre und Aussehen sind für jedes Profil getrennt. Du kannst mehrere Profile anlegen, auch für dieselbe Person und denselben Server.

- **Profil wechseln oder hinzufügen:** Tippe oben rechts auf das Profilbild und dann auf **Profil wechseln**. Dort gibt es auch die Taste **Hinzufügen**.
- **Profil umbenennen oder seine Mediatheken ändern:** Öffne die **Einstellungen**. Auf der Karte ganz oben findest du **Profilnamen ändern** und **Mediatheken wählen**.
- **Profil löschen:** **Einstellungen › Profile verwalten › Aktuelles Profil löschen**. Das entfernt die Anmeldung, die Einstellungen, die gespeicherten Daten und die Downloads des Profils vom iPhone. Dein Plex-Server wird nicht verändert.

Die Person und der Server eines Profils lassen sich nicht ändern. Lege für eine andere Person oder einen anderen Server ein weiteres Profil an.

Mosaik hat keine Taste zum Abmelden. Um eine Anmeldung vom iPhone zu entfernen, lösche das Profil.

## Verbindung prüfen {#check-the-connection}

**Einstellungen › Server-Info** zeigt, ob der Server verbunden ist und wie:

| Verbindung | Bedeutung |
| --- | --- |
| Lokal | Direkt im selben Netzwerk wie der Server. |
| Fernzugriff | Direkt über das Internet. |
| Relay | Über den Relay-Dienst von Plex. Plex begrenzt dessen Bandbreite, daher können Videos stocken oder gar nicht laufen. |

Auf derselben Seite:

- **Eigene Adresse:** Gib die Adresse des Servers ein, wenn Mosaik von selbst keine direkte Verbindung findet. Mosaik versucht es zuerst mit dieser Adresse und behält sie nur, wenn dort derselbe Server antwortet.
- **Erneut anmelden:** Melde dich noch einmal an, wenn der Server die Anmeldung des Profils ablehnt. Alle Daten des Profils bleiben erhalten.
- **Erneut verbinden:** Prüfe die Verbindung noch einmal.
