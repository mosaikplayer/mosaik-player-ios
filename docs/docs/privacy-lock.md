---
title: Privacy and app lock
description: How to lock a profile, and what Mosaik keeps on the iPhone.
---

## Lock a profile

Under **Settings › Privacy**, each profile can be locked. These three switches are off at first.

| Setting | What it does |
| --- | --- |
| Face ID or Touch ID | Unlocks the profile with the iPhone's sensor. |
| Passcode | Unlocks the profile with a passcode of 4 or 6 digits. |
| Privacy Blur | Hides the app's content in the app switcher. |

- With both Face ID or Touch ID and a passcode on, Mosaik asks for both, one after the other.
- The lock returns when you leave the app.
- After five wrong passcodes, Mosaik makes you wait before the next try, from 30 seconds up to 15 minutes.

A forgotten passcode cannot be reset.
{: .note .warning}

Without the passcode, you cannot open this profile again:

- **If you can open another profile:** tap **Settings › Manage Profiles › Add Profile** and set up a new profile for the same user. Your other profiles stay. **Delete On-Device Profiles** in the same place also removes the locked one.
- **If Mosaik opens with the locked profile:** delete the app and install it again.

Deleting all profiles or the app removes every profile and its downloads from the iPhone. Your server and its libraries are not affected.

## What stays on the iPhone

- **Sign-in:** the sign-in of each profile is stored in the iOS Keychain, on this device only. It is not synced to other devices.
- **Passcode:** Mosaik stores a protected check value, not the passcode itself.
- **Library data, downloads and settings:** stored per profile on the iPhone. See [Sync and storage](/docs/sync/).

Deleting a profile removes all of this from the iPhone. If you delete only the app, iOS may keep the sign-in in its Keychain. Mosaik does not use it again.

## What leaves the iPhone

Mosaik connects to Plex and to the Plex servers you choose, or for a Jellyfin profile only to the address of your Jellyfin server. With Plex, some trailers and pictures load from other servers that Plex points to. When you open a photo with a location, Mosaik sends the approximate location to Apple Maps to show the name of the place, and the photo's info shows a map of the area. **Photo Places and Maps** under **Settings › Privacy** turns both off.

Mosaik has no analytics, no advertising and no server run by the developer. The [privacy policy](/privacy/) has more about your data.

Connections that Mosaik finds by itself are encrypted. An unencrypted connection is used only when you enter such an address yourself, during setup or under **Settings › Server Info**, and confirm it.
