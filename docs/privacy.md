---
title: Datenschutzerklärung / Privacy Policy / Politique de confidentialité
heading: false
lang: de
---

# Datenschutzerklärung {#deutsch}

[Deutsch](#deutsch) · [English](#english) · [Français](#francais)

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

<div class="prose" lang="en" markdown="1">

# Privacy Policy {#english}

[Deutsch](#deutsch) · [English](#english) · [Français](#francais)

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

---

<div class="prose" lang="fr" markdown="1">

# Politique de confidentialité {#francais}

[Deutsch](#deutsch) · [English](#english) · [Français](#francais)

Seul le texte allemand ci-dessus fait foi. La version française en est une traduction.

Dernière mise à jour : 25 décembre 2026

La présente politique de confidentialité s’applique à l’app iOS Mosaik, à ce site web et aux moyens de contacter le développeur. Mosaik permet de regarder et d’écouter les contenus de votre propre Plex Media Server.

## 1. Responsable du traitement

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Allemagne<br>
E-mail : [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Aucun délégué à la protection des données n’a été désigné, car la loi ne l’exige pas.

## 2. En bref

Mosaik ne contient aucune fonction d’analyse, de suivi ou de publicité et n’utilise aucun serveur du développeur. L’app n’envoie aucune donnée au développeur. Elle se connecte à Plex et aux serveurs Plex que vous choisissez. Elle charge certaines images et vidéos depuis d’autres serveurs, vers lesquels Plex ou votre serveur Plex renvoie. Quand vous ouvrez une photo dans laquelle le lieu de prise de vue est enregistré, l’app demande à Apple le nom de ce lieu et un plan ; vous pouvez désactiver cette fonction (section 4). Ce site web ne dépose aucun cookie et ne charge aucun contenu de tiers. Il n’enregistre une valeur dans votre navigateur que si vous passez vous-même de l’apparence claire à l’apparence sombre ou inversement (section 3).

Le développeur ne reçoit des données à caractère personnel que si vous lui écrivez, si vous signalez un problème sur GitHub ou si vous testez l’app avec TestFlight (sections 5 à 7).

## 3. Ce site web

Ce site web est hébergé par GitHub Pages, un service de GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, États-Unis. Quand vous ouvrez une page, GitHub traite les données techniquement nécessaires, en particulier votre adresse IP, la date et l’heure, la page demandée et des informations sur votre navigateur. GitHub indique enregistrer l’adresse IP pour des raisons de sécurité.

La base juridique est l’article 6, paragraphe 1, point f), du RGPD. L’intérêt légitime est de fournir les pages de manière sûre et fiable. Le développeur n’a pas accès à ces données de journalisation. Le transfert de données vers les États-Unis repose sur la décision d’adéquation de la Commission européenne relative au cadre de protection des données UE - États-Unis, ou « EU-U.S. Data Privacy Framework » (article 45 du RGPD) ; GitHub est certifié au titre de ce cadre. Détails et durée de conservation : [déclaration de confidentialité de GitHub](https://docs.github.com/fr/site-policy/privacy-policies/github-general-privacy-statement).

### Apparence claire et sombre

Sans action de votre part, le site web suit le réglage de votre appareil et n’enregistre rien. Si vous choisissez vous-même l’apparence avec le bouton de l’en-tête, le site web enregistre ce choix dans le stockage local de votre navigateur (`localStorage`), sous la clé `theme` avec la valeur `light` ou `dark`, afin de le conserver sur les pages suivantes et lors de vos prochaines visites. Cette valeur reste dans votre navigateur. Elle n’est transmise ni à GitHub ni au développeur et ne contient aucun identifiant.

Cet enregistrement est autorisé sans consentement en vertu de l’article 25, paragraphe 2, point 2, de la loi allemande sur la protection des données dans les télécommunications et les services numériques (TDDDG), car il est strictement nécessaire pour fournir l’apparence que vous avez expressément demandée. Pour supprimer cette valeur, effacez les données de ce site web dans votre navigateur.

## 4. L’app

### Données envoyées par l’app

- **Connexion à votre compte Plex.** Pour vous connecter, l’app contacte Plex (`plex.tv`, `clients.plex.tv`) et ouvre la page de connexion de Plex (`app.plex.tv`). Plex reçoit ce qu’une app cliente de Plex envoie habituellement : un identifiant client généré de manière aléatoire, le nom et la version de l’app, le type d’appareil (iPhone) et le système d’exploitation (iOS). Vous saisissez votre mot de passe Plex uniquement sur la page de Plex ; Mosaik ne le voit jamais. Vous saisissez dans Mosaik le code PIN d’un utilisateur Plex Home protégé ; l’app l’envoie à Plex et ne l’enregistre pas.
- **Échanges avec Plex.** Après la connexion à votre compte, l’app utilise votre jeton d’accès Plex pour demander à Plex la liste des utilisateurs et des serveurs de votre compte. Par la suite, elle redemande les informations sur votre utilisateur Plex et les serveurs, par exemple quand vous ouvrez l’app ou changez de réseau. Elle demande aussi à Plex votre adresse IP, afin de savoir si vous êtes sur le même réseau que votre serveur.
- **Vos serveurs Plex.** L’app envoie des requêtes aux serveurs Plex Media Server que vous choisissez, pour afficher et synchroniser les bibliothèques, lire et télécharger des contenus et enregistrer la position de lecture, l’état de lecture (vu ou non vu), les notes que vous attribuez, les favoris, les playlists, les collections ainsi que le choix de la piste audio et des sous-titres. La synchronisation s’effectue aussi en arrière-plan. Les serveurs reçoivent votre jeton d’accès Plex, l’identifiant client, le nom et la version de l’app, le type d’appareil et la version d’iOS et, pendant la lecture, des informations techniques telles que le temps de chargement et le type de connexion réseau. Ces serveurs sont exploités par vous-même ou par la personne qui les partage avec vous. Si un serveur n’est pas joignable directement, la connexion peut passer par le service Relay de Plex.
- **Images, bandes-annonces et extras.** L’app charge les affiches, les autres images et les vidéos depuis votre serveur Plex. Certaines adresses fournies par le serveur renvoient vers d’autres serveurs, par exemple vers les serveurs d’images de Plex ou vers le fournisseur d’une bande-annonce ; l’app charge alors ces images et ces vidéos depuis ces serveurs. L’autre serveur apprend ce qui est demandé, mais ne reçoit ni votre jeton d’accès Plex ni l’identifiant client. Cela vaut aussi pour les photos de profil d’utilisateurs Plex qui ne sont pas stockées chez Plex.
- **Noms de lieux et plans d’Apple.** L’app affiche le nom du lieu où une photo a été prise. Pour cela, elle envoie au service de cartographie d’Apple la position enregistrée dans la photo, arrondie à un kilomètre près environ, dès que vous ouvrez la photo. Rien n’est envoyé pour les photos que vous n’ouvrez pas ou que vous faites seulement défiler rapidement. Quand vous ouvrez les infos de la photo ou le plan en plein écran, l’app récupère auprès d’Apple la partie du plan située autour du lieu exact de prise de vue ; Apple apprend ainsi quelle zone est affichée. Vous pouvez désactiver ces deux fonctions dans **Réglages › Confidentialité › Lieux et plans des photos**. L’app n’envoie à Apple ni la photo elle-même, ni son nom de fichier, ni vos informations de connexion Plex, ni la position de votre appareil.

Ces données circulent entre votre appareil et les services et serveurs mentionnés ; le développeur ne les reçoit pas. Chacun de ces services et serveurs reçoit également votre adresse IP. Leurs exploitants sont responsables du traitement qu’ils effectuent ensuite ; pour Apple, dans l’Espace économique européen, il s’agit d’Apple Distribution International Limited, en Irlande. Plex et Apple peuvent aussi traiter des données aux États-Unis. Leurs déclarations indiquent sur quelle base ils le font et combien de temps ils conservent les données : [politique de confidentialité de Plex](https://www.plex.tv/about/privacy-legal/) (en anglais), [Plans d’Apple et confidentialité](https://www.apple.com/legal/privacy/data/fr/apple-maps/) et [Engagement de confidentialité d’Apple](https://www.apple.com/legal/privacy/fr-ww/).

Pour autant que le développeur soit responsable de ces transmissions, elles reposent sur l’article 6, paragraphe 1, point b), du RGPD, car les fonctions que vous utilisez les nécessitent. Pour la transmission à Apple, c’est l’article 6, paragraphe 1, point f), du RGPD qui s’applique ; l’intérêt légitime est d’afficher le lieu où la photo ouverte a été prise.

### Données conservées sur votre appareil

- Dans le trousseau d’iOS : vos informations de connexion Plex (les jetons d’accès de chaque profil), l’identifiant client aléatoire et le code de verrouillage de l’app, si vous en définissez un. Le code n’est enregistré que sous une forme protégée.
- Les réglages et les profils, dont le nom de l’utilisateur Plex ainsi que le nom et les adresses du serveur.
- Les films, épisodes et autres vidéos que vous téléchargez, avec leurs sous-titres, leurs images et leurs métadonnées.
- La position de lecture, le choix de la piste audio et des sous-titres ainsi que les changements de l’état de lecture qui n’ont pas encore été envoyés à votre serveur.
- Les paroles des morceaux ainsi que les caches des données des bibliothèques, des images et des aperçus vidéo. Les données des bibliothèques comprennent aussi l’état de lecture et les notes ainsi que, pour les photos, la date et l’heure de prise de vue, les données de l’appareil photo et le lieu.

Sur votre appareil, l’app enregistre et lit des informations uniquement pour vous fournir les fonctions que vous utilisez (article 25, paragraphe 2, point 2, de la TDDDG). Le développeur ne reçoit pas ces données. Si vous sauvegardez votre iPhone, la sauvegarde contient les réglages de l’app, dont le nom de l’utilisateur Plex et les adresses du serveur, mais aucune vidéo téléchargée.

Vous pouvez effacer les caches dans les réglages de l’app. Quand vous supprimez un profil, l’app supprime de l’appareil les informations de connexion, les réglages, les téléchargements et les caches de ce profil ; il n’existe pas de fonction de déconnexion distincte. Les cookies de la page de connexion de Plex peuvent subsister jusqu’à ce que vous supprimiez l’app.

Quand vous supprimez l’app, iOS supprime les fichiers et les réglages de l’app, mais des éléments peuvent rester dans le trousseau. Si vous réinstallez Mosaik plus tard, l’app supprime les anciennes informations de connexion lors du premier lancement. Pour que vos informations de connexion disparaissent immédiatement de l’appareil, supprimez d’abord tous les profils dans **Réglages › Gérer les profils**, puis l’app ; il reste alors tout au plus l’identifiant client aléatoire. L’accès lui-même reste valable chez Plex jusqu’à ce que vous le révoquiez dans votre compte Plex.

### Autorisations

- **Face ID** (Touch ID sur certains iPhone) déverrouille un profil si vous activez le verrouillage de l’app pour ce profil. La vérification est effectuée par iOS ; l’app ne reçoit aucune donnée biométrique, seulement le résultat.
- **L’accès au réseau local** permet à l’app de joindre un serveur Plex directement sur votre réseau.

L’app n’accède ni à la position, ni à l’appareil photo, ni au micro, ni aux photos de votre iPhone.

## 5. TestFlight

Si vous testez Mosaik avec TestFlight, c’est Apple qui est responsable de ce service ; les conditions et la politique de confidentialité d’Apple s’appliquent. Apple met à la disposition du développeur des rapports de plantage, des informations d’utilisation (par exemple les installations et les sessions) et les commentaires que vous envoyez, y compris les captures d’écran et le nom ou l’adresse e-mail qui vous identifient dans TestFlight.

Le développeur utilise ces données uniquement pour trouver et corriger les erreurs de l’app. La base juridique est l’article 6, paragraphe 1, point f), du RGPD ; l’intérêt légitime est de proposer une app sans erreur. Les données ne sont utilisées que le temps nécessaire à cette fin.

## 6. Contact par e-mail

Si vous écrivez à [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), votre adresse et votre message servent uniquement à répondre à votre demande. La base juridique est l’article 6, paragraphe 1, point b), du RGPD si votre demande concerne l’utilisation de l’app, sinon l’article 6, paragraphe 1, point f), du RGPD (intérêt à répondre aux demandes). Les messages sont supprimés une fois la demande traitée, sauf si la loi impose de les conserver.

La boîte e-mail est hébergée par Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Allemagne (mailbox.org), en qualité de sous-traitant au sens de l’article 28 du RGPD.

## 7. Signalements sur GitHub

Les signalements de problèmes, les commentaires et les questions sont traités dans un [dépôt GitHub public](https://github.com/mosaikplayer/mosaik-player-ios). Ce que vous y écrivez est public. Votre compte GitHub et le traitement effectué par GitHub relèvent de la [déclaration de confidentialité de GitHub](https://docs.github.com/fr/site-policy/privacy-policies/github-general-privacy-statement). Le développeur lit et modère les contributions et y répond ; la base juridique est l’article 6, paragraphe 1, point f), du RGPD (intérêt à traiter les signalements). N’y publiez ni jetons Plex, ni adresses de serveur, ni autres données à caractère personnel ; ces informations sont supprimées dès qu’elles sont repérées.

## 8. Vos droits

Vous disposez, à l’égard du responsable du traitement, du droit d’accès (article 15 du RGPD), du droit de rectification (article 16), du droit à l’effacement (article 17), du droit à la limitation du traitement (article 18) et du droit à la portabilité des données (article 20). Pour les exercer, écrivez à l’adresse indiquée ci-dessus. Pour les données détenues par Plex, Apple ou GitHub, adressez-vous à ces entreprises ; pour les données qui se trouvent sur un serveur Plex qu’une personne partage avec vous, adressez-vous à cette personne.

**Droit d’opposition (article 21 du RGPD) :** lorsqu’un traitement est fondé sur l’article 6, paragraphe 1, point f), du RGPD, vous pouvez vous y opposer à tout moment, pour des raisons tenant à votre situation particulière. Pour vous opposer à la récupération des noms de lieux et des plans auprès d’Apple, désactivez cette fonction dans les réglages de l’app.

Vous avez également le droit d’introduire une réclamation auprès d’une autorité de contrôle de la protection des données (article 77 du RGPD), en particulier dans l’État membre de votre résidence habituelle. L’autorité compétente pour le responsable du traitement est le [commissaire à la protection des données et à la liberté de l’information du Land de Bade-Wurtemberg](https://www.baden-wuerttemberg.datenschutz.de/) (Landesbeauftragter für den Datenschutz und die Informationsfreiheit Baden-Württemberg, site en allemand).

## 9. Autres informations

- Vous n’avez pas l’obligation de fournir des données à caractère personnel. Si vous ne vous connectez pas à votre compte Plex, l’app ne peut toutefois pas lire vos contenus.
- Il n’y a ni prise de décision automatisée ni profilage (article 22 du RGPD).
- Mosaik ne s’adresse pas aux enfants et ne collecte pas sciemment de données auprès d’eux.

## 10. Modifications

Les modifications sont publiées sur cette page avec une nouvelle date de mise à jour. Les versions précédentes restent consultables dans l’[historique de la page](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).

</div>
