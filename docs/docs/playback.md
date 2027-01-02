---
title: Playback
description: How Mosaik plays video and music, and what the player controls do.
---

## Original files first

When you start a video, Mosaik plays the original file from your server and decodes it on the iPhone. A [downloaded video](/docs/sync/#downloads) plays from the iPhone instead.

- If the server refuses to play the original file, the player shows **Direct Play unavailable**.
- A movie that is split into several files is not supported.

### Video quality

If your connection is too slow for the original, open the player's **…** menu, tap **Video Quality** and choose a lower quality. Your server then converts the video to 1080p, 720p or 480p while you watch.

- **Direct Play** in the list is the original. The other qualities are listed only if they need less data.
- Your choice stays for the next items in the queue. The next video you start yourself begins with the original again.
- The server draws the selected subtitle into the picture. The Full and Max button is then gray until you turn the subtitle off or return to **Direct Play**.
- If the server refuses, a message says so and the video continues in the quality it had.

## Video player

**Tap** the picture to show or hide the controls.

| Control | What it does |
| --- | --- |
| Timeline | Drag to move through the video. Move your finger up, away from the bar, for finer steps. A preview picture appears when the server has preview thumbnails, but not for a downloaded video. |
| Skip buttons | Jump 15 seconds back or forward. |
| Previous and next buttons | Shown while a queue plays. Go to the item before or after this one. |
| **Skip Intro**, **Skip Credits** | See [Skip intros and credits](#skip-intros-and-credits). |
| Title | Opens the details of the movie or episode. |
| Lock button | Keeps the current orientation. |
| Full and Max button | Full shows the whole picture. Max fills the screen. |
| **…** menu | **Audio Stream**, **Subtitles**, **Video Quality**, **Rate** or for Jellyfin **Add to Favorites**, **Download**, **Show File Info**, and **Show Movie Details** or **Show Episode Details**. |
| Queue button | Shown while a queue plays, for example an episode and the ones after it. Opens the list; tap an item to jump to it. |

Gestures on the picture:

- **Pinch** to zoom, then **drag** to move the picture.
- **Swipe down** to shrink the player to a miniplayer above the tab bar.

The player has no speed control and no sleep timer.

### Skip intros and credits

**Skip Intro** appears during the intro of an episode, and **Skip Credits** during the credits of any video. Your server must have marked these parts. With Plex this needs a Plex Pass on the server, with Jellyfin a plugin that finds them.

- The button shows for 5 seconds, and again whenever the controls are visible.
- If a scene follows the credits, **Skip Credits** jumps to it.
- If nothing follows the credits, **Skip Credits** marks the video as watched and starts the next item in the queue. Without a next item, the button does not appear.
- To turn the buttons off, use **Show “Skip Intro and Credits” Button** under **Settings › Playback**.

### Audio and subtitles

- Mosaik saves your audio and subtitle choice. In a series, the language choice also applies to later episodes. While a downloaded video plays, your choice is not saved and applies only until you stop.
- Subtitles can be text, such as SRT or ASS, or images, such as PGS or VobSub. They can be inside the file or separate files.

### Black bars

Some videos have black bars at the top and bottom that are part of the picture. Mosaik detects them, and Full and Max then work with the real picture, so Max fills the screen without them.

- Bars found during playback take effect the next time you tap the Full and Max button.
- Mosaik can also check your libraries ahead of time. See [Sync and storage](/docs/sync/).

### Episodes and the queue

Playing an episode queues the following episodes, and the player continues with the next one by itself. While a video plays, you can add other items: open their details and tap **Play Next** or **Add to Queue** in the **…** menu.

## Resume

Mosaik reports your position to your server while you watch, so other apps can continue there. For a downloaded video, Mosaik sends the position after you stop, or later if there is no connection.

A title offers to resume when you stopped at least 15 seconds after the start and more than 20 seconds before the end. For a series, the button names the episode it continues with, for example **Resume (S01E02)**.

## Leaving the app

Three switches under **Settings › Playback** decide what happens when you leave Mosaik during playback. All are on at first.

| Setting | When on |
| --- | --- |
| Use iOS-Wide Playback UI | Video and music appear on the Lock Screen and in Control Center, with their controls. |
| Auto Background Play | Sound continues when you leave the app or lock the iPhone. |
| Auto Picture in Picture | A playing video continues in a small window when you leave the app. |

Each switch needs the one above it. Turning one off also turns off the ones below.

Picture in Picture starts by itself; the player has no button for it. It shows the video without subtitles, unless the server has converted the video and drawn them into the picture.

**Forward Buffer** on the same page sets how much video Mosaik loads ahead: 1, 2, 5 or 10 minutes.

## Music

- Tap a song to play it. On an album, **Play Album** plays it in order and **Shuffle** plays it in random order. Tapping a track plays from that track on.
- **Create Station** plays songs that match a song, album, artist, genre, collection or playlist. It is gray in libraries that store track progress, such as audiobook libraries.
- The miniplayer above the tab bar shows the current song. Tap it to open the full player.
- The full player has **Lyrics**, the audio output picker for AirPlay and Bluetooth, and the **Play Queue**.
- The full player's **…** menu has **Create Station**, **Rate Song**, **Rate Album**, **Rate Artist**, **Go to Album**, **Go to Artist** and **Show Info**, and for audiobooks **Show Chapter**.

Lyrics come from your server or from the file. Timed lyrics follow the song, and tapping a line jumps to it.

Starting an album, a song or a shuffle replaces the current queue. The player has no repeat switch.

Music is played from the original file by the audio player of iOS. A file in a format that iOS cannot play shows a message instead.

## When playback fails

- A lost connection shows as buffering while Mosaik reconnects. If that fails, a message with **Retry** appears.
- If a video fails for another reason, a message with **Retry** appears. **Retry** loads the same video again.
- If a song fails, tap **Try Again** on the page, or the circular arrow in the full player.
- If video stutters away from home, choose a lower [video quality](#video-quality) and check **Settings › Server Info**. With Plex, a **Relay** connection is limited.
