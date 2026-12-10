---
title: Support
layout: support
description: How to report a bug, send feedback, or reach the developer.
faq_title: Common questions
faq:
  - q: The player says "Direct Play unavailable". What can I do?
    a: "Mosaik plays only the original file and never asks the server to convert it. The message names the reason the server gave. A movie split into several files is not supported. See [Playback](/docs/playback/)."
  - q: Video stutters or does not start when I am away from home.
    a: "Open **Settings › Server Info**. If the connection is **Relay**, Plex limits its bandwidth. Set up remote access on your Plex server, or enter the server's address under **Custom Address**."
  - q: Filters or search miss items.
    a: "They use the library data on the iPhone. Open **Settings › Library Sync › Metadata Sync** and check that a sync has finished, or tap **Run Now**."
  - q: Mosaik does not find my server at home.
    a: "Check that Mosaik may use the local network: iOS **Settings › Privacy & Security › Local Network**. If the server is still not found, enter its address under **Settings › Server Info › Custom Address**."
  - q: I forgot the passcode of a profile.
    a: "A passcode cannot be reset. Delete the profile and set it up again. See [Privacy and app lock](/docs/privacy-lock/)."
  - q: How do I sign out?
    a: "Delete the profile under **Settings › Manage Profiles**. This removes its sign-in and cached data from the iPhone."
---

## Report a bug or send feedback

Use the forms in the [issue tracker](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). You need a free GitHub account. For questions and ideas, use [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions).

A good bug report says:

- what you did, what happened, and what you expected;
- the app version and build (shown in TestFlight or in iOS Settings), your iOS version and iPhone model;
- for playback problems: the kind of file (container, video and audio format, resolution) and whether it happens with every file or only some.

## What never to post

Issues and discussions are public. Do not post Plex tokens, passwords, server addresses, account email addresses, or screenshots that show them.

## Other contact

If you cannot use GitHub, write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Security problems: see the [security policy](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik is an independent app and is not affiliated with Plex. For problems with your Plex server or Plex account, use [Plex support](https://support.plex.tv/).
