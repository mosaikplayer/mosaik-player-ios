---
title: Datenschutz und App-Sperre
description: Wie du ein Profil sperrst und was Mosaik auf dem iPhone speichert.
---

## Ein Profil sperren {#lock-a-profile}

Unter **Einstellungen › Datenschutz** lässt sich jedes Profil sperren. Diese drei Schalter sind anfangs ausgeschaltet.

| Einstellung | Funktion |
| --- | --- |
| Face ID oder Touch ID | Entsperrt das Profil mit dem Sensor des iPhones. |
| Code | Entsperrt das Profil mit einem Code aus 4 oder 6 Ziffern. |
| Sichtschutz im Hintergrund | Verbirgt den Inhalt der App im App-Umschalter. |

- Ist neben Face ID oder Touch ID auch ein Code eingeschaltet, fragt Mosaik nacheinander nach beidem.
- Die Sperre greift wieder, wenn du die App verlässt.
- Nach fünf falschen Codes lässt Mosaik dich vor dem nächsten Versuch warten, von 30 Sekunden bis zu 15 Minuten.

Ein vergessener Code lässt sich nicht zurücksetzen.
{: .note .warning}

Ohne den Code kannst du dieses Profil nicht mehr öffnen:

- **Wenn du ein anderes Profil öffnen kannst:** Tippe auf **Einstellungen › Profile verwalten › Profil hinzufügen** und richte ein neues Profil für dieselbe Person ein. Deine anderen Profile bleiben erhalten. **Profile auf diesem Gerät löschen** an derselben Stelle entfernt auch das gesperrte Profil.
- **Wenn sich Mosaik mit dem gesperrten Profil öffnet:** Lösche die App und installiere sie neu.

Löschst du alle Profile oder die App, werden alle Profile und ihre Downloads vom iPhone entfernt. Dein Server und seine Mediatheken sind davon nicht betroffen.

## Was auf dem iPhone bleibt {#what-stays-on-the-iphone}

- **Anmeldung:** Die Anmeldung jedes Profils liegt im Schlüsselbund von iOS, nur auf diesem Gerät. Sie wird nicht mit anderen Geräten synchronisiert.
- **Code:** Mosaik speichert einen geschützten Prüfwert, nicht den Code selbst.
- **Mediathek-Daten, Downloads und Einstellungen:** Sie sind für jedes Profil getrennt auf dem iPhone gespeichert. Siehe [Synchronisierung und Speicher](/de/docs/sync/).

Löschst du ein Profil, wird all das vom iPhone entfernt. Löschst du nur die App, kann die Anmeldung im Schlüsselbund von iOS erhalten bleiben. Mosaik verwendet sie nicht mehr.

## Was das iPhone verlässt {#what-leaves-the-iphone}

Mosaik verbindet sich mit Plex und mit den Plex-Servern, die du auswählst, oder bei einem Jellyfin-Profil nur mit der Adresse deines Jellyfin-Servers. Bei Plex kommen manche Trailer und Bilder von anderen Servern, auf die Plex verweist. Öffnest du ein Foto mit Aufnahmeort, sendet Mosaik den ungefähren Aufnahmeort an Apple Karten, um den Namen des Ortes anzuzeigen, und die Info zum Foto zeigt eine Karte der Umgebung. **Orte und Karten in Fotos** unter **Einstellungen › Datenschutz** schaltet beides aus.

Mosaik hat keine Analysefunktionen, keine Werbung und keinen Server des Entwicklers. In der [Datenschutzerklärung](/de/privacy/) steht mehr über deine Daten.

Verbindungen, die Mosaik selbst findet, sind verschlüsselt. Eine unverschlüsselte Verbindung wird nur verwendet, wenn du selbst eine solche Adresse eingibst, bei der Einrichtung oder unter **Einstellungen › Server-Info**, und sie bestätigst.
