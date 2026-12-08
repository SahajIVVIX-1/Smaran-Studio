<div align="center">

<img src="icon.png" alt="Smaran Studio" width="96" height="96" />

# Smaran Studio

**Gentle reminders and everyday PC routines for Windows 10 and 11.**

[Download](https://github.com/SahajIVVIX-1/Smaran-Studio/releases/latest) ·
[Website](https://info.sahaj.si/Smaran-Studio/) ·
[Get a license](https://info.sahaj.si/Smaran-Studio/Register/)

</div>

---

## About

Smaran (Sanskrit for "remembering") is a calm Windows app that helps you remember what matters. Type a reminder the way you would say it, such as _"stretch every 45 min"_ or _"call mom at 6pm"_. At the right moment a small card slides in. Press **Done**, or **Snooze** for later. The app lives in the system tray and stays out of your way.

Smaran Studio also runs your PC's routines (Automations), shares folders from your PC (File Server), and streams your screen and sound to other devices (Remote Hub).

This repository is the **public home of Smaran Studio**. It holds the website and the downloadable releases. The source code is private.

## Download

Get the newest version from the [latest release](https://github.com/SahajIVVIX-1/Smaran-Studio/releases/latest). Only the latest version is kept here.

| File                                   | What it is                                                                 |
| -------------------------------------- | -------------------------------------------------------------------------- |
| `Smaran-Studio-Setup-<version>.exe`    | The installer. It installs and opens Smaran when it is done.               |
| `Smaran-Studio-<version>-portable.exe` | A standalone program you can run from any folder. Nothing is installed.    |
| `Smaran-Trust-Publisher.zip`           | Optional. Makes Windows trust the Chakhdi publisher certificate (below).   |

**Requirements:** Windows 10 or 11, 64-bit.

### Installing and updating

1. Download the installer and run it.
2. Setup installs Smaran, which takes about ten seconds.
3. If a newer version exists, Setup offers it first. Download it and press **Update**, or continue without it.
4. Press **Launch**.

Updating keeps all your data. Uninstalling also keeps your data unless you choose to delete it. Inside the app, **Check Now** in the update section does the same download, update and relaunch steps.

### About the Windows warning

Smaran is signed by its publisher, **Chakhdi**, with a self-made certificate, not one bought from a certificate authority. Because of that, Windows SmartScreen may show a blue "Windows protected your PC" box on the first run. Choose **More info**, then **Run anyway**. To make Windows trust the publisher so the box does not appear, install the certificate from `Smaran-Trust-Publisher.zip`.

## What it does

### Reminders

- Any schedule: once, every few minutes or hours, daily, weekly, monthly (even "the last day") or yearly, with optional active hours and weekdays.
- Quick add: plain sentences become a schedule.
- Cards that slide in, with a soft coloured light along the screen border.
- Normal reminders hide themselves. Important ones stay until you act and come through quiet hours and full-screen apps.
- Quiet hours, and holding of normal reminders while a game, video or presentation is full screen.
- Rotating lines (tips, stretches, affirmations), snooze, follow-up reminders, and bold, italic or underlined text.
- Permanent reminders that stay until you press Done or Snooze, and an optional border light for Windows notifications.
- History of what was done, snoozed, missed or skipped, plus rolling backups you can restore.

### Always On Top

Press **Ctrl+Alt+T** in any window to keep it above the others, and again to unpin it. Pin several at once, make them see-through or click-through, auto-pin chosen programs, and see every pin in History. The coloured border needs Windows 11.

### Virtual Display

A **Smaran Camera** you can choose in meeting apps and browsers. It shows a whole screen, one window, a photo, a video or moving dots, or the Smaran symbol while off. **Ctrl+Alt+B** hides it at once. Sending sound with it needs a virtual audio cable such as [VB-CABLE](https://vb-audio.com/Cable/), which is not included.

### Automations

Like a friendly Task Scheduler. Pick **when**, pick **what**, and chain up to 20 steps.

- **When:** a date and time, a repeat, PC start, sign-in, lock or unlock, sleep or wake, charger plugged or unplugged, away from the PC or back.
- **Do:** lock, sign out, sleep, hibernate, shut down or restart; open an app, file or folder; run a script; open a link in the browser you choose.
- **Safe by default:** a countdown card with **Cancel** and **Run Now** appears before anything disruptive. A time missed while the PC was off is skipped, never run late.

### File Server

Share folders from your PC over HTTP and WebDAV, with live connection monitoring, passwords, and mounting as a Windows drive. It is built on the HFS engine.

### Remote Hub

Stream your screen or a window to other devices (RTSP, SRT, WebRTC, or a phone browser) with sign-in protection and an access log.

## Licensing

Smaran Studio is free for everyday personal reminders. Extra services (Automations, File Server, Remote Hub) are unlocked with a license card, a PNG image that is checked fully offline. You can create one on the [license page](https://info.sahaj.si/Smaran-Studio/Register/).

## Your data

Smaran keeps your reminders and settings on your own PC, in `%APPDATA%\Smaran Studio`. Nothing is uploaded. The only request the app makes on its own is to this repository, to look for a newer version.

## What is in this repository

| Path                | Purpose                                                          |
| ------------------- | ---------------------------------------------------------------- |
| `index.html`        | The website home page (published with GitHub Pages)              |
| `Register/`         | The license card page                                            |
| `style.css`, `*.js` | Site styling and scripts                                         |
| `fonts/`            | Fonts used by the site                                           |
| Releases            | The installer, the portable build and the trust-publisher bundle |

## Third-party software

Smaran Studio bundles open-source components, including the HFS file server engine, MediaMTX, FFmpeg and the softcam virtual camera. They remain under their own licenses.

## Contact

Publisher: **Chakhdi** · <https://info.sahaj.si>

© Chakhdi. All rights reserved.
