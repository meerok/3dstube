<p align="center">
  <img src="images/logo.svg" width="128" alt="3dstube logo">
</p>

<h1 align="center">3dstube</h1>

A YouTube client for the Nintendo 3DS. It started as a fork of [FourthTube](https://github.com/erievs/fourthtube), which is itself a fork of [ThirdTube](https://github.com/windows-server-2003/ThirdTube), and it exists because both of those stopped playing videos.

It talks to YouTube's internal API to get a raw stream and plays it with a native decoder. There is no JavaScript and no HTML rendering, so it stays light enough for the 3DS.

## Status

This is early. The playback fix is written but I have not been able to test it on real hardware yet, so treat the first builds as experiments. If a video won't play, open an issue and include what you saw: a black screen, an error code, or a "not playable" message.

New 3DS and New 2DS are the target. Old 3DS models can run it but are limited to low resolutions.

## Why the old apps broke

FourthTube asked YouTube for streams while pretending to be the Android VR app, version 1.65.10. YouTube started rejecting that client in mid August 2026, so every stream came back as a 403.

3dstube now tries several clients in order and moves on to the next one whenever a video isn't playable:

1. visionOS
2. Android
3. Samsung TV

The client details follow yt-dlp's current definitions. Signed in sessions still use the old OAuth request first, then fall through to the same list.

## Install

Scan this with FBI (Remote Install, then Scan QR Code) and the .cia installs straight from the latest release.

<img src="images/qr-code.png" width="220" alt="QR code for the latest 3dstube.cia">

The code points at `releases/latest/download/3dstube.cia`, so it only works once a release has been published.

You can also grab `3dstube.cia` or `3dstube.3dsx` from the [releases page](https://github.com/meerok/3dstube/releases) and install it yourself.

## Build it yourself

You need [devkitPro](https://devkitpro.org) with devkitARM, plus `makerom` and `bannertool` on your path. Every library the app links against is already in the `library` folder.

```
git clone https://github.com/meerok/3dstube.git
cd 3dstube
make
```

That gives you `3dstube.3dsx`, `3dstube.cia` and `3dstube.elf`. The GitHub Actions workflow builds the same thing inside the `devkitpro/devkitarm` image on every push, and pushing a tag like `v0.1.0` publishes a release with the files attached.

## Features

- Video playback up to 480p
- Livestreams and premieres
- Search, suggestions and comments
- Captions
- Local watch history and channel subscriptions
- No ads (they are simply not implemented)

## Controls

| Button | Action |
| --- | --- |
| B | Go back |
| C-pad up/down | Scroll |
| L / R | Switch tabs |
| Select + Start | Black out the bottom screen |
| Left / Right (in the player) | Seek 10 seconds |
| ZL / ZR (in the player) | Seek 5 seconds |

Debug shortcuts: Select + X toggles the debug log, Select + Y the memory monitor, and Select + R + A the FPS counter.

## Screenshots

<img src="images/0.jpg" width="400" alt="Home screen"> <img src="images/1.bmp" alt="Video page">

<img src="images/3.bmp" alt="Search"> <img src="images/4.bmp" alt="Player">

## Credits

3dstube would not exist without the people who built what it grew from.

- [windows-server-2003](https://github.com/windows-server-2003) made ThirdTube.
- [erievs](https://github.com/erievs) and the FourthTube contributors kept it alive after the 2024 breakage, including [Smu1zel](https://github.com/Smu1zel), [5GBurrito](https://github.com/5GBurrito) and [2b-zipper](https://github.com/2b-zipper) (new banner, icon, 480p support and more).
- [ItsFrocat](https://github.com/ItsFrocat), [Dragontwo14](https://github.com/Dragontwo14), [cooolgamer](https://github.com/cooolgamer) and [Icee666](https://github.com/Icee666) wrote the German, French and Italian strings.
- [Core-2-Extreme](https://github.com/Core-2-Extreme/Video_player_for_3DS) wrote the video decoder the player is based on.
- [Return YouTube Dislike](https://returnyoutubedislike.com) provides the dislike counts.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) documents the client definitions this fork follows.

## License

GPL-3.0, same as the projects it comes from. See [LICENSE](LICENSE).
