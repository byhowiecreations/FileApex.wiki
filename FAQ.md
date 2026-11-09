# FileApex FAQ & Troubleshooting

Click a question to open its answer.

| | |
|---|---|
| 🌐 [Connection](#-connection) | Discovery, away from home, links, Google account |
| 🔐 [Pairing & Security](#-pairing--security) | Pairing, PIN, removing devices |
| 🤖 [Android](#-android) | Clipboard, permissions, notification |
| 🖥️ [Desktop & Linux](#%EF%B8%8F-desktop--linux) | Install, Chromebook, Firefox, updates |
| 🛡️ [Privacy](#%EF%B8%8F-privacy) | What leaves your network |

---

## 🌐 Connection

<details>
<summary><b>Why are my devices not finding each other on Wi-Fi?</b></summary>

<br>

Check these in order:

1. All devices are on the same network.
2. Your router's **AP isolation** (client isolation) is off.
3. No firewall is blocking multicast traffic.
4. On a Mac, Local Network access is allowed for FileApex in System Settings.

</details>

<details>
<summary><b>How do I reach my devices when I am not on the same Wi-Fi?</b></summary>

<br>

| Option | What it does |
|---|---|
| **Tailscale** | Reaches devices through your tailnet |
| **Iroh** | Reaches devices by key over the internet, no IP address needed |
| **Google account** | Cloud presence and wake signals (optional) |

Local transfers need none of these. See Networking on [Home](Home).

</details>

<details>
<summary><b>What does the Google Drive relay do?</b></summary>

<br>

When a device is off the network, a file can be stored in a `FileApex Relay` folder in **your own** Google Drive, and the other device downloads it from there. FileApex can see only that folder. It is off until you turn it on.

</details>

<details>
<summary><b>How do I send a file to someone who does not have FileApex?</b></summary>

<br>

Use **Share as a link**.

- The link works **once** and opens in any browser.
- The file goes from your device to their browser while FileApex stays open.
- It is end-to-end encrypted through a relay that stores nothing.
- You choose the time limit, from 15 minutes to 24 hours.

</details>

<details>
<summary><b>Can I send files to a friend without pairing them?</b></summary>

<br>

Yes. **Friends and Groups** use Iroh for file-only sending, without adding the contact to your personal device cluster.

</details>

<details>
<summary><b>Do I need a Google account?</b></summary>

<br>

No. Everything on your own network works without one. Linking one adds cloud presence, wake signals, push messages and the optional Drive relay.

</details>

---

## 🔐 Pairing & Security

<details>
<summary><b>How do I pair devices?</b></summary>

<br>

1. On one device choose **Add New Device** and generate a QR code.
2. On the other device choose **Join**.
3. Scan the QR, type the 6-digit code, or let the app detect the code automatically.

</details>

<details>
<summary><b>How do I stop other devices from browsing my files?</b></summary>

<br>

Turn on **PIN Required** in Settings. Other devices then need the PIN to pair with and browse this device. Sending files to it does not need the PIN.

</details>

<details>
<summary><b>How do I remove a device?</b></summary>

<br>

Use **Remove** on the device card. It is unpaired and the change spreads to your other devices. To bring it back, pair it again in person.

</details>

---

## 🤖 Android

<details>
<summary><b>Why does clipboard sync not happen automatically in the background?</b></summary>

<br>

Android blocks background clipboard access.

- **GitHub builds:** turn on the optional Accessibility Service or Shizuku in the app settings.
- **Google Play builds:** neither is available. Send the clipboard with the Quick Settings tile or from the app.

</details>

<details>
<summary><b>What permissions does FileApex need?</b></summary>

<br>

| Permission | Used for |
|---|---|
| Storage / All Files Access | Browse remote folders, pick files, save incoming files |
| Local network and Wi-Fi | Find and talk to paired devices |
| Notifications | Share-server status and optional alerts |
| Camera (optional) | Scan a pairing QR |
| Nearby Wi-Fi, phone state (optional) | Network details in Device Details |
| Notification access (optional) | Phone notifications on your computer |

FileApex does **not** request location access.

</details>

<details>
<summary><b>Why does the app keep a notification showing?</b></summary>

<br>

Background Persistence runs the share server as a foreground service so your phone stays reachable. A watchdog restarts it if your phone's battery manager stops it, and the app can restart it after a reboot.

</details>

---

## 🖥️ Desktop & Linux

<details>
<summary><b>How do I install FileApex on Linux?</b></summary>

<br>

Download one file from the [Releases page](https://github.com/byhowiecreations/FileApex/releases):

| Distribution | File |
|---|---|
| Ubuntu, Debian | `.deb` |
| Fedora, openSUSE | `.rpm` |
| Any | AppImage |

If the AppImage does not start and mentions FUSE, install `libfuse2t64` (Ubuntu 24.04 and later) or `libfuse2`, or run it with `--appimage-extract-and-run`. Received files go to `~/Downloads/FileApex`.

</details>

<details>
<summary><b>Does it work on a Chromebook?</b></summary>

<br>

Not yet. The Linux container sits behind its own network, so other devices cannot reach it.

</details>

<details>
<summary><b>Where do I get the Firefox extension?</b></summary>

<br>

From the [Releases page](https://github.com/byhowiecreations/FileApex/releases). It is a signed XPI, so Firefox installs it directly without developer mode.

</details>

<details>
<summary><b>Does FileApex update itself?</b></summary>

<br>

| Build | Updates |
|---|---|
| GitHub (Android, desktop) | In the app, when **Check for Updates** is on |
| Google Play | Through Google Play |
| Linux `.deb` / `.rpm` | Manually, install the new package over the old one |

</details>

---

## 🛡️ Privacy

<details>
<summary><b>What leaves my network?</b></summary>

<br>

Nothing, unless you turn on a feature that needs it.

- **Update checks and the signed notice check** contact GitHub. No identifier is sent, and the notice check can be switched off.
- **Google account features** use Google's services.
- **Share as a link** uses a relay that cannot read the file.

The full list is in [PRIVACY.md](https://github.com/byhowiecreations/FileApex/blob/main/PRIVACY.md).

</details>
