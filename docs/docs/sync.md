---
title: Sync and storage
description: What Mosaik copies to the iPhone, when it does so, and how to limit or clear it.
---

Mosaik keeps a copy of your library data on the iPhone. This makes grids, filters and search fast, and lets you browse when the server cannot be reached. Media files are not downloaded; playback always needs the server.

## What is synced

| Process | What it does |
| --- | --- |
| Metadata Sync | Copies titles, descriptions, cast and other library data. Filters, search and People need it. |
| Artwork Sync | Loads posters and other artwork for Movies, Series and Videos ahead of time. |
| Black Bar Detection | Checks videos for black bars stored in the picture, so the player can leave them out. |

Artwork Sync and Black Bar Detection run after Metadata Sync.

## When it runs

- **By itself:** once a day at a time iOS chooses. Under **Settings › Library Sync**, the three switches under **Schedules Sync** turn each process on or off. All are on at first.
- **By hand:** open a process under **Sync Processes** and tap **Run Now**. The page shows the progress and the last runs. **Cancel** stops a run.
- **For the libraries you are looking at:** pull down in the library.

## Storage

**Settings › Library Sync › Set Cache Limits** sets how much space each cache may use: 1 GB, 2 GB, 5 GB, 10 GB or Unlimited. Each starts at 5 GB.

| Cache | Content |
| --- | --- |
| Preview | Preview pictures for the player's timeline |
| Artwork | Posters, covers and other pictures |
| Metadata | Library data |

**Show Cache Information** shows how much each cache uses, and clears them one by one or all at once. Clearing all caches also removes the resume positions stored on the iPhone. Positions already reported to your Plex server stay there.

Each profile has its own caches.
