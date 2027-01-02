---
title: Datenschutzerklärung
---

Stand: 2. Januar 2027

Diese Datenschutzerklärung gilt für die iOS-App Mosaik, diese Website und die Kontaktwege zum Entwickler. Mosaik spielt Medien von Ihrem eigenen Plex Media Server oder Jellyfin-Server ab.

## 1. Verantwortlicher

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Deutschland<br>
E-Mail: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Ein Datenschutzbeauftragter ist nicht benannt, weil keine Pflicht dazu besteht.

## 2. Überblick

Mosaik hat keine Analyse-, Tracking- oder Werbefunktionen und keinen Server des Entwicklers. Die App sendet dem Entwickler keine Daten. Die App verbindet sich mit Plex und mit den Plex-Servern, die Sie auswählen, oder mit dem Jellyfin-Server, dessen Adresse Sie eingeben. Manche Bilder und Videos lädt sie von anderen Servern, auf die Plex oder Ihr Plex-Server verweist. Wenn Sie ein Foto mit gespeichertem Aufnahmeort öffnen, fragt sie bei Apple den Namen des Ortes und eine Karte ab; das können Sie abschalten (Abschnitt 4). Wenn Ihr iPhone bei iCloud angemeldet ist, liest die App die Liste der Profile, die Mosaik in Ihrer iCloud gespeichert hat; wenn Sie iCloud-Sync für ein Profil einschalten, werden dieses Profil und seine Einstellungen in Ihrer eigenen iCloud gespeichert (Abschnitt 4). Diese Website setzt keine Cookies und lädt keine Inhalte von Dritten. Sie speichert in Ihrem Browser nur dann einen Wert, wenn Sie selbst zwischen heller und dunkler Darstellung umschalten oder eine Sprache wählen (Abschnitt 3).

Personenbezogene Daten erhält der Entwickler nur, wenn Sie ihm schreiben, ein Problem auf GitHub melden oder die App über TestFlight testen (Abschnitte 5 bis 7).

## 3. Diese Website

Diese Website wird von GitHub Pages bereitgestellt, einem Dienst der GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. Beim Aufruf einer Seite verarbeitet GitHub die technisch nötigen Daten, insbesondere Ihre IP-Adresse, Datum und Uhrzeit, die aufgerufene Seite und Angaben zu Ihrem Browser. Nach eigener Angabe speichert GitHub die IP-Adresse aus Sicherheitsgründen.

Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO. Das berechtigte Interesse liegt darin, die Seiten sicher und zuverlässig auszuliefern. Der Entwickler hat keinen Zugriff auf diese Protokolle. Die Datenübermittlung in die USA stützt sich auf den Angemessenheitsbeschluss der EU-Kommission zum EU-U.S. Data Privacy Framework (Art. 45 DSGVO); GitHub ist danach zertifiziert. Einzelheiten und Speicherdauer: [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Helle und dunkle Darstellung

Ohne Ihr Zutun folgt die Website der Einstellung Ihres Geräts und speichert nichts. Wenn Sie die Darstellung mit dem Schalter in der Kopfzeile selbst wählen, speichert die Website diese Wahl im lokalen Speicher Ihres Browsers (`localStorage`) unter dem Schlüssel `theme` mit dem Wert `light` oder `dark`, damit die Wahl auf den nächsten Seiten und bei späteren Besuchen erhalten bleibt. Der Wert bleibt in Ihrem Browser. Er wird weder an GitHub noch an den Entwickler übertragen und enthält keine Kennung.

Die Speicherung ist nach § 25 Abs. 2 Nr. 2 TDDDG ohne Einwilligung zulässig, weil sie unbedingt erforderlich ist, um die von Ihnen ausdrücklich gewünschte Darstellung bereitzustellen. Sie entfernen den Wert, indem Sie die Websitedaten in Ihrem Browser löschen.

### Sprache der Website

Ohne Ihr Zutun öffnet sich die Startseite in der ersten Sprache aus den Spracheinstellungen Ihres Browsers, in der es die Website gibt, sonst auf Englisch. Kommen Sie von einer anderen Seite dieser Website, wechselt die Startseite die Sprache nicht; dafür prüft sie, von welcher Seite Sie kommen. Die Website wertet diese Angaben nur in Ihrem Browser aus und speichert dabei nichts. Wenn Sie im Menü „Sprache“ in der Kopf- oder Fußzeile selbst eine Sprache wählen, speichert die Website diese Wahl im lokalen Speicher Ihres Browsers (`localStorage`) unter dem Schlüssel `language` mit dem Wert `de`, `en`, `es`, `fr` oder `pt-BR`, damit sich die Startseite auch bei späteren Besuchen in dieser Sprache öffnet. Der gespeicherte Wert bleibt in Ihrem Browser. Er wird weder an GitHub noch an den Entwickler übertragen und enthält keine Kennung.

Auch diese Speicherung ist nach § 25 Abs. 2 Nr. 2 TDDDG ohne Einwilligung zulässig, weil sie unbedingt erforderlich ist, um die von Ihnen ausdrücklich gewünschte Sprache bereitzustellen. Sie entfernen den Wert, indem Sie die Websitedaten in Ihrem Browser löschen.

## 4. Die App

### Daten, die die App sendet

- **Anmeldung bei Plex.** Zur Anmeldung kontaktiert die App Plex (`plex.tv`, `clients.plex.tv`) und öffnet die Anmeldeseite von Plex (`app.plex.tv`). Plex erhält, was ein Plex-Client üblicherweise sendet: eine zufällig erzeugte Client-Kennung, Name und Version der App, den Gerätetyp (iPhone) und das Betriebssystem (iOS). Ihr Plex-Passwort geben Sie nur auf der Seite von Plex ein; Mosaik sieht es nie. Die PIN eines geschützten Plex-Home-Benutzers geben Sie in Mosaik ein; die App sendet sie an Plex und speichert sie nicht.
- **Verbindung zu Plex.** Nach der Anmeldung fragt die App mit Ihrem Plex-Zugangstoken bei Plex die Benutzer und Server Ihres Kontos ab. Ihren Plex-Benutzer und die Server fragt sie auch später ab, zum Beispiel wenn Sie die App öffnen oder das Netzwerk wechseln. Sie lässt sich von Plex auch Ihre IP-Adresse nennen, um zu erkennen, ob Sie im selben Netzwerk wie Ihr Server sind.
- **Ihre Plex-Server.** Die App sendet Anfragen an die Plex Media Server, die Sie auswählen, um Bibliotheken anzuzeigen und abzugleichen, Medien abzuspielen und herunterzuladen sowie Wiedergabefortschritt, Gesehen-Status, Bewertungen, Favoriten, Playlists, Sammlungen und die Wahl von Tonspur und Untertiteln zu speichern. Der Abgleich läuft auch im Hintergrund. Die Server erhalten Ihr Plex-Zugangstoken, die Client-Kennung, Name und Version der App, den Gerätetyp und die iOS-Version, bei der Wiedergabe auch technische Angaben wie die Ladezeit und die Art der Netzwerkverbindung. Diese Server betreiben Sie selbst oder die Person, die sie mit Ihnen teilt. Ist ein Server nicht direkt erreichbar, kann die Verbindung über den Relay-Dienst von Plex laufen.
- **Ihr Jellyfin-Server.** Wenn Sie ein Profil für einen Jellyfin-Server anlegen, verbindet sich die App nur mit der Adresse, die Sie eingeben; Plex ist daran nicht beteiligt. Zur Anmeldung sendet sie Ihren Benutzernamen und Ihr Passwort an diesen Server und speichert das Passwort nicht. Mit Quick Connect sendet sie statt des Passworts eine Kennung, die zu dem angezeigten Code gehört. Der Server erhält außerdem Name und Version der App, die Geräteart („iPhone“), Angaben zur iOS-Version, eine zufällige Kennung für jedes Profil und nach der Anmeldung das Zugangstoken, das er selbst ausgestellt hat. Die App sendet ihm Anfragen, um Bibliotheken anzuzeigen und abzugleichen, auch im Hintergrund, und um Medien abzuspielen und herunterzuladen. Bei der Wiedergabe teilt sie ihm mit, welche Videoformate Ihr Gerät abspielen kann, was abgespielt wird, an welcher Stelle, ob die Wiedergabe angehalten ist und welche Tonspur und Untertitel gewählt sind. Wenn Sie den Gesehen-Status, Favoriten, Playlists oder Sammlungen ändern, sendet sie auch diese Änderungen und die Namen, die Sie vergeben. Den Server betreiben Sie selbst oder die Person, die Ihnen den Zugang gibt. Hat seine Adresse keine Verschlüsselung (`http://`), können andere in den Netzwerken, über die die Verbindung läuft, diese Daten mitlesen, auch das Passwort; die App fragt Sie, bevor sie eine solche Adresse verwendet.
- **Bilder, Trailer und Extras von Plex.** Cover, andere Bilder und Videos lädt die App von Ihrem Plex-Server. Manche Adressen, die der Server liefert, verweisen auf andere Server, etwa auf die Bildserver von Plex oder auf den Anbieter eines Trailers; die App lädt diese Bilder und Videos dann von dort. Der andere Server erfährt, was abgerufen wird, erhält aber weder Ihr Plex-Zugangstoken noch die Client-Kennung. Das gilt auch für Profilbilder von Plex-Benutzern, die nicht bei Plex selbst liegen.
- **Ortsnamen und Karten von Apple.** Zu einem Foto zeigt die App den Namen des Ortes an, an dem es aufgenommen wurde. Dafür sendet sie den im Foto gespeicherten Ort, auf etwa einen Kilometer gerundet, an den Kartendienst von Apple, sobald Sie das Foto öffnen. Für Fotos, die Sie nicht öffnen oder nur kurz überblättern, wird nichts gesendet. Wenn Sie die Info zum Foto oder die große Karte öffnen, lädt die App den Kartenausschnitt um den genauen Aufnahmeort von Apple; Apple erfährt dadurch, welches Gebiet angezeigt wird. Beides schalten Sie unter **Einstellungen › Datenschutz › Orte und Karten in Fotos** ab. Das Foto selbst, seinen Dateinamen, Ihre Anmeldung bei Plex oder Jellyfin und den Standort Ihres Geräts sendet die App nicht an Apple.
- **iCloud-Sync.** iCloud-Sync ist ein Schalter jedes Profils, **Dieses Profil mit iCloud synchronisieren**, in den **Einstellungen**. Er ist ausgeschaltet, bis Sie ihn einschalten; ein Profil, das Sie aus iCloud einrichten, beginnt mit eingeschaltetem iCloud-Sync. Wenn Ihr iPhone bei iCloud angemeldet ist, liest die App die Liste der Profile, die Mosaik in Ihrer iCloud gespeichert hat, um sie Ihnen anbieten zu können; sie speichert dort kein Profil und keine Einstellung, bevor iCloud-Sync für ein Profil eingeschaltet ist. Solange iCloud-Sync für ein Profil eingeschaltet ist, speichert die App dieses Profil und seine Einstellungen in Ihrer eigenen iCloud bei Apple, damit sie auf Ihren anderen Geräten mit demselben Apple Account erscheinen. Zu jedem Profil sind das sein Name, Ihr Benutzername auf dem Server, die Kennungen von Benutzer und Server, die Kennungen der Mediatheken, die das Profil zeigt, und bei einem Jellyfin-Server dessen Adressen; sie werden verschlüsselt in Ihrer privaten iCloud-Datenbank gespeichert. Die Einstellungen sind das Aussehen der App, die Reihenfolge der Tabs, die Sortierungen sowie die Einstellungen für Wiedergabe, den Sichtschutz im Hintergrund, Orte in Fotos, die Synchronisierung der Mediathek mit ihren Cache-Limits und Downloads. Passwörter, PINs, Zugangstokens, die App-Sperre und die Adressen von Plex-Servern gehören nie dazu; Sie melden sich auf jedem Gerät einmal an. Der Entwickler hat keinen Zugriff auf diese Daten. **Einstellungen › Profile verwalten** zeigt, welche Profile dieses Geräts synchronisiert werden und welche Profile in Ihrer iCloud nicht auf diesem Gerät sind. Wenn Sie iCloud-Sync für ein Profil ausschalten, bleibt das bereits Gespeicherte in Ihrer iCloud. Sie löschen es dort mit **Alle iCloud-Profile löschen**, das alles entfernt, was Mosaik in Ihrer iCloud gespeichert hat, und die Profile auf Ihren Geräten behält, mit **Von diesem Gerät und aus iCloud löschen**, das die App anbietet, wenn Sie ein Profil mit eingeschaltetem iCloud-Sync löschen oder **Profile auf diesem Gerät löschen** wählen, mit **Aus iCloud löschen** bei einem Profil, das nicht auf diesem Gerät ist, oder in den iCloud-Einstellungen Ihres iPhone.

Diese Daten fließen zwischen Ihrem Gerät und den genannten Diensten und Servern; der Entwickler erhält sie nicht. Jeder dieser Dienste und Server erhält dabei auch Ihre IP-Adresse. Für die weitere Verarbeitung sind deren Betreiber verantwortlich, bei Apple im Europäischen Wirtschaftsraum die Apple Distribution International Limited in Irland. Plex und Apple können Daten auch in den USA verarbeiten. Auf welcher Grundlage das geschieht und wie lange sie Daten speichern, steht in ihren Erklärungen: [Datenschutzerklärung von Plex](https://www.plex.tv/about/privacy-legal/), [Apple Karten & Datenschutz](https://www.apple.com/legal/privacy/data/de/apple-maps/) und [Datenschutzrichtlinie von Apple](https://www.apple.com/legal/privacy/de-ww/).

Soweit der Entwickler für diese Übermittlungen verantwortlich ist, beruhen sie auf Art. 6 Abs. 1 lit. b DSGVO, weil die Funktionen, die Sie nutzen, sie erfordern. Für die Übermittlung an Apple gilt Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse liegt darin, den Aufnahmeort des geöffneten Fotos anzuzeigen.

### Daten auf Ihrem Gerät

- Im iOS-Schlüsselbund: Ihre Anmeldung bei Plex oder Jellyfin (die Zugangstokens jedes Profils), die zufällige Client-Kennung, für jedes Jellyfin-Profil eine eigene zufällige Kennung und, wenn Sie einen festlegen, der App-Code. Der Code ist nur in geschützter Form gespeichert.
- Einstellungen und Profile, darunter der Name des Plex- oder Jellyfin-Benutzers sowie Name und Adressen des Servers.
- Filme, Folgen und andere Videos, die Sie herunterladen, mit Untertiteln, Bildern und Angaben zum Titel.
- Wiedergabefortschritt, die Wahl von Tonspur und Untertiteln sowie Änderungen am Gesehen-Status, die noch nicht an Ihren Server gesendet sind.
- Liedtexte sowie Caches für Bibliotheksdaten, Bilder und Videovorschauen. Zu den Bibliotheksdaten gehören auch Gesehen-Status und Bewertungen, bei Fotos außerdem Aufnahmezeit, Kameradaten und Aufnahmeort.

Die App speichert und liest Informationen auf Ihrem Gerät nur, um Ihnen die Funktionen bereitzustellen, die Sie nutzen (§ 25 Abs. 2 Nr. 2 TDDDG). Der Entwickler erhält diese Daten nicht. Wenn Sie Ihr iPhone sichern, enthält das Backup die Einstellungen der App, darunter den Namen des Plex- oder Jellyfin-Benutzers und die Serveradressen, aber keine heruntergeladenen Videos.

Caches können Sie in den Einstellungen der App leeren. Wenn Sie ein Profil löschen, entfernt die App dessen Anmeldung, Einstellungen, Downloads und Caches vom Gerät. Bei einem Profil mit eingeschaltetem iCloud-Sync können Sie auch nur dessen Anmeldung von diesem Gerät entfernen und seine Daten behalten (**Auf diesem Gerät abmelden**); sonst gibt es keine eigene Abmeldefunktion. Bei einem Jellyfin-Profil meldet sich die App dabei auch am Server ab, wenn er erreichbar ist. Cookies der Anmeldeseite von Plex können bleiben, bis Sie die App löschen.

Wenn Sie die App löschen, entfernt iOS ihre Dateien und Einstellungen; Einträge im Schlüsselbund können aber erhalten bleiben. Installieren Sie Mosaik später wieder, entfernt die App alte Anmeldungen beim ersten Start. Damit Ihre Anmeldung sofort vom Gerät verschwindet, löschen Sie zuerst alle Profile unter **Einstellungen › Profile verwalten** und dann die App; dann bleibt höchstens die zufällige Client-Kennung zurück. Der Zugriff selbst bleibt bei Plex bestehen, bis Sie ihn in Ihrem Plex-Konto widerrufen. Bei Jellyfin endet er mit dem Löschen des Profils; war der Server dabei nicht erreichbar, kann seine Verwaltung den Zugriff unter „Geräte“ entfernen.

### Berechtigungen

- **Face ID** (auf manchen iPhones Touch ID) entsperrt ein Profil, wenn Sie dafür die App-Sperre einschalten. Die Prüfung führt iOS durch; die App erhält keine biometrischen Daten, sondern nur das Ergebnis.
- **Lokales Netzwerk** erlaubt der App, einen Plex- oder Jellyfin-Server direkt in Ihrem Netzwerk zu erreichen.

Auf den Standort Ihres Geräts, Ihre Kamera, Ihr Mikrofon und die Fotos auf Ihrem iPhone greift die App nicht zu.

## 5. TestFlight

Wenn Sie Mosaik über TestFlight von Apple testen, ist Apple für diesen Dienst verantwortlich; es gelten die Bedingungen und die Datenschutzerklärung von Apple. Apple stellt dem Entwickler Absturzberichte, Nutzungsinformationen (etwa Installationen und Sitzungen) und das Feedback zur Verfügung, das Sie senden, einschließlich Bildschirmfotos und des Namens oder der E-Mail-Adresse, unter der TestFlight Sie führt.

Der Entwickler nutzt diese Daten nur, um Fehler in der App zu finden und zu beheben. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse ist eine fehlerfreie App. Die Daten werden nur so lange verwendet, wie es dafür nötig ist.

## 6. Kontakt per E-Mail

Wenn Sie an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org) schreiben, werden Ihre Adresse und Ihre Nachricht nur verwendet, um Ihre Anfrage zu beantworten. Rechtsgrundlage ist Art. 6 Abs. 1 lit. b DSGVO, soweit es um die Nutzung der App geht, sonst Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Beantwortung von Anfragen). Die Nachrichten werden gelöscht, wenn die Anfrage erledigt ist, sofern keine gesetzliche Aufbewahrungspflicht besteht.

Das E-Mail-Postfach betreibt die Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin (mailbox.org), als Auftragsverarbeiter nach Art. 28 DSGVO.

## 7. Meldungen auf GitHub

Fehlerberichte, Feedback und Fragen werden in einem [öffentlichen GitHub-Repository](https://github.com/mosaikplayer/mosaik-player-ios) bearbeitet. Was Sie dort schreiben, ist öffentlich. Für Ihr GitHub-Konto und die Verarbeitung durch GitHub gilt die [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Der Entwickler liest, beantwortet und moderiert Beiträge; Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Bearbeitung von Meldungen). Veröffentlichen Sie dort bitte keine Zugangstokens, Serveradressen oder andere personenbezogenen Daten; solche Angaben werden entfernt, sobald sie bemerkt werden.

## 8. Ihre Rechte

Sie haben gegenüber dem Verantwortlichen das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18) und Datenübertragbarkeit (Art. 20). Schreiben Sie dazu an die oben genannte Adresse. Für Daten bei Plex, Apple oder GitHub wenden Sie sich an diese Unternehmen, für Daten auf einem Plex- oder Jellyfin-Server, den jemand mit Ihnen teilt, an diese Person.

**Widerspruchsrecht (Art. 21 DSGVO):** Soweit eine Verarbeitung auf Art. 6 Abs. 1 lit. f DSGVO beruht, können Sie ihr aus Gründen, die sich aus Ihrer besonderen Situation ergeben, jederzeit widersprechen. Der Abfrage von Ortsnamen und Karten bei Apple widersprechen Sie, indem Sie sie in den Einstellungen der App abschalten.

Sie haben außerdem das Recht, sich bei einer Datenschutz-Aufsichtsbehörde zu beschweren (Art. 77 DSGVO), insbesondere in dem Mitgliedstaat Ihres Aufenthaltsorts. Für den Verantwortlichen zuständig ist der [Landesbeauftragte für den Datenschutz und die Informationsfreiheit Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/).

## 9. Weitere Hinweise

- Sie sind nicht verpflichtet, personenbezogene Daten bereitzustellen. Ohne Anmeldung bei Plex oder an einem Jellyfin-Server kann die App Ihre Medien jedoch nicht abspielen.
- Es findet keine automatisierte Entscheidungsfindung und kein Profiling statt (Art. 22 DSGVO).
- Mosaik richtet sich nicht an Kinder und erhebt wissentlich keine Daten von Kindern.

## 10. Änderungen

Änderungen werden auf dieser Seite mit neuem Stand veröffentlicht. Frühere Fassungen bleiben im [Verlauf der Seite](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/de/privacy.md) einsehbar, ältere Fassungen mit allen Sprachen auf einer Seite im [Verlauf der damaligen Seite](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
