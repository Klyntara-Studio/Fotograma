🇺🇸 **English** | [🇪🇸 Español](README.es.md)

# Fotograma

Take screenshots of your LG webOS TV with a remote button of your choice.

> ⚠️ **Experimental.** Made by a single developer, with no official support from LG or the webOS project. It runs a background service as root. If something goes wrong your TV could misbehave or fail to boot. Use it at your own risk.

This repository contains only documentation, images and the packaged app (`.ipk`, in Releases). **The source code is not published.**

## Tested on one device only

| Item | Value |
|---|---|
| TV model | LG 60UP7750PSB |
| webOS / firmware | 6.0 / 03.53.46 |
| Root method | SlopBro |
| Homebrew Channel | Installed, running as root |

Tried it on another model or version? Please open an issue and tell us how it went, good or bad.

## Screenshots

| Home | Button codes |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Button codes](docs/screenshots/codes.png) |

| Screenshots | Settings |
|---|---|
| ![Screenshots](docs/screenshots/gallery.png) | ![Settings](docs/screenshots/settings.png) |

## What it does

- Takes a screenshot when you press the button you chose, either a short press or press and hold.
- Live button code viewer: press a button on the remote, see its code and name, and select it.
- Manual code entry.
- Turns button screenshots on or off.
- Gallery to view and delete screenshots.
- PNG or JPG, 1920×1080 or 3840×2160.
- Keeps the last 20, 50 (default) or 100 screenshots, or all of them.
- Optional on-screen notice after each capture.
- Starts with the TV once set up.
- English and Spanish interface, detected from the system and changeable in Settings.

### Known limitations

- The chosen button **keeps its normal TV function**.
- Arrows, OK, Back and pointer click cannot be used as the trigger.
- Button screenshots are paused while the code viewer is open.
- Codes are Linux input codes and may differ from the ones shown by other tools.
- DRM-protected video and HDMI inputs may come out black. This has not been verified.

## Requirements

- A rooted LG webOS TV (any exploit).
- Homebrew Channel installed with root access.
- Node.js on the TV (`/usr/bin/node`; developed for Node 8.12).

## Installation

**Option A (recommended): Homebrew Channel**

1. Open Homebrew Channel → Settings → Add Repository.
2. Add `https://raw.githubusercontent.com/Klyntara-Studio/Fotograma/main/repository.json`
3. Find **Fotograma** and install it.

**Option B: manual**

Download the `.ipk` from [Releases](https://github.com/Klyntara-Studio/Fotograma/releases/latest) and install it with your usual tool.

Then open Fotograma once so it can set up its service.

**To uninstall:** first use *Settings → Remove service* inside the app, then uninstall the app. Saved screenshots are kept.

## Controls

| Control | Action |
|---|---|
| Arrows | Move around |
| OK | Select |
| Back | Close the viewer, return to Home, or exit |
| Magic Remote pointer | Point and click |

## Where screenshots are saved

`/media/internal/Fotograma`, or `/media/developer/fotograma` if the first one is not writable. Other apps may be able to read these folders, so delete anything sensitive.

## Security

- The service runs **as root** and listens only on `127.0.0.1:8790` (not reachable from your network).
- Every request needs a random token generated on your TV, and the `Host` header is checked.
- To detect your button it reads the TV's input devices (`/dev/input`), which includes any connected keyboard. It only reads while a trigger button is configured and enabled, or while the code viewer is open.
- Recent key codes are kept in memory only while using the code viewer (up to 100). They are never written to disk or sent outside the TV.
- The packaged JavaScript is obfuscated. That only discourages casual reading; **it is not a cryptographic protection**.

## Troubleshooting

Set these to your own values, then read the service log:

```sh
TV_HOST=192.168.x.x   # your TV
TV_PORT=22
TV_KEY=~/.ssh/your_tv_key

ssh -p "$TV_PORT" -i "$TV_KEY" root@"$TV_HOST" 'cat /tmp/fotograma.log'
ssh -p "$TV_PORT" -i "$TV_KEY" root@"$TV_HOST" '/var/lib/webosbrew/fotograma/start.sh restart'
```

## Changelog, license and credits

- [Changelog](CHANGELOG.md)
- **License:** all rights reserved. Ask Klyntara Studio before redistributing or modifying.
- **Credits:** Klyntara Studio, developed with the help of AI.
