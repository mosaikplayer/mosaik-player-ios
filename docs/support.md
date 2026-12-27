---
title: Support
layout: support
description: How to report a bug, send feedback, or reach the developer.
faq_title: Common questions
faq:
  - q: The player says "Direct Play unavailable". What can I do?
    a: "Mosaik starts a video from your server with the original file. The message names the reason why that did not work. A movie split into several files is not supported. **Video Quality** does not help here, because it can be changed only once a video plays."
  - q: Video stutters or does not start when I am away from home.
    a: "Open **Settings › Server Info**. With Plex, a **Relay** connection has a limited bandwidth: set up remote access on your Plex server, or enter the server's address under **Custom Address**. With both kinds of server, a lower **Video Quality** in the player helps on a slow connection."
  - q: Filters or search miss items.
    a: "They use the library data on the iPhone. Open **Settings › Library Sync › Metadata Sync** and check that a sync has finished, or tap **Run Now**."
  - q: Mosaik does not find my server at home.
    a: "Check that Mosaik may use the local network: iOS **Settings › Privacy & Security › Local Network**. If you already have a profile and the server is still not found, enter its address under **Settings › Server Info**: **Custom Address** for Plex, **Address** for Jellyfin."
  - q: I forgot the passcode of a profile.
    a: "A passcode cannot be reset. If you can open another profile, set up a new profile for the same user under **Settings › Manage Profiles › Add Profile**. If Mosaik opens with the locked profile, delete the app and install it again. This removes all profiles and their downloads from the iPhone. See [Privacy and app lock](/docs/privacy-lock/)."
  - q: How do I sign out?
    a: "Delete the profile under **Settings › Manage Profiles**. This removes its sign-in, settings, cached data and downloads from the iPhone."
---

## Report a bug or send feedback

Use the forms in the [issue tracker](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). You need a free GitHub account. For questions and ideas, use [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions).

A good bug report says:

- what you did, what happened, and what you expected;
- the app version and build (in Mosaik under **Settings › About**), your iOS version and iPhone model;
- for playback problems: the kind of file (container, video and audio format, resolution) and whether it happens with every file or only some.

## What never to post

Issues and discussions are public. Do not post access tokens, passwords, server addresses, account email addresses, or screenshots that show them.

## Other contact

If you cannot use GitHub, write to [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Security problems: see the [security policy](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik is an independent app and is not affiliated with Plex or the Jellyfin project. For problems with your server or account, use [Plex support](https://support.plex.tv/) or the [Jellyfin help page](https://jellyfin.org/contact/).
