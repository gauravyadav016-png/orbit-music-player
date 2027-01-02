<div align="center">

<img src="images/icon.png" width="96" alt="">

# Orbit Music Player

**A cinematic music and video player for Windows that works with the Spotify, Apple Music and YouTube Music you already have.**

Synced lyrics, nine visualizers, your own videos in HDR and a notch for your desktop. Free, with no account, no ads and no tracking.

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-b5722a?style=for-the-badge)](https://github.com/gauravyadav016-png/orbit-music-player/releases/latest/download/Orbit-Setup-2.0.1.exe)

[![Latest release](https://img.shields.io/github/v/release/gauravyadav016-png/orbit-music-player?color=c98a3a&label=release)](https://github.com/gauravyadav016-png/orbit-music-player/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gauravyadav016-png/orbit-music-player/total?color=c98a3a)](https://github.com/gauravyadav016-png/orbit-music-player/releases)
[![Stars](https://img.shields.io/github/stars/gauravyadav016-png/orbit-music-player?color=c98a3a)](https://github.com/gauravyadav016-png/orbit-music-player/stargazers)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10_%7C_11-555)

<img src="images/orbit.jpg" width="800" alt="The Orbit view: the cover, the song and its lyrics">

</div>

## New in 2.0.1

- **A video player.** MP4, MKV, WebM, MOV, AVI, WMV and more, decoded by the graphics card where it can, in HDR when Windows shows HDR.
- **Every sound track and subtitle in the file**, listed by language. Choose a language once and Orbit picks it by itself.
- **YouTube inside Orbit**, in tabs, with lists, notes and a queue, and an optional browser extension that hands videos over.
- **Two newspaper lyric styles**, Press and Gazette, and backgrounds you can set for each style.
- **Settings in short pages** instead of one long list, and a new icon.

## What it does

- **Follows what you play.** Start a song in Spotify, Apple Music or YouTube Music and Orbit shows it and controls it. It plays your own music files too.
- **Lyrics in time with the song**, timed only when they match the recording. When Orbit knows the words but not the timing, you can scroll them. Hindi and Punjabi appear in English letters, with the original script one key away.
- **Ten lyric styles.** Rest the pointer on the lyrics button to preview them, change the script or shift the timing.
- **Nine visualizers**, from a black hole to a drifting nebula, coloured by the album cover.
- **Your videos.** Sound tracks and subtitles from inside the file or beside it, two subtitles at once, previews over the time line, chapters, bookmarks, loops, speed, an equalizer, sound up to 200%, picture controls and a small window. It goes on where you stopped.
- **YouTube.** Paste a link and watch in YouTube's own player, with its adverts. Searching inside Orbit needs your own free Google key; without one, the search opens in your browser.
- **Names and covers for messy files.** Orbit looks up badly named songs and never changes your files.
- **A notch at the top of your screen** with the song, controls and lyrics. It steps aside for fullscreen apps and while Orbit fills the screen.
- **Floating lyrics** over any window, as large and as clear as you like.
- **Eight views:** Orbit, Cinema, Lyrics, Visualizer, Focus, Retro with a working turntable, YouTube and Video.

| | |
|---|---|
| ![Cinema view](images/cinema.jpg) | ![Lyrics view](images/lyrics.jpg) |
| ![Event Horizon visualizer](images/visualizer-event-horizon.jpg) | ![Nebula Drift visualizer](images/visualizer-nebula-drift.jpg) |
| ![Gazette, lyrics printed as a newspaper](images/gazette.jpg) | ![Retro view with a turntable](images/retro.jpg) |
| ![Choosing one of six sound tracks in a video](images/video-tracks.jpg) | ![Settings in short pages](images/settings.jpg) |

**Lyric styles, one hover away**

<img src="images/lyric-styles.jpg" width="800" alt="The lyrics toolbar with a preview of the Aurora style">

**The notch, open and hovered**

![The desktop notch](images/notch.jpg)

**Controls that change shape, and a liquid hub that opens beside them**

<img src="images/controls.webp" width="720" alt="Play turning into pause, and the arrows passing through">

<img src="images/hub.webp" width="720" alt="The liquid control hub opening">

## Install

1. [Download **Orbit-Setup-2.0.1.exe**](https://github.com/gauravyadav016-png/orbit-music-player/releases/latest/download/Orbit-Setup-2.0.1.exe) (131 MB) and run it. It installs for you only and never asks for an administrator.
2. Windows may say **"Windows protected your PC"**, because the installer has no paid signing certificate. Choose **More info**, then **Run anyway**.
3. Play a song. Orbit finds it.

Updating from an earlier version? Close Orbit and run the new installer. Your settings stay.

To check the download first, compare this with `SHA256SUMS.txt` on the [release page](https://github.com/gauravyadav016-png/orbit-music-player/releases/latest):

```powershell
Get-FileHash .\Orbit-Setup-2.0.1.exe
```

No installation wanted? Use [Orbit-Portable-2.0.1.exe](https://github.com/gauravyadav016-png/orbit-music-player/releases/latest/download/Orbit-Portable-2.0.1.exe). It takes about 15 seconds to open.

**Needs:** 64-bit Windows 10 or 11 and about 450 MB of disk. Built and tested on Windows 11. Reports from Windows 10 are welcome.
**Remove:** Windows Settings, Apps, OrbitPlayer.

## What works with each app

| | Spotify | Apple Music | YouTube Music (Chrome) | Your files |
|---|:---:|:---:|:---:|:---:|
| Song, artist, cover | ✓ | ✓ | ✓ | ✓ |
| Play, pause, next, previous | ✓ | ✓ | ✓ ¹ | ✓ |
| Matched lyrics | ✓ | ✓ | ✓ | ✓ |
| Move through the song | ✓ | – ² | ✓ | ✓ |
| Shuffle and repeat | ✓ | – ² | – | ✓ |
| Queue | – | – | – | ✓ |
| Visualizers follow the sound | – ³ | – ³ | – ³ | ✓ |

¹ When the page offers it. ² Apple's Windows app does not accept this from other apps. ³ Streaming apps do not share their sound, so the visuals move freely.

Orbit uses the media controls built into Windows. You keep using your own apps and subscriptions. It does not download, record or unlock music.

## Shortcuts

| Key | Does | Key | Does |
|---|---|---|---|
| `Space` | Play or pause | `F` | Fullscreen |
| `←` `→` | Back or forward 5 seconds | `L` | Show or hide lyrics |
| `Ctrl` `←` `→` | Previous or next song | `D` | Lyrics on the desktop |
| `↑` `↓` | Volume | `V` | Next visualizer |
| `1` to `8` | The eight views | `O` | English letters or original script |
| `Q` | Queue and files | `N` | Show or hide the notch |

From any app: `Ctrl Alt Space` plays or pauses, `Ctrl Alt ←` `→` changes the song, `Ctrl Alt L` shows floating lyrics and `Ctrl Alt O` the notch. Settings lists every shortcut.

## Privacy

Orbit has no account, analytics or ads. To find lyrics it sends the song's title, artist, album and length to [LRCLIB](https://lrclib.net). To find sharper covers it sends the title and artist to Apple's public music search and the Cover Art Archive, and for badly named files the name and length to Apple and MusicBrainz. When LRCLIB has no lyrics it sends the title and artist to lyrics.ovh. You can switch these off in Settings, under **Online lookups**. The YouTube view talks to YouTube when you use it. Everything else stays on your computer.

## Questions

<details><summary><b>Orbit doesn't see my music</b></summary>

Play a song in the app first. An app that was only just opened may not tell Windows about itself yet. For a browser tab with the wrong name, open the source menu at the top left and choose **Manage sessions**.
</details>

<details><summary><b>How do I play a file, or remove a folder?</b></summary>

Right-click the song in Windows, choose **Open with** and pick Orbit. If it is not in the list, choose **Choose an app on your PC** and select `OrbitPlayer.exe` where you installed it. You can also drop files or folders on the window. To remove one, press `Q`, open **My files** and use **Remove** beside the folder or the cross beside the song. This only takes it out of Orbit; the files stay on your computer.
</details>

<details><summary><b>How do I change the language or the subtitles of a video?</b></summary>

Rest the pointer on the subtitle or sound button at the bottom right of the video. `J` and `U` go to the next one. To have a language chosen by itself, open Settings and then **Video**.
</details>

<details><summary><b>Can I sign in with Spotify?</b></summary>

No. Spotify does not allow its account access in apps that also work with other services or show lyrics. Orbit controls the Spotify app you already use, and an optional Music tab opens Spotify's own pages.
</details>

<details><summary><b>There are no lyrics, or they are early or late</b></summary>

Orbit hides lyrics it cannot match with confidence. If the words are there but do not move, it found no timing for that recording. Press `T` to add your own `.lrc` file. Press `[` or `]` to shift the timing; Orbit remembers it for that song.
</details>

<details><summary><b>The notch is in my way</b></summary>

Press `Ctrl Alt O`, or turn it off in Settings.
</details>

<details><summary><b>My laptop gets warm</b></summary>

**Detail** starts at High. In Settings, under **Detail and power**, lower it or turn on **Save power**.
</details>

<details><summary><b>Is it open source?</b></summary>

No. Orbit is free to download and use, and this page holds the downloads, the guide and the issue list. The source code is private.
</details>

## Help and ideas

[Report a problem or suggest something](https://github.com/gauravyadav016-png/orbit-music-player/issues/new/choose). If you like Orbit, a ⭐ helps other people find it, and **Watch → Custom → Releases** tells you about new versions.

---

<sub>Made by Gaurav Yadav. Free to use under the [licence](LICENSE.md). Videos are played by [mpv](https://mpv.io) and [FFmpeg](https://ffmpeg.org) (LGPL). The song, cover and words in the pictures were made for testing. Orbit is independent and not affiliated with or endorsed by Spotify, Apple, Google or YouTube, whose names belong to their owners.</sub>
