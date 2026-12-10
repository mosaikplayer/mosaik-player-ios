---
title: Datenschutzerklärung / Privacy Policy
heading: false
lang: de
---

# Datenschutzerklärung {#deutsch}

[Deutsch](#deutsch) · [English](#english)

Stand: 10. Dezember 2026

Diese Datenschutzerklärung gilt für die iOS-App Mosaik, diese Website und die Kontaktwege zum Entwickler. Mosaik spielt Medien von Ihrem eigenen Plex Media Server ab.

## 1. Verantwortlicher

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Deutschland<br>
E-Mail: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Ein Datenschutzbeauftragter ist nicht benannt, weil keine Pflicht dazu besteht.

## 2. Überblick

Mosaik hat keine Analyse-, Tracking- oder Werbefunktionen und keinen Server des Entwicklers. Die App sendet dem Entwickler keine Daten. Die App spricht nur mit Plex und mit den Plex-Servern, mit denen Sie sie verbinden. Diese Website setzt keine Cookies und lädt keine Inhalte von Dritten. Sie speichert in Ihrem Browser nur dann einen Wert, wenn Sie selbst zwischen heller und dunkler Darstellung umschalten (Abschnitt 3).

Personenbezogene Daten erhält der Entwickler nur, wenn Sie ihm schreiben, ein Problem auf GitHub melden oder die App über TestFlight testen (Abschnitte 5 bis 7).

## 3. Diese Website

Diese Website wird von GitHub Pages bereitgestellt, einem Dienst der GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. Beim Aufruf einer Seite verarbeitet GitHub die technisch nötigen Daten, insbesondere Ihre IP-Adresse, Datum und Uhrzeit, die aufgerufene Seite und Angaben zu Ihrem Browser. Nach eigener Angabe speichert GitHub die IP-Adresse aus Sicherheitsgründen.

Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO. Das berechtigte Interesse liegt darin, die Seiten sicher und zuverlässig auszuliefern. Der Entwickler hat keinen Zugriff auf diese Protokolle. Die Datenübermittlung in die USA stützt sich auf den Angemessenheitsbeschluss der EU-Kommission zum EU-U.S. Data Privacy Framework (Art. 45 DSGVO); GitHub ist danach zertifiziert. Einzelheiten und Speicherdauer: [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Helle und dunkle Darstellung

Ohne Ihr Zutun folgt die Website der Einstellung Ihres Geräts und speichert nichts. Wenn Sie die Darstellung mit dem Schalter in der Kopfzeile selbst wählen, speichert die Website diese Wahl im lokalen Speicher Ihres Browsers (`localStorage`) unter dem Schlüssel `theme` mit dem Wert `light` oder `dark`, damit die Wahl auf den nächsten Seiten und bei späteren Besuchen erhalten bleibt. Der Wert bleibt in Ihrem Browser. Er wird weder an GitHub noch an den Entwickler übertragen und enthält keine Kennung.

Die Speicherung ist nach § 25 Abs. 2 Nr. 2 TDDDG ohne Einwilligung zulässig, weil sie unbedingt erforderlich ist, um die von Ihnen ausdrücklich gewünschte Darstellung bereitzustellen. Sie entfernen den Wert mit „Use system setting“ in der Fußzeile oder indem Sie die Websitedaten in Ihrem Browser löschen.

## 4. Die App

### Daten, die die App sendet

- **Anmeldung bei Plex.** Zur Anmeldung kontaktiert die App Plex (`plex.tv`, `clients.plex.tv`) und öffnet die Anmeldeseite von Plex (`app.plex.tv`). Plex erhält, was ein Plex-Client üblicherweise sendet: eine zufällig erzeugte Client-Kennung, Name und Version der App, den Gerätetyp (iPhone) und die iOS-Version. Ihr Plex-Passwort geben Sie nur auf der Seite von Plex ein; Mosaik sieht es nie. Nach der Anmeldung fragt die App bei Plex die Benutzer und Server Ihres Kontos ab.
- **Ihre Plex-Server.** Die App sendet Anfragen an die Plex Media Server, die Sie auswählen, um Bibliotheken anzuzeigen, Medien abzuspielen und Wiedergabefortschritt, Gesehen-Status, Bewertungen und Playlist-Änderungen zu speichern. Diese Server betreiben Sie selbst oder die Person, die sie mit Ihnen teilt.
- **Bilder.** Cover und andere Bilder lädt die App von Ihrem Plex-Server. Manche Bildadressen, die der Server liefert, verweisen auf andere Server, etwa die Bildserver von Plex; die App lädt diese Bilder dann von dort.

Diese Daten fließen auf Ihre Veranlassung direkt zwischen Ihrem Gerät und Plex bzw. Ihren Servern; der Entwickler erhält sie nicht. Für die Verarbeitung durch Plex ist Plex verantwortlich: [Datenschutzerklärung von Plex](https://www.plex.tv/about/privacy-legal/).

### Daten auf Ihrem Gerät

- Ihr Plex-Zugangstoken, gespeichert im iOS-Schlüsselbund.
- Einstellungen, Profile, ein optionaler App-Code (nur in geschützter Form gespeichert), Wiedergabefortschritt sowie Caches für Bibliotheksdaten, Bilder und Videovorschauen.

Die App speichert Informationen auf Ihrem Gerät nur, soweit das für die von Ihnen gewünschte Funktion unbedingt erforderlich ist (§ 25 Abs. 2 Nr. 2 TDDDG). Diese Daten verlassen Ihr Gerät nicht in Richtung des Entwicklers. Wenn Sie die App löschen, werden sie entfernt. Caches leeren und abmelden können Sie auch in den Einstellungen der App.

### Berechtigungen

- **Face ID** entsperrt die App, wenn Sie die App-Sperre einschalten. Die Prüfung führt iOS durch; die App erfährt nur, ob sie erfolgreich war.
- **Lokales Netzwerk** erlaubt der App, einen Plex-Server direkt in Ihrem Netzwerk zu erreichen.

## 5. TestFlight

Wenn Sie Mosaik über TestFlight von Apple testen, ist Apple für diesen Dienst verantwortlich; es gelten die Bedingungen und die Datenschutzerklärung von Apple. Apple stellt dem Entwickler Absturzberichte, Nutzungsinformationen (etwa Installationen und Sitzungen) und das Feedback zur Verfügung, das Sie senden, einschließlich Bildschirmfotos und des Namens oder der E-Mail-Adresse, unter der TestFlight Sie führt.

Der Entwickler nutzt diese Daten nur, um Fehler in der App zu finden und zu beheben. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse ist eine fehlerfreie App. Die Daten werden nur so lange verwendet, wie es dafür nötig ist.

## 6. Kontakt per E-Mail

Wenn Sie an [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org) schreiben, werden Ihre Adresse und Ihre Nachricht nur verwendet, um Ihre Anfrage zu beantworten. Rechtsgrundlage ist Art. 6 Abs. 1 lit. b DSGVO, soweit es um die Nutzung der App geht, sonst Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Beantwortung von Anfragen). Die Nachrichten werden gelöscht, wenn die Anfrage erledigt ist, sofern keine gesetzliche Aufbewahrungspflicht besteht.

Das E-Mail-Postfach betreibt die Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin (mailbox.org), als Auftragsverarbeiter nach Art. 28 DSGVO.

## 7. Meldungen auf GitHub

Fehlerberichte, Feedback und Fragen werden in einem [öffentlichen GitHub-Repository](https://github.com/mosaikplayer/mosaik-player-ios) bearbeitet. Was Sie dort schreiben, ist öffentlich. Für Ihr GitHub-Konto und die Verarbeitung durch GitHub gilt die [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Der Entwickler liest, beantwortet und moderiert Beiträge; Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO (Interesse an der Bearbeitung von Meldungen). Veröffentlichen Sie dort bitte keine Plex-Tokens, Serveradressen oder andere personenbezogenen Daten; solche Angaben werden entfernt, sobald sie bemerkt werden.

## 8. Ihre Rechte

Sie haben gegenüber dem Verantwortlichen das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18) und Datenübertragbarkeit (Art. 20). Schreiben Sie dazu an die oben genannte Adresse. Für Daten bei Plex, Apple oder GitHub wenden Sie sich an diese Unternehmen.

**Widerspruchsrecht (Art. 21 DSGVO):** Soweit eine Verarbeitung auf Art. 6 Abs. 1 lit. f DSGVO beruht, können Sie ihr aus Gründen, die sich aus Ihrer besonderen Situation ergeben, jederzeit widersprechen.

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

Effective 10 December 2026

This privacy policy covers the Mosaik iOS app, this website and the ways of contacting the developer. Mosaik plays media from your own Plex Media Server.

## 1. Controller

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Germany<br>
Email: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

No data protection officer is appointed, because none is required.

## 2. Summary

Mosaik has no analytics, tracking or advertising and no developer-run server. The app sends no data to the developer. It talks only to Plex and to the Plex servers you connect it to. This website sets no cookies and loads no content from third parties. It stores a value in your browser only when you yourself switch between the light and the dark appearance (section 3).

The developer receives personal data only if you write to the developer, report a problem on GitHub or test the app through TestFlight (sections 5 to 7).

## 3. This website

This website is served by GitHub Pages, a service of GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. When you open a page, GitHub processes the data needed to deliver it, in particular your IP address, date and time, the page requested and details of your browser. GitHub states that it stores the IP address for security purposes.

The legal basis is Art. 6(1)(f) GDPR. The legitimate interest is delivering the pages securely and reliably. The developer has no access to these logs. The transfer to the USA relies on the European Commission's adequacy decision for the EU-U.S. Data Privacy Framework (Art. 45 GDPR), under which GitHub is certified. Details and retention periods: [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Light and dark appearance

Unless you act, the website follows your device's setting and stores nothing. If you choose the appearance yourself with the switch in the header, the website stores that choice in your browser's local storage (`localStorage`) under the key `theme` with the value `light` or `dark`, so that the choice is kept on the next pages and on later visits. The value stays in your browser. It is not sent to GitHub or to the developer and contains no identifier.

Storing it is permitted without consent under § 25(2) no. 2 TDDDG, because it is strictly necessary to provide the appearance you explicitly asked for. You remove the value with "Use system setting" in the footer or by deleting the website data in your browser.

## 4. The app

### Data the app sends

- **Plex account sign-in.** To sign you in, the app contacts Plex (`plex.tv`, `clients.plex.tv`) and opens Plex's sign-in page (`app.plex.tv`). Plex receives what a Plex client normally sends: a randomly generated client identifier, the app's name and version, the device type (iPhone) and the iOS version. You enter your Plex password only on Plex's own page; Mosaik never sees it. After sign-in, the app asks Plex for your account's users and servers.
- **Your Plex servers.** The app sends requests to the Plex Media Servers you choose, to browse libraries, play media, and store playback progress, watched state, ratings and playlist changes. These servers are run by you or by the person who shared them with you.
- **Images.** Posters and other artwork are loaded from your Plex server. Some image addresses that the server provides point to other hosts, for example Plex's image servers; the app loads those images from there.

This data travels at your request directly between your device and Plex or your servers; the developer does not receive it. Plex is responsible for its own processing: [Plex's privacy policy](https://www.plex.tv/about/privacy-legal/).

### Data kept on your device

- Your Plex access token, stored in the iOS Keychain.
- Settings, profiles, an optional app passcode (stored only in a protected form), playback progress, and caches of library information, artwork and video previews.

The app stores information on your device only as far as strictly necessary for the features you use (§ 25(2) no. 2 TDDDG). This data is not sent to the developer. Deleting the app removes it. You can also clear caches and sign out in the app's settings.

### Permissions

- **Face ID** unlocks the app if you turn on the app lock. iOS performs the check; the app only learns whether it succeeded.
- **Local network** access lets the app reach a Plex server directly on your network.

## 5. TestFlight

If you test Mosaik through Apple's TestFlight, Apple is responsible for that service, and Apple's terms and privacy policy apply. Apple gives the developer crash reports, usage information (such as installs and sessions) and the feedback you send, including screenshots and the name or email address under which TestFlight lists you.

The developer uses this data only to find and fix problems in the app. The legal basis is Art. 6(1)(f) GDPR; the legitimate interest is an app that works. The data is used only as long as that requires.

## 6. Contact by email

If you write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), your address and message are used only to answer you. The legal basis is Art. 6(1)(b) GDPR where your message concerns using the app, otherwise Art. 6(1)(f) GDPR (interest in answering enquiries). Messages are deleted once the matter is settled, unless the law requires keeping them.

The mailbox is run by Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Germany (mailbox.org), as a processor under Art. 28 GDPR.

## 7. Reports on GitHub

Bug reports, feedback and questions are handled in a [public GitHub repository](https://github.com/mosaikplayer/mosaik-player-ios). What you post there is public. Your GitHub account and GitHub's processing are covered by [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). The developer reads, answers and moderates posts; the legal basis is Art. 6(1)(f) GDPR (interest in handling reports). Please do not post Plex tokens, server addresses or other personal data there; the developer removes such details once noticed.

## 8. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18) and data portability (Art. 20). Write to the address above. For data held by Plex, Apple or GitHub, contact those companies.

**Right to object (Art. 21 GDPR):** Where processing is based on Art. 6(1)(f) GDPR, you may object to it at any time on grounds relating to your particular situation.

You also have the right to lodge a complaint with a data protection supervisory authority (Art. 77 GDPR), in particular in the member state where you live. The authority responsible for the controller is the [State Commissioner for Data Protection and Freedom of Information of Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/).

## 9. Further information

- You are not obliged to provide personal data. Without a Plex sign-in, however, the app cannot play your media.
- There is no automated decision-making or profiling (Art. 22 GDPR).
- Mosaik is not directed at children and does not knowingly collect data from them.

## 10. Changes

Changes are published on this page with a new effective date. Earlier versions remain visible in the [page history](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).

</div>
