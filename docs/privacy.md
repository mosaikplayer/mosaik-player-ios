---
title: Privacy Policy
---

The [German text](/de/privacy/) is the legally binding version. This is a translation.

Effective 2 January 2027

This privacy policy covers the Mosaik iOS app, this website and the ways of contacting the developer. Mosaik plays media from your own Plex Media Server or Jellyfin server.

## 1. Controller

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Germany<br>
Email: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

No data protection officer is appointed, because none is required.

## 2. Summary

Mosaik has no analytics, tracking or advertising and no developer-run server. The app sends no data to the developer. It connects to Plex and to the Plex servers you choose, or to the Jellyfin server whose address you enter. It loads some pictures and videos from other servers that Plex or your Plex server points to. When you open a photo that has the place where it was taken stored in it, it asks Apple for the name of the place and a map; you can turn this off (section 4). When your iPhone is signed in to iCloud, the app reads the list of profiles that Mosaik stored in your iCloud; if you turn on iCloud Sync for a profile, that profile and its settings are stored in your own iCloud (section 4). This website sets no cookies and loads no content from third parties. It stores a value in your browser only when you yourself switch between the light and the dark appearance or choose a language (section 3).

The developer receives personal data only if you write to the developer, report a problem on GitHub or test the app through TestFlight (sections 5 to 7).

## 3. This website

This website is served by GitHub Pages, a service of GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA. When you open a page, GitHub processes the data needed to deliver it, in particular your IP address, date and time, the page requested and details of your browser. GitHub states that it stores the IP address for security purposes.

The legal basis is Art. 6(1)(f) GDPR. The legitimate interest is delivering the pages securely and reliably. The developer has no access to these logs. The transfer to the USA relies on the European Commission's adequacy decision for the EU-U.S. Data Privacy Framework (Art. 45 GDPR), under which GitHub is certified. Details and retention periods: [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

### Light and dark appearance

Unless you act, the website follows your device's setting and stores nothing. If you choose the appearance yourself with the switch in the header, the website stores that choice in your browser's local storage (`localStorage`) under the key `theme` with the value `light` or `dark`, so that the choice is kept on the next pages and on later visits. The value stays in your browser. It is not sent to GitHub or to the developer and contains no identifier.

Storing it is permitted without consent under § 25(2) no. 2 TDDDG, because it is strictly necessary to provide the appearance you explicitly asked for. You remove the value by deleting the website data in your browser.

### Language of the website

Unless you act, the home page opens in the first language from your browser's language settings in which the website is available, or otherwise in English. If you come from another page of this website, the home page does not switch the language; to determine this, it checks which page you came from. The website evaluates this information only in your browser and stores nothing in doing so. If you choose a language yourself in the “Language” menu in the header or footer, the website stores that choice in your browser's local storage (`localStorage`) under the key `language` with the value `de`, `en`, `es`, `fr` or `pt-BR`, so that the home page also opens in that language on later visits. The stored value stays in your browser. It is not sent to GitHub or to the developer and contains no identifier.

Storing this value is also permitted without consent under § 25(2) no. 2 TDDDG, because it is strictly necessary to provide the language you explicitly asked for. You remove the value by deleting the website data in your browser.

## 4. The app

### Data the app sends

- **Plex account sign-in.** To sign you in, the app contacts Plex (`plex.tv`, `clients.plex.tv`) and opens Plex's sign-in page (`app.plex.tv`). Plex receives what a Plex client normally sends: a randomly generated client identifier, the app's name and version, the device type (iPhone) and the operating system (iOS). You enter your Plex password only on Plex's own page; Mosaik never sees it. You enter the PIN of a protected Plex Home user in Mosaik; the app sends it to Plex and does not store it.
- **Connection to Plex.** After sign-in, the app uses your Plex access token to ask Plex for your account's users and servers. It asks for your Plex user and the servers again later, for example when you open the app or change networks. It also asks Plex for your IP address, to tell whether you are on the same network as your server.
- **Your Plex servers.** The app sends requests to the Plex Media Servers you choose, to show and sync libraries, play and download media, and store playback progress, watched state, ratings, favorites, playlists, collections and the choice of audio track and subtitles. The sync also runs in the background. The servers receive your Plex access token, the client identifier, the app's name and version, the device type and the iOS version, and during playback also technical details such as the loading time and the type of network connection. These servers are run by you or by the person who shared them with you. If a server cannot be reached directly, the connection may run through Plex's relay service.
- **Your Jellyfin server.** If you create a profile for a Jellyfin server, the app connects only to the address you enter; Plex is not involved. To sign you in, it sends your user name and password to that server and does not store the password. With Quick Connect, it sends an identifier that belongs to the code shown instead of the password. The server also receives the app's name and version, the kind of device (“iPhone”), details of the iOS version, a random identifier for each profile and, after sign-in, the access token that it issued itself. The app sends it requests to show and sync libraries, also in the background, and to play and download media. During playback it tells the server which video formats your device can play, what is played, at which position, whether playback is paused and which audio track and subtitles are chosen. When you change the watched state, favorites, playlists or collections, it also sends these changes and the names you give. The server is run by you or by the person who gives you access to it. If its address has no encryption (`http://`), others on the networks that the connection uses can read this data, including the password; the app asks you before it uses such an address.
- **Images, trailers and extras from Plex.** Posters, other pictures and videos are loaded from your Plex server. Some addresses that the server provides point to other servers, for example Plex's image servers or the provider of a trailer; the app loads those pictures and videos from there. The other server learns what is requested, but receives neither your Plex access token nor the client identifier. This also applies to profile pictures of Plex users that are not stored at Plex itself.
- **Place names and maps from Apple.** For a photo, the app shows the name of the place where it was taken. To do this, it sends the place stored in the photo, rounded to about one kilometer, to Apple's map service as soon as you open the photo. Nothing is sent for photos you do not open or only swipe past quickly. When you open the photo's info or the large map, the app loads the map section around the exact place from Apple; Apple thereby learns which area is shown. You turn both off under **Settings › Privacy › Photo Places and Maps**. The app does not send Apple the photo itself, its file name, your sign-in to Plex or Jellyfin or the location of your device.
- **iCloud Sync.** iCloud Sync is a switch of each profile, **Sync This Profile with iCloud**, in **Settings**. It is off until you turn it on; a profile that you set up from iCloud starts with it on. When your iPhone is signed in to iCloud, the app reads the list of profiles that Mosaik stored in your iCloud, so that it can offer them to you; it stores no profile and no setting there before iCloud Sync is on for a profile. While iCloud Sync is on for a profile, the app stores that profile and its settings in your own iCloud, at Apple, so that they appear on your other devices that use the same Apple Account. For each profile, this is its name, your user name on the server, the identifiers of the user and of the server, the identifiers of the libraries the profile shows and, for a Jellyfin server, its addresses; they are stored encrypted in your private iCloud database. The settings are how the app looks, the order of the tabs, the sort orders, and the settings for playback, the privacy blur, places in photos, library synchronization with its cache limits, and downloads. Passwords, PINs, access tokens, the app lock and the addresses of Plex servers are never part of it; you sign in once on each device. The developer has no access to this data. **Settings › Manage Profiles** shows which profiles of this device are synchronized and which profiles in your iCloud are not on this device. If you turn iCloud Sync off for a profile, what is already stored stays in your iCloud. You delete it there with **Delete All iCloud Profiles**, which removes everything Mosaik stored in your iCloud and keeps the profiles on your devices, with **Delete from This Device and iCloud**, which the app offers when you delete a profile that has iCloud Sync on or choose **Delete On-Device Profiles**, with **Delete from iCloud** for a profile that is not on this device, or in the iCloud settings of your iPhone.

This data travels between your device and the services and servers named; the developer does not receive it. Each of these services and servers also receives your IP address. Their operators are responsible for any further processing; for Apple in the European Economic Area, this is Apple Distribution International Limited in Ireland. Plex and Apple may also process data in the USA. Their policies explain on what basis they do so and how long they keep data: [Plex's privacy policy](https://www.plex.tv/about/privacy-legal/), [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/) and [Apple's privacy policy](https://www.apple.com/legal/privacy/en-ww/).

To the extent that the developer is responsible for sending this data, the legal basis is Art. 6(1)(b) GDPR, because the features you use require it. For the data sent to Apple, it is Art. 6(1)(f) GDPR; the legitimate interest is showing where the photo you opened was taken.

### Data kept on your device

- In the iOS Keychain: your sign-in to Plex or Jellyfin (the access tokens of each profile), the random client identifier, a separate random identifier for each Jellyfin profile and, if you set one, the app passcode. The passcode is stored only in a protected form.
- Settings and profiles, including the name of the Plex or Jellyfin user and the name and addresses of the server.
- Movies, episodes and other videos you download, with subtitles, pictures and information about the title.
- Playback progress, the choice of audio track and subtitles, and changes to the watched state that have not yet been sent to your server.
- Lyrics, and caches of library information, artwork and video previews. The library information also includes watched state and ratings, and for photos when and where they were taken and details of the camera.

The app stores and reads information on your device only to provide the features you use (§ 25(2) no. 2 TDDDG). The developer does not receive this data. If you back up your iPhone, the backup contains the app's settings, including the name of the Plex or Jellyfin user and the server addresses, but no downloaded videos.

You can clear caches in the app's settings. When you delete a profile, the app removes its sign-in, settings, downloads and caches from the device. For a profile with iCloud Sync on, you can also remove only its sign-in from this device and keep its data (**Sign Out on This Device**); otherwise there is no separate sign-out. For a Jellyfin profile, the app also signs out on the server if it can be reached. Cookies of Plex's sign-in page may stay until you delete the app.

When you delete the app, iOS removes its files and settings, but entries in the Keychain may remain. If you install Mosaik again later, the app removes old sign-ins when it first starts. To remove your sign-in from the device at once, first delete all profiles under **Settings › Manage Profiles** and then the app; at most the random client identifier then remains. The access itself stays valid at Plex until you revoke it in your Plex account. At a Jellyfin server it ends when you delete the profile; if the server could not be reached then, its administrator can remove the access under “Devices”.

### Permissions

- **Face ID** (Touch ID on some iPhones) unlocks a profile if you turn on the app lock for it. iOS performs the check; the app receives no biometric data, only the result.
- **Local network** access lets the app reach a Plex or Jellyfin server directly on your network.

The app does not access the location of your device, your camera, your microphone or the photos on your iPhone.

## 5. TestFlight

If you test Mosaik through Apple's TestFlight, Apple is responsible for that service, and Apple's terms and privacy policy apply. Apple gives the developer crash reports, usage information (such as installs and sessions) and the feedback you send, including screenshots and the name or email address under which TestFlight lists you.

The developer uses this data only to find and fix problems in the app. The legal basis is Art. 6(1)(f) GDPR; the legitimate interest is an app that works. The data is used only as long as that requires.

## 6. Contact by email

If you write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), your address and message are used only to answer you. The legal basis is Art. 6(1)(b) GDPR where your message concerns using the app, otherwise Art. 6(1)(f) GDPR (interest in answering enquiries). Messages are deleted once the matter is settled, unless the law requires keeping them.

The mailbox is run by Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Germany (mailbox.org), as a processor under Art. 28 GDPR.

## 7. Reports on GitHub

Bug reports, feedback and questions are handled in a [public GitHub repository](https://github.com/mosaikplayer/mosaik-player-ios). What you post there is public. Your GitHub account and GitHub's processing are covered by [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). The developer reads, answers and moderates posts; the legal basis is Art. 6(1)(f) GDPR (interest in handling reports). Please do not post access tokens, server addresses or other personal data there; the developer removes such details once noticed.

## 8. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18) and data portability (Art. 20). Write to the address above. For data held by Plex, Apple or GitHub, contact those companies; for data on a Plex or Jellyfin server that someone shares with you, contact that person.

**Right to object (Art. 21 GDPR):** Where processing is based on Art. 6(1)(f) GDPR, you may object to it at any time on grounds relating to your particular situation. You object to the lookup of place names and maps at Apple by turning it off in the app's settings.

You also have the right to lodge a complaint with a data protection supervisory authority (Art. 77 GDPR), in particular in the member state where you live. The authority responsible for the controller is the [State Commissioner for Data Protection and Freedom of Information of Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/).

## 9. Further information

- You are not obliged to provide personal data. Without signing in to Plex or a Jellyfin server, however, the app cannot play your media.
- There is no automated decision-making or profiling (Art. 22 GDPR).
- Mosaik is not directed at children and does not knowingly collect data from them.

## 10. Changes

Changes are published on this page with a new effective date. Earlier versions remain visible in the [page history](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
