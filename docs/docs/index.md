---
title: Getting started
description: What you need, how to connect Mosaik to Plex, and how profiles work.
---

## What you need

- An iPhone with iOS 26 or later. Mosaik runs on iPhone only.
- A Plex account.
- A Plex Media Server that this account can access, with at least one movie, TV show, music, photo or video library.

Mosaik is an independent app and is not affiliated with or endorsed by Plex.

## Connect to Plex

1. Open Mosaik and tap **Connect to Plex**.
2. Sign in on the Plex page that opens inside the app. Mosaik never sees your Plex password.
3. If your account has Plex Home users, choose one under **Select Plex User**. A protected user asks for its 4-digit PIN.
4. Choose a server under **Select Plex Server**.
5. Under **Select Libraries**, all libraries are selected. Deselect the ones you do not want, then tap **Continue**.
6. Give the profile a name and save it.

The first time Mosaik reaches a server in your home network, iOS asks for permission to use the local network. Allow it, so that Mosaik can connect to the server directly.

After setup, Mosaik starts to copy the library data to the iPhone. Until this first sync has finished, filters and search can be incomplete. See [Sync and storage](/docs/sync/).

## Profiles

A profile is one Plex user on one server with the libraries you selected. Each profile has its own settings, sign-in, caches, downloads, app lock and appearance. You can create several profiles, also for the same user and server.

- **Switch or add a profile:** tap the profile picture at the top right, then **Switch Profile**. The sheet has an **Add** button.
- **Rename a profile or change its libraries:** open **Settings**. The card at the top has **Change Profile Name** and **Select Libraries**.
- **Delete a profile:** **Settings › Manage Profiles › Delete Current Profile**. This removes the profile's sign-in, settings, cached data and downloads from the iPhone. Your Plex server is not changed.

The Plex user and the server of a profile cannot be changed. For another user or server, add a profile.

Mosaik has no Sign Out button. To remove a sign-in from the iPhone, delete the profile.

## Check the connection

**Settings › Server Info** shows whether the server is connected, and how:

| Connection | Meaning |
| --- | --- |
| Local | Directly in the same network as the server. |
| Remote | Directly over the internet. |
| Relay | Through Plex's relay service. Plex limits its bandwidth, so video can stutter or fail. |

On the same page:

- **Custom Address:** enter the server's address if Mosaik does not find a direct connection by itself. Mosaik tries this address first and keeps it only when the same server answers.
- **Re-authenticate:** sign in again when the server rejects the profile's sign-in. All data of the profile is kept.
- **Reconnect:** check the connection again.
