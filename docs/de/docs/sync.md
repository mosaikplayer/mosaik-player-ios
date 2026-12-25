---
title: Synchronisierung und Speicher
description: Was Mosaik auf das iPhone kopiert, wie du Videos lädst und wie du den belegten Speicher begrenzt oder freigibst.
---

Mosaik speichert eine Kopie deiner Mediathek-Daten auf dem iPhone. Dadurch reagieren Kachelansicht, Filter und Suche schnell, und du kannst dich auch dann umsehen, wenn der Server nicht erreichbar ist. Die Synchronisierung kopiert keine Videos, keine Musik und keine Fotos. Um Videos ohne den Server anzusehen, [lade](#downloads) sie.

## Was synchronisiert wird {#what-is-synced}

| Vorgang | Funktion |
| --- | --- |
| Metadaten-Sync | Kopiert Titel, Beschreibungen, Besetzung und andere Daten der Mediathek. Filter, Suche und „Personen“ brauchen diese Daten. |
| Bilder-Sync | Lädt Poster und andere Bilder für Filme, Serien und Videos im Voraus. |
| Balkenerkennung | Prüft Videos auf schwarze Balken, die im Bild gespeichert sind, damit der Player sie weglassen kann. |

## Wann synchronisiert wird {#when-it-runs}

- **Nach der Einrichtung:** Der Metadaten-Sync startet sofort.
- **Von selbst:** Einmal am Tag zu einer Zeit, die iOS wählt, während das iPhone aufgeladen wird und online ist. Zuerst läuft der Metadaten-Sync, danach folgen Bilder-Sync und Balkenerkennung. Unter **Einstellungen › Mediathek-Sync** schaltest du mit den drei Schaltern unter **Geplanter Sync** jeden Vorgang ein oder aus. Anfangs sind alle eingeschaltet.
- **Von Hand:** Öffne einen Vorgang unter **Sync-Vorgänge** und tippe auf **Jetzt starten**. Die Seite zeigt den Fortschritt und die letzten Durchläufe. **Abbrechen** beendet einen Durchlauf.
- **Für die Mediatheken, die du gerade ansiehst:** Ziehe in der Mediathek nach unten. Das startet nur den Metadaten-Sync. Unter „Fotos“ gilt er für alle Fotomediatheken.

## Downloads {#downloads}

Du kannst Filme, Folgen, ganze Staffeln und die Videos im Tab „Videos“ laden und ohne den Server abspielen. Musik und Fotos lassen sich nicht laden.

1. Tippe auf einen Film, eine Folge oder ein Video, um die Details zu öffnen, und dann im Menü **…** auf **Laden**. Bei einer Staffel heißt der Eintrag **Staffel laden**. Auch im Menü **…** des Players gibt es **Laden**.
2. Wähle eine Qualität. Die Liste zeigt zu jeder die Größe.

| Qualität | Was du bekommst |
| --- | --- |
| **Original** | Die unveränderte Datei mit allen Audiospuren und Untertiteln. |
| Niedrigere Qualitäten, von 1080p bis 480p | Eine kleinere Datei, die dein Server zuerst umwandelt. Sie hat eine Audiospur, und die Untertitel, die du für das Video ausgewählt hast, sind Teil des Bildes. Für die Umwandlung ist ein Plex Pass nötig. |

- Wer den Server besitzt, muss Downloads für dein Plex-Konto erlauben.
- Downloads laufen weiter, wenn du Mosaik verlässt, aber nicht, wenn du die App im App-Umschalter wegwischst. Bei einer umgewandelten Datei geht es eventuell erst weiter, wenn du Mosaik wieder öffnest.
- In der Kachelansicht hat ein fertiger Download einen Pfeil auf dem Cover. Der Filter **Geladen** zeigt nur fertige Downloads. Unter „Serien“ genügt für beides eine geladene Folge.
- Wenn du ohne Verbindung etwas ansiehst, teilt Mosaik deinem Plex-Server später mit, wo du aufgehört hast und ob du bis zum Ende geschaut hast.
- Um einen Download zu löschen, tippe im Menü **…** auf **Download entfernen**.

**Einstellungen › Downloads** hat diese Optionen:

| Einstellung | Funktion |
| --- | --- |
| Nur über WLAN | Lädt nur über WLAN. Anfangs eingeschaltet. |
| Gleichzeitige Downloads | Einer, zwei oder drei zur selben Zeit. Anfangs einer. |
| Maximaler Speicher | Pausiert Downloads, bevor sie mehr Speicher belegen, als du hier wählst. Anfangs ohne Limit. |
| Speicher frei halten | Pausiert Downloads, bevor auf dem iPhone weniger Speicher frei ist, als du hier wählst. Anfangs ohne Limit. |
| Nach dem Ansehen löschen | Löscht einen Download, nachdem du ihn angesehen hast. Anfangs ausgeschaltet. |

**Download-Warteliste** auf derselben Seite zeigt, was noch geladen wird. Dort kannst du Downloads pausieren, fortsetzen oder abbrechen. **Downloads verwalten** zeigt die fertigen Downloads und den Speicher, den sie belegen. Dort kannst du einzelne oder alle löschen.

## Speicher {#storage}

Unter **Einstellungen › Mediathek-Sync › Cache-Limits festlegen** bestimmst du, wie viel Speicher jeder Cache belegen darf: 1 GB, 2 GB, 5 GB, 10 GB oder „Unbegrenzt“. Anfangs sind es jeweils 5 GB.

| Cache | Inhalt |
| --- | --- |
| Vorschau | Vorschaubilder für die Zeitleiste des Players |
| Bilder | Poster, Cover und andere Bilder |
| Metadaten | Daten der Mediathek |

**Cache-Informationen** zeigt, wie viel jeder Cache belegt. Dort kannst du die Caches einzeln oder alle auf einmal löschen. Auch gespeicherte Liedtexte sind dort aufgeführt; für sie gibt es kein Limit. Löschst du alle Caches, werden auch die auf dem iPhone gespeicherten Wiedergabepositionen entfernt. Positionen, die schon an deinen Plex-Server gemeldet sind, bleiben dort erhalten.

Downloads sind keine Caches: Die Cache-Limits gelten nicht für sie, und wenn du die Caches löschst, bleiben sie erhalten. Downloads sind nicht Teil eines iPhone-Backups.

Jedes Profil hat eigene Caches und Downloads. Löschst du ein Profil, wird beides gelöscht.
