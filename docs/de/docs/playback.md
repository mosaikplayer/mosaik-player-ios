---
title: Wiedergabe
description: Wie Mosaik Videos und Musik abspielt und was die Bedienelemente des Players tun.
---

## Zuerst die Originaldatei {#original-files-first}

Wenn du ein Video startest, spielt Mosaik die Originaldatei von deinem Server ab und dekodiert sie auf dem iPhone. Ein [geladenes Video](/de/docs/sync/#downloads) wird stattdessen vom iPhone abgespielt.

- Lehnt der Server es ab, die Originaldatei abzuspielen, meldet der Player **Direct Play ist nicht verfügbar**.
- Filme, die auf mehrere Dateien verteilt sind, werden nicht unterstützt.

### Videoqualität {#video-quality}

Ist deine Verbindung zu langsam für das Original, öffne im Player das Menü **…**, tippe auf **Videoqualität** und wähle eine niedrigere Qualität. Dein Server wandelt das Video dann während der Wiedergabe in 1080p, 720p oder 480p um.

- **Direct Play** in der Liste ist das Original. Die anderen Qualitäten erscheinen nur, wenn sie weniger Daten brauchen.
- Deine Wahl gilt auch für die nächsten Videos in der Warteliste. Das nächste Video, das du selbst startest, beginnt wieder mit dem Original.
- Der Server fügt die ausgewählten Untertitel in das Bild ein. Die Taste für „Ganzes Bild“ und „Bildschirmfüllend“ ist dann grau, bis du die Untertitel ausschaltest oder zu **Direct Play** zurückkehrst.
- Lehnt der Server ab, erscheint eine Meldung, und das Video läuft in der bisherigen Qualität weiter.

## Videoplayer {#video-player}

**Tippe** auf das Bild, um die Bedienelemente ein- oder auszublenden.

| Bedienelement | Funktion |
| --- | --- |
| Zeitleiste | Ziehe, um im Video vor- oder zurückzuspulen. Für feinere Schritte bewege den Finger nach oben, weg von der Leiste. Ein Vorschaubild erscheint, wenn der Server Vorschaubilder hat, aber nicht bei einem geladenen Video. |
| Sprungtasten | Springen 15 Sekunden zurück oder vor. |
| Tasten für das vorherige und das nächste Video | Erscheinen, während eine Warteliste läuft. Sie wechseln zum Video vor oder nach dem aktuellen. |
| **Intro überspringen**, **Abspann überspringen** | Siehe [Intro und Abspann überspringen](#skip-intros-and-credits). |
| Titel | Öffnet die Details des Films oder der Folge. |
| Taste mit dem Schloss | Sperrt die aktuelle Ausrichtung. |
| Taste für „Ganzes Bild“ und „Bildschirmfüllend“ | „Ganzes Bild“ zeigt das Bild vollständig. „Bildschirmfüllend“ füllt den Bildschirm. |
| Menü **…** | **Audiospur**, **Untertitel**, **Videoqualität**, **Bewerten** oder bei Jellyfin **Zu Favoriten hinzufügen**, **Laden**, **Dateidetails öffnen** und **Filmdetails öffnen** oder **Folgendetails öffnen**. |
| Taste für die Warteliste | Erscheint, während eine Warteliste läuft, zum Beispiel eine Folge und die nachfolgenden. Sie öffnet die Liste; tippe auf ein Video, um dorthin zu springen. |

Gesten auf dem Bild:

- **Zoome** mit zwei Fingern und **ziehe** dann, um das Bild zu verschieben.
- **Wische nach unten**, um den Player zu einem Miniplayer über der Tableiste zu verkleinern.

Der Player hat keine Geschwindigkeitsregelung und keinen Sleep-Timer.

### Intro und Abspann überspringen {#skip-intros-and-credits}

**Intro überspringen** erscheint während des Intros einer Folge, **Abspann überspringen** bei jedem Video während des Abspanns. Dein Server muss diese Stellen markiert haben. Bei Plex braucht der Server dafür einen Plex Pass, bei Jellyfin ein Plugin, das sie findet.

- Die Taste erscheint für 5 Sekunden und danach immer, wenn die Bedienelemente zu sehen sind.
- Folgt nach dem Abspann noch eine Szene, springt **Abspann überspringen** dorthin.
- Folgt nach dem Abspann nichts mehr, markiert **Abspann überspringen** das Video als gesehen und startet das nächste Video in der Warteliste. Ohne nächstes Video erscheint die Taste nicht.
- Um die Tasten auszuschalten, nutze **Taste „Intro und Abspann überspringen“ einblenden** unter **Einstellungen › Wiedergabe**.

### Audio und Untertitel {#audio-and-subtitles}

- Mosaik sichert deine Auswahl von Audiospur und Untertiteln. Bei einer Serie gilt die gewählte Sprache auch für spätere Folgen. Während ein geladenes Video läuft, wird deine Auswahl nicht gesichert und gilt nur, bis du die Wiedergabe beendest.
- Untertitel können Text sein, etwa SRT oder ASS, oder Bilder, etwa PGS oder VobSub. Sie können in der Datei enthalten oder eigene Dateien sein.

### Schwarze Balken {#black-bars}

Manche Videos haben oben und unten schwarze Balken, die Teil des Bildes sind. Mosaik erkennt sie. „Ganzes Bild“ und „Bildschirmfüllend“ richten sich dann nach dem eigentlichen Bild, sodass „Bildschirmfüllend“ den Bildschirm ohne die Balken füllt.

- Balken, die Mosaik während der Wiedergabe findet, werden berücksichtigt, wenn du das nächste Mal auf die Taste für „Ganzes Bild“ und „Bildschirmfüllend“ tippst.
- Mosaik kann deine Mediatheken auch im Voraus prüfen. Siehe [Synchronisierung und Speicher](/de/docs/sync/).

### Folgen und die Warteliste {#episodes-and-the-queue}

Wenn du eine Folge abspielst, kommen die nächsten Folgen in die Warteliste, und der Player macht von selbst mit der nächsten weiter. Während ein Video läuft, kannst du weitere Videos hinzufügen: Öffne ihre Details und tippe im Menü **…** auf **Als Nächstes abspielen** oder **Zur Warteliste hinzufügen**.

## Fortsetzen {#resume}

Mosaik meldet deine Position während der Wiedergabe an deinen Server, damit du in anderen Apps dort weitermachen kannst. Bei einem geladenen Video sendet Mosaik die Position, nachdem du die Wiedergabe beendet hast, oder später, falls gerade keine Verbindung besteht.

Du kannst ein Video fortsetzen, wenn du mindestens 15 Sekunden nach dem Anfang und mehr als 20 Sekunden vor dem Ende aufgehört hast. Bei einer Serie nennt die Taste die Folge, mit der es weitergeht, zum Beispiel **Fortsetzen (S01E02)**.

## Die App verlassen {#leaving-the-app}

Drei Schalter unter **Einstellungen › Wiedergabe** legen fest, was passiert, wenn du Mosaik während der Wiedergabe verlässt. Anfangs sind alle eingeschaltet.

| Einstellung | Wenn eingeschaltet |
| --- | --- |
| Systemweite Wiedergabesteuerung | Video und Musik erscheinen mit ihren Bedienelementen auf dem Sperrbildschirm und im Kontrollzentrum. |
| Im Hintergrund weiterspielen | Der Ton läuft weiter, wenn du die App verlässt oder das iPhone sperrst. |
| Bild-in-Bild automatisch starten | Ein laufendes Video wird in einem kleinen Fenster fortgesetzt, wenn du die App verlässt. |

Jeder Schalter setzt den darüber voraus. Schaltest du einen aus, werden auch die darunter ausgeschaltet.

Bild-in-Bild startet von selbst; der Player hat keine Taste dafür. Es zeigt das Video ohne Untertitel, außer wenn der Server das Video umgewandelt und die Untertitel in das Bild eingefügt hat.

**Puffer** auf derselben Seite legt fest, wie viel vom Video Mosaik im Voraus lädt: 1, 2, 5 oder 10 Minuten.

## Musik {#music}

- Tippe auf einen Titel, um ihn abzuspielen. Auf der Seite eines Albums spielt **Album abspielen** das Album der Reihe nach und **Zufällig** in zufälliger Reihenfolge. Tippst du dort auf einen Titel, beginnt die Wiedergabe bei diesem Titel.
- **Sender erstellen** spielt Titel, die zu einem Titel, einem Album, einem Genre, einer Sammlung, einer Playlist oder zu Künstler:innen passen. Der Eintrag ist grau in Mediatheken, die sich den Fortschritt in jedem Titel merken, zum Beispiel in Hörbuchmediatheken.
- Der Miniplayer über der Tableiste zeigt den aktuellen Titel. Tippe darauf, um den großen Player zu öffnen.
- Im großen Player findest du **Liedtext**, die Auswahl der Audioausgabe für AirPlay und Bluetooth und die **Warteliste**.
- Im Menü **…** des großen Players findest du **Sender erstellen**, **Titel bewerten**, **Album bewerten**, **Künstler:in bewerten**, **Album öffnen**, **Künstler:in öffnen** und **Info einblenden**, bei Hörbüchern auch **Kapitel einblenden**.

Liedtexte kommen von deinem Server oder aus der Datei. Mitlaufende Liedtexte folgen der Musik. Tippst du auf eine Zeile, springt die Wiedergabe dorthin.

Startest du ein Album, einen Titel oder eine Zufallswiedergabe, ersetzt das die aktuelle Warteliste. Der Player hat keine Taste zum Wiederholen.

Mosaik spielt Musik aus der Originaldatei ab, und zwar mit dem Audioplayer von iOS. Bei einer Datei in einem Format, das iOS nicht abspielen kann, erscheint stattdessen eine Meldung.

## Wenn die Wiedergabe fehlschlägt {#when-playback-fails}

- Bricht die Verbindung ab, zeigt der Player an, dass er lädt, während Mosaik versucht, sie wiederherzustellen. Gelingt das nicht, erscheint eine Meldung mit **Erneut versuchen**.
- Lässt sich ein Video aus einem anderen Grund nicht abspielen, erscheint ebenfalls eine Meldung mit **Erneut versuchen**. **Erneut versuchen** lädt dasselbe Video noch einmal.
- Lässt sich ein Titel nicht abspielen, tippe auf der Seite auf **Erneut versuchen** oder im großen Player auf den runden Pfeil.
- Stockt ein Video unterwegs, wähle eine niedrigere [Videoqualität](#video-quality) und prüfe **Einstellungen › Server-Info**. Bei Plex ist eine Verbindung über **Relay** begrenzt.
