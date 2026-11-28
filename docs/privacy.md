---
title: Privacy Policy
---

# Privacy Policy

Effective 28 November 2026

Mosaik is an iOS app that plays media from your own Plex Media Server. This policy explains what the app does with your data.

## Who is responsible

Steffen Klein<br>
Email: [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

## Summary

Mosaik's developer receives no personal data from the app. The app has no analytics, no tracking, no advertising and no developer-run server. It talks only to Plex and to the Plex servers you connect it to.

## Data the app sends

- **Plex account sign-in.** To sign you in, the app contacts Plex (`plex.tv`, `clients.plex.tv`) and opens Plex's sign-in page (`app.plex.tv`). Plex receives what a Plex client normally sends: a randomly generated client identifier, the app's name and version, the device type (iPhone) and the iOS version. You enter your Plex password only on Plex's own page; Mosaik never sees it. After sign-in, the app asks Plex for your account's users and servers.
- **Your Plex servers.** The app sends requests to the Plex Media Servers you choose, to browse libraries, play media, and store playback progress, watched state, ratings and playlist changes. These servers are run by you or by the person who shared them with you.
- **Images.** Posters and other artwork are loaded from your Plex server. Some image addresses that the server provides point to other hosts, for example Plex's image servers; the app loads those images from there.

Plex's handling of your data is described in [Plex's privacy policy](https://www.plex.tv/about/privacy-legal/).

## Data kept on your device

- Your Plex access token, stored in the iOS Keychain.
- Settings, profiles, an optional app passcode (stored only in a protected form), playback progress, and caches of library information, artwork and video previews.

This data stays on your device and is not sent to the developer. Deleting the app removes it. You can also clear caches and sign out in the app's settings.

## Permissions

- **Face ID** unlocks the app if you turn on the app lock. iOS performs the check; the app only learns whether it succeeded.
- **Local network** access lets the app reach a Plex server directly on your network.

## TestFlight

If you install Mosaik through Apple's TestFlight, Apple collects crash reports, usage information and the feedback you choose to send, and shares them with the developer. Apple's terms and privacy policy apply to that data. It is used only to find and fix problems in the app.

## Feedback on GitHub

Bug reports and feedback are handled in a [public GitHub repository](https://github.com/mosaikplayer/mosaik-player-ios). What you post there is public, and [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies. Please do not post Plex tokens, server addresses or other personal data. If you write by email instead, your address and message are used only to answer you.

## Children

Mosaik is not directed at children and does not knowingly collect data from them.

## Your rights

Because the developer holds no personal data from the app, there is normally nothing to access, correct or delete. If you have contacted the developer by email and want that correspondence deleted, or have any question about this policy, write to the address above. For data held by Plex, Apple or GitHub, contact those companies.

## Changes

Changes to this policy are published on this page with a new effective date. Earlier versions remain visible in the [page history](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
