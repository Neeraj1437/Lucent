# Lucent

A dark, frosted-glass fullscreen theme for [Playnite](https://playnite.link).

![Lucent home screen](images/main.jpg)

## Demo

![Lucent demo](images/demo.webp)

*Full-quality video: [demo.mp4](images/demo.mp4)*

## Features

- Clear "lens" focus effect on menus, settings, toggles, dropdowns, sliders and the on-screen keyboard
- Game cards lift on a soft shadow with a glowing light bar underneath
- Blurred, colour-matched glass bar that follows the selected game's background
- Search box built into the on-screen keyboard
- Original ambient soundtrack, felt-mallet menu sounds and a startup chime
- Fonts bundled, nothing to install: Archivo SemiExpanded (UI) and Dela Gothic One (game titles)

| Search keyboard | Main menu |
| --- | --- |
| ![Search keyboard](images/search.jpg) | ![Main menu](images/menu.jpg) |

## Install

1. Download `Lucent_4eee8ae1-6ddc-4786-b9ce-26a257dafd6c_1_0.pthm` from the
   [latest release](../../releases/latest).
2. Drag the file onto Playnite's window and confirm the install.
3. In fullscreen mode, open **Settings → Visuals → Theme**, choose **Lucent** and restart Playnite.

Requires Playnite 10 (theme API 2.10).

## Build from source

The theme source is in [`src/`](src). To make the `.pthm` package, run Playnite's Toolbox:

```
"%LOCALAPPDATA%\Playnite\Toolbox.exe" pack "path\to\src" "path\to\output"
```

## Credits

- Fonts: [Archivo](https://github.com/Omnibus-Type/Archivo) (semi-expanded) and
  [Dela Gothic One](https://github.com/syakuzen/DelaGothic), both SIL Open Font License 1.1
  (licences in `src/Typefaces/`).
- Startup chime: "Game Sound - Chime" by gh0stfounder, CC0 1.0.
- Music and menu sounds: original, made for this theme (see `src/audio/MUSIC_CREDITS.txt`).
- Based in part on Playnite's default fullscreen theme by Josef Nemec (MIT).

## Licence

MIT, see [LICENSE](LICENSE). Fonts and the startup chime keep their own licences, listed in [NOTICE.md](NOTICE.md).
