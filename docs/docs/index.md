---
title: Getting started
description: What you need, how to connect Mosaik to Plex or Jellyfin, and how profiles work.
---

## What you need

- An iPhone with iOS 26 or later. Mosaik runs on iPhone only.
- For Plex: a Plex account, and a Plex Media Server that this account can access.
- For Jellyfin: the address of a Jellyfin server, version 12 or later, and a user on it.
- On the server, at least one library with movies, TV shows, music, photos or videos.

Mosaik is an independent app and is not affiliated with or endorsed by Plex or the Jellyfin project.

## Connect to Plex

1. Open Mosaik and tap **Connect to Plex**.
2. Sign in on the Plex page that opens inside the app. Mosaik never sees your Plex password.
3. If your account has Plex Home users, choose one under **Select Plex User**. A protected user asks for its 4-digit PIN.
4. Choose a server under **Select Plex Server**.
5. Under **Select Libraries**, all libraries are selected. Deselect the ones you do not want, then tap **Continue**.
6. Give the profile a name and save it.

## Connect to Jellyfin

1. Open Mosaik and tap **Connect to Jellyfin**.
2. Enter the address of your server as in the browser. `https://` is added when you type nothing else. Without encryption, type `http://` and the port, which is usually 8096.
3. Sign in with your user name and password. Mosaik sends the password only to your server and does not store it. If your server allows it, tap **Use Quick Connect** instead and enter the code where you are already signed in to Jellyfin.
4. Under **Select Libraries**, all libraries are selected. Deselect the ones you do not want, then tap **Continue**.
5. Give the profile a name and save it.

Mosaik uses an unencrypted address only for an IP address or a name in your home network, and only after you confirm it. Others on the network can then read your password and what you play.

## After setup

The first time Mosaik reaches a server in your home network, iOS asks for permission to use the local network. Allow it, so that Mosaik can connect to the server directly.

After setup, Mosaik starts to copy the library data to the iPhone. Until this first sync has finished, filters and search can be incomplete. See [Sync and storage](/docs/sync/).

## Profiles

A profile is one user on one server with the libraries you selected. Each profile has its own settings, sign-in, caches, downloads, app lock and appearance. You can create several profiles, also for the same user and server.

- **Switch or add a profile:** tap the profile picture at the top right, then **Switch Profile**. The sheet has an **Add** button.
- **Rename a profile or change its libraries:** open **Settings**. The card at the top has **Change Profile Name** and **Select Libraries**.
- **Delete a profile:** open **Settings › Manage Profiles** and tap the trash button next to the profile. This removes the profile's sign-in, settings, cached data and downloads from the iPhone. Your server is not changed.

The user and the server of a profile cannot be changed. For another user or server, add a profile.

Mosaik has no Sign Out button. To remove a sign-in from the iPhone, delete the profile.

## Check the connection

**Settings › Server Info** shows whether the server is connected, and how:

| Connection | Meaning |
| --- | --- |
| Local | Directly in the same network as the server. |
| Remote | Directly over the internet. |
| Relay | Plex only: through Plex's relay service. Plex limits its bandwidth, so video can stutter or fail. |

On the same page:

- **Custom Address**, for Plex: enter the server's address if Mosaik does not find a direct connection by itself. Mosaik tries this address first and keeps it only when the same server answers.
- **Address**, for Jellyfin: change it when your server has a new one. Mosaik keeps it only when the same server answers.
- **Reauthenticate:** sign in again when the server rejects the profile's sign-in. All data of the profile is kept.
- **Reconnect:** check the connection again.
