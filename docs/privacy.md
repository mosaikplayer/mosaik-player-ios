---
title: Datenschutzerklärung / Privacy Policy
heading: false
lang: de
---

# Datenschutzerklärung {#deutsch}

[Deutsch](#deutsch) · [English](#english)

Stand: 25. Dezember 2026

Diese Datenschutzerklärung gilt für die iOS-App Mosaik, diese Website und die Kontaktwege zum Entwickler. Mosaik spielt Medien von Ihrem eigenen Plex Media Server ab.

## 1. Verantwortlicher

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Deutschland<br>
E-Mail: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Ein Datenschutzbeauftragter ist nicht benannt, weil keine Pflicht dazu besteht.

## 2. Überblick

Mosaik hat keine Analyse-, Tracking- oder Werbefunktionen und keinen Server des Entwicklers. Die App sendet dem Entwickler keine Daten. Die App verbindet sich mit Plex und mit den Plex-Servern, die Sie auswählen. Manche Bilder und Videos lädt sie von anderen Servern, auf die Plex oder Ihr Plex-Server verweist. Wenn Sie ein Foto mit gespeichertem Aufnahmeort öffnen, fragt sie bei Apple den Namen des Ortes und eine Karte ab; das können Sie abschalten (Abschnitt 4). Diese Website setzt keine Cookies und lädt keine Inhalte von Dritten. Sie speichert in Ihrem Browser nur dann einen Wert, wenn Sie selbst zwischen heller und dunkler Darstellung umschalten (Abschnitt 3).

Personenbezogene Daten erhält der Entwickler nur, wenn Sie ihm schreiben, ein Problem auf GitHub melden oder die App über TestFlight testen (Abschnitte 5 bis 7).

## 3. Diese Website

Diese Website wird von GitHub Pages bereitgestellt, einem Dienst der GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. Beim Aufruf einer Seite verarbeitet GitHub die technisch nötigen Daten, insbesondere Ihre IP-Adresse, Datum und Uhrzeit, die aufgerufene Seite und Angaben zu Ihrem Browser. Nach eigener Angabe speichert GitHub die IP-Adresse aus Sicherheitsgründen.

Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO. Das berechtigte Interesse liegt darin, die Seiten sicher und zuverlässig auszuliefern. Der Entwickler hat keinen Zugriff auf diese Protokolle. Die Datenübermittlung in die USA stützt sich auf den Angemessenheitsbeschluss der EU-Kommission zum EU-U.S. Data Privacy Framework (Art. 45 DSGVO); GitHub ist danach zertifiziert. Einzelheiten und Speicherdauer: [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Helle und dunkle Darstellung

Ohne Ihr Zutun folgt die Website der Einstellung Ihres Geräts und speichert nichts. Wenn Sie die Darstellung mit dem Schalter in der Kopfzeile selbst wählen, speichert die Website diese Wahl im lokalen Speicher Ihres Browsers (`localStorage`) unter dem Schlüssel `theme` mit dem Wert `light` oder `dark`, damit die Wahl auf den nächsten Seiten und bei späteren Besuchen erhalten bleibt. Der Wert bleibt in Ihrem Browser. Er wird weder an GitHub noch an den Entwickler übertragen und enthält keine Kennung.

Die Speicherung ist nach § 25 Abs. 2 Nr. 2 TDDDG ohne Einwilligung zulässig, weil sie unbedingt erforderlich ist, um die von Ihnen ausdrücklich gewünschte Darstellung bereitzustellen. Sie entfernen den Wert, indem Sie die Websitedaten in Ihrem Browser löschen.

## 4. Die App

### Daten, die die App sendet

- **Anmeldung bei Plex.** Zur Anmeldung kontaktiert die App Plex (`plex.tv`, `clients.plex.tv`) und öffnet die Anmeldeseite von Plex (`app.plex.tv`). Plex erhält, was ein Plex-Client üblicherweise sendet: eine zufällig erzeugte Client-Kennung, Name und Version der App, den Gerätetyp (iPhone) und das Betriebssystem (iOS). Ihr Plex-Passwort geben Sie nur auf der Seite von Plex ein; Mosaik sieht es nie. Die PIN eines geschützten Plex-Home-Benutzers geben Sie in Mosaik ein; die App sendet sie an Plex und speichert sie nicht.
- **Verbindung zu Plex.** Nach der Anmeldung fragt die App mit Ihrem Plex-Zugangstoken bei Plex die Benutzer und Server Ihres Kontos ab. Ihren Plex-Benutzer und die Server fragt sie auch später ab, zum Beispiel wenn Sie die App öffnen oder das Netzwerk wechseln. Sie lässt sich von Plex auch Ihre IP-Adresse nennen, um zu erkennen, ob Sie im selben Netzwerk wie Ihr Server sind.
- **Ihre Plex-Server.** Die App sendet Anfragen an die Plex Media Server, die Sie auswählen, um Bibliotheken anzuzeigen und abzugleichen, Medien abzuspielen und herunterzuladen sowie Wiedergabefortschritt, Gesehen-Status, Bewertungen, Favoriten, Playlists, Sammlungen und die Wahl von Tonspur und Untertiteln zu speichern. Der Abgleich läuft auch im Hintergrund. Die Server erhalten Ihr Plex-Zugangstoken, die Client-Kennung, Name und Version der App, den Gerätetyp und die iOS-Version, bei der Wiedergabe auch technische Angaben wie die Ladezeit und die Art der Netzwerkverbindung. Diese Server betreiben Sie selbst oder die Person, die sie mit Ihnen teilt. Ist ein Server nicht direkt erreichbar, kann die Verbindung über den Relay-Dienst von Plex laufen.
- **Bilder, Trailer und Extras.** Cover, andere Bilder und Videos lädt die App von Ihrem Plex-Server. Manche Adressen, die der Server liefert, verweisen auf andere Server, etwa auf die Bildserver von Plex oder auf den Anbieter eines Trailers; die App lädt diese Bilder und Videos dann von dort. Der andere Server erfährt, was abgerufen wird, erhält aber weder Ihr Plex-Zugangstoken noch die Client-Kennung. Das gilt auch für Profilbilder von Plex-Benutzern, die nicht bei Plex selbst liegen.
- **Ortsnamen und Karten von Apple.** Zu einem Foto zeigt die App den Namen des Ortes an, an dem es aufgenommen wurde. Dafür sendet sie den im Foto gespeicherten Ort, auf etwa einen Kilometer gerundet, an den Kartendienst von Apple, sobald Sie das Foto öffnen. Für Fotos, die Sie nicht öffnen oder nur kurz überblättern, wird nichts gesendet. Wenn Sie die Info zum Foto oder die große Karte öffnen, lädt die App den Kartenausschnitt um den genauen Aufnahmeort von Apple; Apple erfährt dadurch, welches Gebiet angezeigt wird. Beides schalten Sie unter **Einstellungen › Datenschutz › Orte und Karten in Fotos** ab. Das Foto selbst, seinen Dateinamen, Ihre Plex-Anmeldung und den Standort Ihres Geräts sendet die App nicht an Apple.

Diese Daten fließen zwischen Ihrem Gerät und den genannten Diensten und Servern; der Entwickler erhält sie nicht. Jeder dieser Dienste und Server erhält dabei auch Ihre IP-Adresse. Für die weitere Verarbeitung sind deren Betreiber verantwortlich, bei Apple im Europäischen Wirtschaftsraum die Apple Distribution International Limited in Irland. Plex und Apple können Daten auch in den USA verarbeiten. Auf welcher Grundlage das geschieht und wie lange sie Daten speichern, steht in ihren Erklärungen: [Datenschutzerklärung von Plex](https://www.plex.tv/about/privacy-legal/), [Apple Karten & Datenschutz](https://www.apple.com/legal/privacy/data/de/apple-maps/) und [Datenschutzrichtlinie von Apple](https://www.apple.com/legal/privacy/de-ww/).

Soweit der Entwickler für diese Übermittlungen verantwortlich ist, beruhen sie auf Art. 6 Abs. 1 lit. b DSGVO, weil die Funktionen, die Sie nutzen, sie erfordern. Für die Übermittlung an Apple gilt Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse liegt darin, den Aufnahmeort des geöffneten Fotos anzuzeigen.

### Daten auf Ihrem Gerät

- Im iOS-Schlüsselbund: Ihre Plex-Anmeldung (die Zugangstokens jedes Profils), die zufällige Client-Kennung und, wenn Sie einen festlegen, der App-Code. Der Code ist nur in geschützter Form gespeichert.
- Einstellungen und Profile, darunter der Name des Plex-Benutzers sowie Name und Adressen des Servers.
- Filme, Folgen und andere Videos, die Sie herunterladen, mit Untertiteln, Bildern und Angaben zum Titel.
- Wiedergabefortschritt, die Wahl von Tonspur und Untertiteln sowie Änderungen am Gesehen-Status, die noch nicht an Ihren Server gesendet sind.
- Liedtexte sowie Caches für Bibliotheksdaten, Bilder und Videovorschauen. Zu den Bibliotheksdaten gehören auch Gesehen-Status und Bewertungen, bei Fotos außerdem Aufnahmezeit, Kameradaten und Aufnahmeort.

Die App speichert und liest Informationen auf Ihrem Gerät nur, um Ihnen die Funktionen bereitzustellen, die Sie nutzen (§ 25 Abs. 2 Nr. 2 TDDDG). Der Entwickler erhält diese Daten nicht. Wenn Sie Ihr iPhone sichern, enthält das Backup die Einstellungen der App, darunter den Namen des Plex-Benutzers und die Serveradressen, aber keine heruntergeladenen Videos.

Caches können Sie in den Einstellungen der App leeren. Wenn Sie ein Profil löschen, entfernt die App dessen Anmeldung, Einstellungen, Downloads und Caches vom Gerät; eine eigene Abmeldefunktion gibt es nicht. Cookies der Anmeldeseite von Plex können bleiben, bis Sie die App löschen.

Wenn Sie die App löschen, entfernt iOS ihre Dateien und Einstellungen; Einträge im Schlüsselbund können aber erhalten bleiben. Installieren Sie Mosaik später wieder, entfernt die App alte Anmeldungen beim ersten Start. Damit Ihre Anmeldung sofort vom Gerät verschwindet, löschen Sie zuerst alle Profile unter **Einstellungen › Profile verwalten** und dann die App; dann bleibt höchstens die zufällige Client-Kennung zurück. Der Zugriff selbst bleibt bei Plex bestehen, bis Sie ihn in Ihrem Plex-Konto widerrufen.

### Berechtigungen

- **Face ID** (auf manchen iPhones Touch ID) entsperrt ein Profil, wenn Sie dafür die App-Sperre einschalten. Die Prüfung führt iOS durch; die App erhält keine biometrischen Daten, sondern nur das Ergebnis.
- **Lokales Netzwerk** erlaubt der App, einen Plex-Server direkt in Ihrem Netzwerk zu erreichen.

Auf den Standort Ihres Geräts, Ihre Kamera, Ihr Mikrofon und die Fotos auf Ihrem iPhone greift die App nicht zu.

## 5. TestFlight

Wenn Sie Mosaik über TestFlight von Apple testen, ist Apple für diesen Dienst verantwortlich; es gelten die Bedingungen und die Datenschutzerklärung von Apple. Apple stellt dem Entwickler Absturzberichte, Nutzungsinformationen (etwa Installationen und Sitzungen) und das Feedback zur Verfügung, das Sie senden, einschließlich Bildschirmfotos und des Namens oder der E-Mail-Adresse, unter der TestFlight Sie führt.

Der Entwickler nutzt diese Daten nur, um Fehler in der App zu finden und zu beheben. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse ist eine fehlerfreie App. Die Daten werden nur so lange verwendet, wie es dafür nötig ist.

## 6. Kontakt per E-Mail

Wenn Sie an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org) schreiben, werden Ihre Adresse und Ihre Nachricht nur verwendet, um Ihre Anfrage zu beantworten. Rechtsgrundlage ist Art. 6 Abs. 1 lit. b DSGVO, soweit es um die Nutzung der App geht, sonst Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Beantwortung von Anfragen). Die Nachrichten werden gelöscht, wenn die Anfrage erledigt ist, sofern keine gesetzliche Aufbewahrungspflicht besteht.

Das E-Mail-Postfach betreibt die Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin (mailbox.org), als Auftragsverarbeiter nach Art. 28 DSGVO.

## 7. Meldungen auf GitHub

Fehlerberichte, Feedback und Fragen werden in einem [öffentlichen GitHub-Repository](https://github.com/mosaikplayer/mosaik-player-ios) bearbeitet. Was Sie dort schreiben, ist öffentlich. Für Ihr GitHub-Konto und die Verarbeitung durch GitHub gilt die [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Der Entwickler liest, beantwortet und moderiert Beiträge; Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Bearbeitung von Meldungen). Veröffentlichen Sie dort bitte keine Plex-Tokens, Serveradressen oder andere personenbezogenen Daten; solche Angaben werden entfernt, sobald sie bemerkt werden.

## 8. Ihre Rechte

Sie haben gegenüber dem Verantwortlichen das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18) und Datenübertragbarkeit (Art. 20). Schreiben Sie dazu an die oben genannte Adresse. Für Daten bei Plex, Apple oder GitHub wenden Sie sich an diese Unternehmen, für Daten auf einem Plex-Server, den jemand mit Ihnen teilt, an diese Person.

**Widerspruchsrecht (Art. 21 DSGVO):** Soweit eine Verarbeitung auf Art. 6 Abs. 1 lit. f DSGVO beruht, können Sie ihr aus Gründen, die sich aus Ihrer besonderen Situation ergeben, jederzeit widersprechen. Der Abfrage von Ortsnamen und Karten bei Apple widersprechen Sie, indem Sie sie in den Einstellungen der App abschalten.

Sie haben außerdem das Recht, sich bei einer Datenschutz-Aufsichtsbehörde zu beschweren (Art. 77 DSGVO), insbesondere in dem Mitgliedstaat Ihres Aufenthaltsorts. Für den Verantwortlichen zuständig ist der [Landesbeauftragte für den Datenschutz und die Informationsfreiheit Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/).

## 9. Weitere Hinweise

- Sie sind nicht verpflichtet, personenbezogene Daten bereitzustellen. Ohne Plex-Anmeldung kann die App Ihre Medien jedoch nicht abspielen.
- Es findet keine automatisierte Entscheidungsfindung und kein Profiling statt (Art. 22 DSGVO).
- Mosaik richtet sich nicht an Kinder und erhebt wissentlich keine Daten von Kindern.

## 10. Änderungen

Änderungen werden auf dieser Seite mit neuem Stand veröffentlicht. Frühere Fassungen bleiben im [Verlauf der Seite](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md) einsehbar.

---

<div lang="en" markdown="1">

# Privacy Policy {#english}

The German text above is the legally binding version. This is a translation.

Effective 25 December 2026

This privacy policy covers the Mosaik iOS app, this website and the ways of contacting the developer. Mosaik plays media from your own Plex Media Server.

## 1. Controller

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Germany<br>
Email: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

No data protection officer is appointed, because none is required.

## 2. Summary

Mosaik has no analytics, tracking or advertising and no developer-run server. The app sends no data to the developer. It connects to Plex and to the Plex servers you choose. It loads some pictures and videos from other servers that Plex or your Plex server points to. When you open a photo that has the place where it was taken stored in it, it asks Apple for the name of the place and a map; you can turn this off (section 4). This website sets no cookies and loads no content from third parties. It stores a value in your browser only when you yourself switch between the light and the dark appearance (section 3).

The developer receives personal data only if you write to the developer, report a problem on GitHub or test the app through TestFlight (sections 5 to 7).

## 3. This website

This website is served by GitHub Pages, a service of GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. When you open a page, GitHub processes the data needed to deliver it, in particular your IP address, date and time, the page requested and details of your browser. GitHub states that it stores the IP address for security purposes.

The legal basis is Art. 6(1)(f) GDPR. The legitimate interest is delivering the pages securely and reliably. The developer has no access to these logs. The transfer to the USA relies on the European Commission's adequacy decision for the EU-U.S. Data Privacy Framework (Art. 45 GDPR), under which GitHub is certified. Details and retention periods: [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Light and dark appearance

Unless you act, the website follows your device's setting and stores nothing. If you choose the appearance yourself with the switch in the header, the website stores that choice in your browser's local storage (`localStorage`) under the key `theme` with the value `light` or `dark`, so that the choice is kept on the next pages and on later visits. The value stays in your browser. It is not sent to GitHub or to the developer and contains no identifier.

Storing it is permitted without consent under § 25(2) no. 2 TDDDG, because it is strictly necessary to provide the appearance you explicitly asked for. You remove the value by deleting the website data in your browser.

## 4. The app

### Data the app sends

- **Plex account sign-in.** To sign you in, the app contacts Plex (`plex.tv`, `clients.plex.tv`) and opens Plex's sign-in page (`app.plex.tv`). Plex receives what a Plex client normally sends: a randomly generated client identifier, the app's name and version, the device type (iPhone) and the operating system (iOS). You enter your Plex password only on Plex's own page; Mosaik never sees it. You enter the PIN of a protected Plex Home user in Mosaik; the app sends it to Plex and does not store it.
- **Connection to Plex.** After sign-in, the app uses your Plex access token to ask Plex for your account's users and servers. It asks for your Plex user and the servers again later, for example when you open the app or change networks. It also asks Plex for your IP address, to tell whether you are on the same network as your server.
- **Your Plex servers.** The app sends requests to the Plex Media Servers you choose, to show and sync libraries, play and download media, and store playback progress, watched state, ratings, favorites, playlists, collections and the choice of audio track and subtitles. The sync also runs in the background. The servers receive your Plex access token, the client identifier, the app's name and version, the device type and the iOS version, and during playback also technical details such as the loading time and the type of network connection. These servers are run by you or by the person who shared them with you. If a server cannot be reached directly, the connection may run through Plex's relay service.
- **Images, trailers and extras.** Posters, other pictures and videos are loaded from your Plex server. Some addresses that the server provides point to other servers, for example Plex's image servers or the provider of a trailer; the app loads those pictures and videos from there. The other server learns what is requested, but receives neither your Plex access token nor the client identifier. This also applies to profile pictures of Plex users that are not stored at Plex itself.
- **Place names and maps from Apple.** For a photo, the app shows the name of the place where it was taken. To do this, it sends the place stored in the photo, rounded to about one kilometer, to Apple's map service as soon as you open the photo. Nothing is sent for photos you do not open or only swipe past quickly. When you open the photo's info or the large map, the app loads the map section around the exact place from Apple; Apple thereby learns which area is shown. You turn both off under **Settings › Privacy › Photo places and maps**. The app does not send Apple the photo itself, its file name, your Plex sign-in or the location of your device.

This data travels between your device and the services and servers named; the developer does not receive it. Each of these services and servers also receives your IP address. Their operators are responsible for any further processing; for Apple in the European Economic Area, this is Apple Distribution International Limited in Ireland. Plex and Apple may also process data in the USA. Their policies explain on what basis they do so and how long they keep data: [Plex's privacy policy](https://www.plex.tv/about/privacy-legal/), [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/) and [Apple's privacy policy](https://www.apple.com/legal/privacy/en-ww/).

To the extent that the developer is responsible for sending this data, the legal basis is Art. 6(1)(b) GDPR, because the features you use require it. For the data sent to Apple, it is Art. 6(1)(f) GDPR; the legitimate interest is showing where the photo you opened was taken.

### Data kept on your device

- In the iOS Keychain: your Plex sign-in (the access tokens of each profile), the random client identifier and, if you set one, the app passcode. The passcode is stored only in a protected form.
- Settings and profiles, including the name of the Plex user and the name and addresses of the server.
- Movies, episodes and other videos you download, with subtitles, pictures and information about the title.
- Playback progress, the choice of audio track and subtitles, and changes to the watched state that have not yet been sent to your server.
- Lyrics, and caches of library information, artwork and video previews. The library information also includes watched state and ratings, and for photos when and where they were taken and details of the camera.

The app stores and reads information on your device only to provide the features you use (§ 25(2) no. 2 TDDDG). The developer does not receive this data. If you back up your iPhone, the backup contains the app's settings, including the name of the Plex user and the server addresses, but no downloaded videos.

You can clear caches in the app's settings. When you delete a profile, the app removes its sign-in, settings, downloads and caches from the device; there is no separate sign-out. Cookies of Plex's sign-in page may stay until you delete the app.

When you delete the app, iOS removes its files and settings, but entries in the Keychain may remain. If you install Mosaik again later, the app removes old sign-ins when it first starts. To remove your sign-in from the device at once, first delete all profiles under **Settings › Manage Profiles** and then the app; at most the random client identifier then remains. The access itself stays valid at Plex until you revoke it in your Plex account.

### Permissions

- **Face ID** (Touch ID on some iPhones) unlocks a profile if you turn on the app lock for it. iOS performs the check; the app receives no biometric data, only the result.
- **Local network** access lets the app reach a Plex server directly on your network.

The app does not access the location of your device, your camera, your microphone or the photos on your iPhone.

## 5. TestFlight

If you test Mosaik through Apple's TestFlight, Apple is responsible for that service, and Apple's terms and privacy policy apply. Apple gives the developer crash reports, usage information (such as installs and sessions) and the feedback you send, including screenshots and the name or email address under which TestFlight lists you.

The developer uses this data only to find and fix problems in the app. The legal basis is Art. 6(1)(f) GDPR; the legitimate interest is an app that works. The data is used only as long as that requires.

## 6. Contact by email

If you write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), your address and message are used only to answer you. The legal basis is Art. 6(1)(b) GDPR where your message concerns using the app, otherwise Art. 6(1)(f) GDPR (interest in answering enquiries). Messages are deleted once the matter is settled, unless the law requires keeping them.

The mailbox is run by Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Germany (mailbox.org), as a processor under Art. 28 GDPR.

## 7. Reports on GitHub

Bug reports, feedback and questions are handled in a [public GitHub repository](https://github.com/mosaikplayer/mosaik-player-ios). What you post there is public. Your GitHub account and GitHub's processing are covered by [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). The developer reads, answers and moderates posts; the legal basis is Art. 6(1)(f) GDPR (interest in handling reports). Please do not post Plex tokens, server addresses or other personal data there; the developer removes such details once noticed.

## 8. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18) and data portability (Art. 20). Write to the address above. For data held by Plex, Apple or GitHub, contact those companies; for data on a Plex server that someone shares with you, contact that person.

**Right to object (Art. 21 GDPR):** Where processing is based on Art. 6(1)(f) GDPR, you may object to it at any time on grounds relating to your particular situation. You object to the lookup of place names and maps at Apple by turning it off in the app's settings.

You also have the right to lodge a complaint with a data protection supervisory authority (Art. 77 GDPR), in particular in the member state where you live. The authority responsible for the controller is the [State Commissioner for Data Protection and Freedom of Information of Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/).

## 9. Further information

- You are not obliged to provide personal data. Without a Plex sign-in, however, the app cannot play your media.
- There is no automated decision-making or profiling (Art. 22 GDPR).
- Mosaik is not directed at children and does not knowingly collect data from them.

## 10. Changes

Changes are published on this page with a new effective date. Earlier versions remain visible in the [page history](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).

</div>
