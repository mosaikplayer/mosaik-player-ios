---
title: Playback
description: How Mosaik plays video and music, and what the player controls do.
---

## Original files only

Mosaik always plays the original file from your server and decodes it on the iPhone. It never asks the server to convert a file.

- If the server does not allow this for a file, the player shows **Direct Play unavailable** with the reason.
- A movie that is split into several files is not supported.

## Video player

**Tap** the picture to show or hide the controls.

| Control | What it does |
| --- | --- |
| Timeline | Drag to move through the video. Move your finger up, away from the bar, for finer steps. A preview picture appears when the server has preview thumbnails. |
| Skip buttons | Jump 15 seconds back or forward. |
| Title | Opens the details of the movie or episode. |
| Lock button | Keeps the current orientation. |
| Full and Max button | Full shows the whole picture. Max fills the screen. |
| **…** menu | **Audio Stream** and **Subtitles**. |
| Queue button | Shown when more items follow, for example the next episodes. |

Gestures on the picture:

- **Pinch** to zoom, then **drag** to move the picture.
- **Swipe down** to shrink the player to a miniplayer above the tab bar.

The player has no speed control, no sleep timer and no button to skip intros or credits.

### Audio and subtitles

- Mosaik saves your audio and subtitle choice to Plex. In a series, the language choice also applies to later episodes.
- Subtitles can be text, such as SRT or ASS, or images, such as PGS or VobSub. They can be inside the file or separate files.
- Dolby Vision, Dolby Atmos and DTS:X are handled automatically. There are no settings for them.

### Black bars

Some videos have black bars stored in the picture itself. Mosaik detects them, and Full and Max then work with the real picture, so Max fills the screen without them.

- Bars found during playback take effect the next time you tap the Full and Max button.
- Mosaik can also check your libraries ahead of time. See [Sync and storage](/docs/sync/).

### Episodes and the queue

Playing an episode queues the following episodes, and the player continues with the next one by itself. **Play Next** and **Add to Queue** in a details menu add other items.

## Resume

Mosaik reports your position to the Plex server while you watch, so other Plex apps can continue there.

A title offers to resume when you stopped at least 15 seconds after the start and more than 20 seconds before the end. For a series, the button names the episode it continues with, for example **Resume (S01E02)**.

## Leaving the app

Three switches under **Settings › Playback** decide what happens when you leave Mosaik during playback. All are on at first.

| Setting | When on |
| --- | --- |
| Use iOS-wide playback UI | Video and music appear on the Lock Screen and in Control Center, with their controls. |
| Auto background play | Sound continues when you leave the app or lock the iPhone. |
| Auto picture in picture | A playing video continues in a small window when you leave the app. |

Each switch needs the one above it. Turning one off also turns off the ones below.

Picture in Picture starts by itself; the player has no button for it. It shows the video without subtitles.

**Forward Buffer** on the same page sets how much video Mosaik loads ahead: 1, 2, 5 or 10 minutes.

## Music

- Tap a song to play it. On an album, **Play Album** plays it in order and **Shuffle Album** shuffles it. Tapping a track plays from that track on.
- **Create Station** plays songs that match a song, album or artist.
- The miniplayer above the tab bar shows the current song. Tap it to open the full player.
- The full player has **Lyrics**, the audio output picker for AirPlay and Bluetooth, and the **Play Queue**.
- The **More** menu has ratings for the song, album and artist, **Go to Album**, **Go to Artist** and **Show Info**.

Lyrics come from your Plex server or from the file. Timed lyrics follow the song, and tapping a line jumps to it.

Starting an album, a song or a shuffle replaces the current queue. The player has no repeat switch.

Music is played from the original file by the audio player of iOS. A file in a format that iOS cannot play shows a message instead.

## When playback fails

- A lost connection shows as buffering while Mosaik reconnects.
- Other errors show a message with **Retry**, which starts the same file again.
- If video stutters away from home, check **Settings › Server Info**. A **Relay** connection is limited by Plex.
