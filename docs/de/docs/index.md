---
title: Erste Schritte
description: Was du brauchst, wie du Mosaik mit Plex oder Jellyfin verbindest und wie Profile funktionieren.
---

## Was du brauchst {#what-you-need}

- Ein iPhone mit iOS 26 oder neuer. Mosaik läuft nur auf dem iPhone.
- Für Plex: ein Plex-Konto und einen Plex Media Server, auf den dieses Konto zugreifen kann.
- Für Jellyfin: die Adresse eines Jellyfin-Servers ab Version 12 und ein Benutzerkonto darauf.
- Auf dem Server mindestens eine Mediathek mit Filmen, Serien, Musik, Fotos oder Videos.

Mosaik ist eine unabhängige App. Sie steht in keiner Verbindung zu Plex oder zum Jellyfin-Projekt und wird von keinem der beiden unterstützt.

## Mit Plex verbinden {#connect-to-plex}

1. Öffne Mosaik und tippe auf **Mit Plex verbinden**.
2. Melde dich auf der Seite von Plex an, die sich in der App öffnet. Mosaik sieht dein Plex-Passwort nie.
3. Gehören zu deinem Konto Personen in Plex Home, wähle unter **Benutzer:in wählen** eine aus. Ist ihr Zugang geschützt, fragt Mosaik nach der 4-stelligen PIN.
4. Wähle unter **Plex-Server wählen** einen Server aus.
5. Unter **Mediatheken wählen** sind alle Mediatheken ausgewählt. Hebe die Auswahl bei denen auf, die du nicht möchtest, und tippe auf **Weiter**.
6. Gib dem Profil einen Namen und sichere es.

## Mit Jellyfin verbinden {#connect-to-jellyfin}

1. Öffne Mosaik und tippe auf **Mit Jellyfin verbinden**.
2. Gib die Adresse deines Servers wie im Browser ein. `https://` wird ergänzt, wenn du nichts anderes eingibst. Für eine Verbindung ohne Verschlüsselung gib `http://` und den Port ein, meist 8096.
3. Melde dich mit deinem Benutzernamen und deinem Passwort an. Mosaik sendet das Passwort nur an deinen Server und speichert es nicht. Wenn dein Server es erlaubt, tippe stattdessen auf **Quick Connect verwenden** und gib den Code dort ein, wo du schon bei Jellyfin angemeldet bist.
4. Unter **Mediatheken wählen** sind alle Mediatheken ausgewählt. Hebe die Auswahl bei denen auf, die du nicht möchtest, und tippe auf **Weiter**.
5. Gib dem Profil einen Namen und sichere es.

Mosaik verwendet eine unverschlüsselte Adresse nur, wenn sie eine IP-Adresse oder ein Name in deinem Heimnetz ist, und erst, nachdem du das bestätigt hast. Andere im Netzwerk können dann dein Passwort mitlesen und sehen, was du abspielst.

## Nach der Einrichtung {#after-setup}

Wenn Mosaik zum ersten Mal einen Server in deinem Heimnetz anspricht, fragt iOS, ob die App das lokale Netzwerk nutzen darf. Erlaube es, damit sich Mosaik direkt mit dem Server verbinden kann.

Nach der Einrichtung beginnt Mosaik, die Mediathek-Daten auf das iPhone zu kopieren. Bis dieser erste Sync abgeschlossen ist, können Filter und Suche unvollständig sein. Siehe [Synchronisierung und Speicher](/de/docs/sync/).

## Profile {#profiles}

Ein Profil gehört zu einer Person und einem Server und umfasst die Mediatheken, die du ausgewählt hast. Einstellungen, Anmeldung, Caches, Downloads, App-Sperre und Aussehen sind für jedes Profil getrennt. Du kannst mehrere Profile anlegen, auch für dieselbe Person und denselben Server.

- **Profil wechseln oder hinzufügen:** Tippe oben rechts auf das Profilbild und dann auf **Profil wechseln**. Dort gibt es auch die Taste **Hinzufügen**.
- **Profil umbenennen oder seine Mediatheken ändern:** Öffne die **Einstellungen**. Auf der Karte ganz oben findest du **Profilnamen ändern** und **Mediatheken wählen**.
- **Profil löschen:** Öffne **Einstellungen › Profile verwalten** und tippe auf den Papierkorb neben dem Profil. Das entfernt die Anmeldung, die Einstellungen, die gespeicherten Daten und die Downloads des Profils vom iPhone. Dein Server wird nicht verändert.

Die Person und der Server eines Profils lassen sich nicht ändern. Lege für eine andere Person oder einen anderen Server ein weiteres Profil an.

Mosaik hat keine Taste zum Abmelden. Um eine Anmeldung vom iPhone zu entfernen, lösche das Profil.

## Verbindung prüfen {#check-the-connection}

**Einstellungen › Server-Info** zeigt, ob der Server verbunden ist und wie:

| Verbindung | Bedeutung |
| --- | --- |
| Lokal | Direkt im selben Netzwerk wie der Server. |
| Fernzugriff | Direkt über das Internet. |
| Relay | Nur bei Plex: über den Relay-Dienst von Plex. Plex begrenzt dessen Bandbreite, daher können Videos stocken oder gar nicht laufen. |

Auf derselben Seite:

- **Eigene Adresse**, bei Plex: Gib die Adresse des Servers ein, wenn Mosaik von selbst keine direkte Verbindung findet. Mosaik versucht es zuerst mit dieser Adresse und behält sie nur, wenn dort derselbe Server antwortet.
- **Adresse**, bei Jellyfin: Ändere sie, wenn dein Server eine neue hat. Mosaik behält sie nur, wenn dort derselbe Server antwortet.
- **Erneut anmelden:** Melde dich noch einmal an, wenn der Server die Anmeldung des Profils ablehnt. Alle Daten des Profils bleiben erhalten.
- **Erneut verbinden:** Prüfe die Verbindung noch einmal.
