---
title: Sync and storage
description: What Mosaik copies to the iPhone, how to download videos, and how to limit or free up the space used.
---

Mosaik keeps a copy of your library data on the iPhone. This makes grids, filters and search fast, and lets you browse when the server cannot be reached. The sync does not copy videos, music or photos. To watch videos without the server, [download](#downloads) them.

## What is synced

| Process | What it does |
| --- | --- |
| Metadata Sync | Copies titles, descriptions, cast and other library data. Filters, search and People need it. |
| Artwork Sync | Loads posters and other artwork for Movies, Series and Videos ahead of time. |
| Black Bar Detection | Checks videos for black bars stored in the picture, so the player can leave them out. |

## When it runs

- **After setup:** Metadata Sync starts right away.
- **By itself:** once a day at a time iOS chooses, while the iPhone is charging and online. Metadata Sync runs first, then Artwork Sync and Black Bar Detection. Under **Settings › Library Sync**, the three switches under **Schedules Sync** turn each process on or off. All are on at first.
- **By hand:** open a process under **Sync Processes** and tap **Run Now**. The page shows the progress and the last runs. **Cancel** stops a run.
- **For the libraries you are looking at:** pull down in the library. This runs only Metadata Sync. In Photos, it covers all photo libraries.

## Downloads

You can download movies, episodes, whole seasons and the videos in the Videos tab, and play them without the server. Music and photos cannot be downloaded.

1. Tap a movie, episode or video to open its details, then tap **Download** in the **…** menu. For a season, the entry is **Download Season**. The player's **…** menu has **Download** too.
2. Choose a quality. The list shows the size of each one.

| Quality | What you get |
| --- | --- |
| **Original** | The unchanged file, with all its audio tracks and subtitles. |
| Lower qualities, from 1080p to 480p | A smaller file that your server converts first. It has one audio track, and the subtitle you selected for the video is part of the picture. Converting needs a Plex Pass. |

- The server's owner must allow downloads for your Plex account.
- Downloads continue when you leave Mosaik, but not when you swipe it away in the app switcher. A converted file may also have to wait until you open Mosaik again.
- In the tile view, a finished download has an arrow on its cover. The **Downloaded** filter shows only finished downloads. In Series, one downloaded episode is enough for both.
- If you watch without a connection, Mosaik later tells your Plex server where you stopped and whether you finished.
- To delete a download, tap **Remove Download** in the **…** menu.

**Settings › Downloads** has these options:

| Setting | What it does |
| --- | --- |
| WiFi only | Downloads only over Wi-Fi. On at first. |
| Simultaneous Downloads | One, two or three at the same time. One at first. |
| Maximum storage | Pauses downloads before they use more storage than you choose here. No limit at first. |
| Keep free | Pauses downloads before the free storage on the iPhone falls below the amount you choose here. No limit at first. |
| Delete after watched | Deletes a download after you have watched it. Off at first. |

**Download Queue** on the same page shows what is still downloading. You can pause, resume or cancel it there. **Manage Downloads** lists the finished downloads and the storage they use. You can delete one or all of them there.

## Storage

**Settings › Library Sync › Set Cache Limits** sets how much space each cache may use: 1 GB, 2 GB, 5 GB, 10 GB or Unlimited. Each starts at 5 GB.

| Cache | Content |
| --- | --- |
| Preview | Preview pictures for the player's timeline |
| Artwork | Posters, covers and other pictures |
| Metadata | Library data |

**Show Cache Information** shows how much each cache uses. You can clear the caches there, one by one or all at once. Stored lyrics are listed there too; they have no size limit. Clearing all caches also removes the resume positions stored on the iPhone. Positions already reported to your Plex server stay there.

Downloads are not caches: the cache limits do not apply to them, and clearing the caches does not delete them. Downloads are not part of an iPhone backup.

Each profile has its own caches and downloads. Deleting a profile deletes both.
