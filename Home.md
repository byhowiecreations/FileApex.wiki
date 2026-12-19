# FileApex Wiki

## Purpose & Architecture

FileApex is a local-first file manager and sharing hub for Android, macOS, Windows, Linux and Docker. Pair your phone, Mac and PC once, then browse their files, send files, share the clipboard, post to a shared Bulletin Board and see your phone's notifications from any of them. Files go straight between your own devices over your network. Anything that touches the internet is opt-in.

Think of it as Pushbullet, LocalSend, and Blip merged into one reliable tool.

Pages in this wiki: [Features](Features), [FAQ](FAQ), [CLI Usage](CLI-Usage), [Docker setup](Docker-setup). The full privacy policy is [PRIVACY.md](https://github.com/byhowiecreations/FileApex/blob/main/PRIVACY.md).

---

## Download

User Manual (updated Dec 2026)
[FileApex-User-Manual.pdf](https://github.com/user-attachments/files/36599105/FileApex-User-Manual.pdf)


| Platform | Get it |
|---|---|
| Android | `.apk` from the [latest release](https://github.com/byhowiecreations/FileApex/releases/latest) or [Google Play](https://play.google.com/store/apps/details?id=com.fileapex) |
| macOS (Apple Silicon / Intel) | Installer from the latest release |
| Windows | Installer from the latest release |
| Linux | `.deb`, `.rpm`, or AppImage from the latest release |
| Firefox extension | Installer from the latest release |
| Docker | The FileApex daemon, see [Docker setup](Docker-setup) |

Builds from GitHub can check for updates and install them from inside the app (opt-in). Play builds update through Google Play. Linux `.deb` and `.rpm` builds do not update themselves.

---

## Pairing & Setup

Devices pair over the local network without typing an IP address. On one device choose **Add New Device** and generate a QR code, then on the other use **Join**:

- **QR code:** scan it with FileApex (on Android also with the system Camera app, then tap **Open FileApex**).
- **6-digit code:** type or paste the code shown on the other device.
- **Nearby broadcast:** let the app detect the code automatically when both devices are on the same network.

If the device you are pairing with has **PIN required** switched on, you enter its PIN to pair and later to browse its files. Sending files to a PIN-protected device does not need the PIN.

Once paired, rename and remove changes spread to the rest of your devices, so you do not re-pair every machine. Pairing is mutual and uses signed membership records, so a removed device cannot rejoin without being paired again in person.

---

## Core Interface & Navigation

- **Layouts and themes:** six themes, changed any time in Settings:
  - **Simple** (default): built for one phone and one computer, with a left navigation rail and a device overview home.
  - **Clean:** solid container cards and full-width navigation.
  - **Flux Glass:** frosted glass cards on a teal-charcoal gradient with floating pill navigation.
  - **Kinetic Sphere:** a spatial, node-based orbital layout with a central hub.
  - **Freestyle:** a modular, draggable canvas of floating cards and tile rings.
  - **Carousel:** an endless row of device cards with a magnifying dock. Mac only, needs three or more paired devices.
- **Languages:** English, Spanish (Latin America) and Simplified Chinese.
- **Foldables, tablets and desktop:** inner and outer displays are used independently. Navigation is a bottom bar on phones and a left rail on foldables, tablets and expanded desktop windows. Desktop can be Compact or Expanded, and Windows can use Standard or Windows 11 Modern chrome.
- **Device cards:** each paired device shows its live status (`Ready` or `Tap to wake`), its FileApex version, and a last-seen time when it is not ready. Tapping a ready device opens its file explorer. The 3-dot menu offers **Rename**, **Device Details**, **Send Clipboard** and **Remove**. You can re-order devices however you like.
- **Kinetic Sphere:** tapping a device bubble shows the same menu plus **Browse**.

### Device Details

Selecting **Device Details** shows live hardware and system information from that device. Which rows appear, and their order, are configurable.

| Category | Fields |
|---|---|
| Identity | Platform, make, model, collected time |
| System | Kernel, OS build |
| Processor | Name, architecture, hardware, cores, frequency |
| Display | Resolution, refresh rate, brightness |
| Battery | Level, charging state, temperature |
| Storage & Memory | Storage, memory |
| Network (Wi-Fi) | Type, SSID, signal, link speed, band, channel |
| Network (cellular) | Generation, carrier, signal, frequency, cell band |
| Thermal | State, temperature |
| Uptime | Uptime, last boot |

Wi-Fi rows are hidden when the device is on cellular or Ethernet, and cellular rows are hidden otherwise.

### Local Files, sending and the Drop Box

- **Local Files** browses and copies files on this device.
- **Multi-target sending** pushes files and folders to several online devices at once. Folders keep their structure.
- **Receive folder:** `Download/FileApex` on Android, `~/Downloads/FileApex` on macOS, Windows and Linux. Existing names are never overwritten.
- **System sharing:** macOS Finder and Share extension, Windows Share and Send To, Android Direct Share targets for paired devices, and desktop drag and drop. The menu-bar or system-tray **Drop Box** sends files without opening the main window.
- If a device is not reachable, the send waits in a queue and goes when it is back.

### Bulletin Board

Send a note, image or file to all paired devices at once. Delete a message on one device or on all of them; the notification is removed from the notification shade too. With a Google account linked it can also reach Android devices on cellular. An Android device that hits low battery posts a notice to the board and removes it once it is charging.

### Clipboard

Clipboard sharing is opt-in on each device. Send text or a link to any paired device in any direction; links open in the default browser. Android has a Quick Settings tile for one-tap sending. Clipboard content is end-to-end encrypted.

### Phone notifications on your computer (opt-in)

Choose which apps on your phone share their notifications. Messages, email and everything else appear in separate lists on the computer, where you can reply to messages or dismiss them on the phone. Nothing is stored, and verification codes stay on the phone by default.

---

## Networking

| | |
|---|---|
| **Same network** | Discovery and transfer over Wi-Fi or Ethernet after pairing, with mutual TLS and pinned certificates. |
| **Tailscale** | Reach paired devices across networks through your tailnet, using Tailscale's embedded `tsnet`. |
| **Iroh** | Reach paired devices over the internet by device key, with no IP address needed (public or self-hosted relay). |
| **Docker** | Run the FileApex daemon as an always-on node, see [Docker setup](Docker-setup). |
| **Google account (opt-in)** | Cloud presence and wake signals, plus an optional Google Drive relay for Bulletin Board files. |

### Friends and Groups

Invite contacts for file-only sending over Iroh without pairing them into your personal device cluster.

### Share as a link (opt-in)

Turn one file into a link that works once, so someone without FileApex can download it in any browser. The file is not uploaded: it goes from your device through a relay that stores nothing, end-to-end encrypted, while FileApex stays open. FileApex asks for your OK before the first link. You choose how long the link lives, from 15 minutes to 24 hours.

### Google Drive relay (opt-in)

For sending to a device that is not on the same network, the optional Google Drive relay stores the file in a `FileApex Relay` folder in your own Google Drive and the other device downloads it from there. FileApex can see only that folder.

---

## Settings

Most privacy- and network-sensitive features are **off** until you turn them on. Opt-in features include: Check for Updates, Clipboard Sharing, File Transfer notifications, PIN Required, Google Account, Google Drive Relay, remote file deletion, Device Details over cellular, phone notification sharing, Share as a link, Friends, Tailscale and Iroh.

A few reliability features are on by default, such as Background Persistence on Android, Bulletin Board notifications, and the signed Critical Notifications check (which can be switched off).

---

## Privacy & Permissions

FileApex has no ads, trackers or analytics. File data stays on your network unless you enable an internet feature. Depending on platform and features, the app may ask for:

- **File system access:** to browse, send and receive files.
- **Local network:** to find paired devices and transfer over Wi-Fi or Ethernet.
- **Background operation (Android):** keeps the share server reachable, with a foreground service, optional restart after reboot, and battery guidance.
- **Notifications (Android):** share-server status and optional alerts.
- **Nearby Wi-Fi devices and phone state (Android, optional):** network name and carrier type in Device Details.
- **Camera (Android, optional):** scan a pairing QR code.
- **Notification access (Android, optional):** only for apps you choose to share.

Only requested when you turn the feature on: Google account linking, update checks (GitHub Releases), installing updates (non-Play builds), the Accessibility Service and Shizuku for background clipboard (non-Play builds only), and exact alarms for the watchdog.

FileApex does not request location access. Read the full policy in [PRIVACY.md](https://github.com/byhowiecreations/FileApex/blob/main/PRIVACY.md).

---

## Acknowledgements

FileApex builds on [Tailscale](https://tailscale.com)'s `tsnet` (BSD-3-Clause) and [Iroh](https://www.iroh.computer) by n0 computer (MIT and Apache-2.0). Their licence notices are in [THIRD_PARTY_LICENSES.md](https://github.com/byhowiecreations/FileApex/blob/main/THIRD_PARTY_LICENSES.md). FileApex is not affiliated with or endorsed by them.

---

## License

This project is licensed under the MIT License. Copyright (c) 2026 ByHowieCreations. See the [LICENSE](https://github.com/byhowiecreations/FileApex/blob/main/LICENSE) file for the full text.
