# FileApex Features

### 1. Live Remote File Explorer
* **Real-time directory navigation:** Browse the file tree of any paired phone, Mac, PC or Linux machine from your current device.
* **Multi-file and folder sending:** Drag and drop folders and many files at once, with no zipping. Send to several online devices in one go.
* **PIN-gated access:** An optional PIN keeps other devices from pairing with or browsing your storage.
* **Resumable streaming:** Chunked streaming and a resume protocol handle large transfers reliably.
* **Safe writes:** Incoming files are written to a temporary file and renamed only when complete, and existing names are never overwritten.

### 2. Bulletin Board
* **Shared feed:** A scratchpad across all your devices for notes, links, documents and images.
* **Filters and tags:** Filter by Documents, Photos, Snippets, Links and custom `#tags`.
* **Smart file opening:** Tapping an incoming file on Android launches an installed viewer for it, with a fallback to local download storage.
* **Retraction:** Deleting a message on one device or on all of them syncs across peers and removes the attachment from local storage.
* **Low battery alert:** An Android device with a low battery posts a notice for your other devices and clears it once charging.

### 3. Clipboard Sync (opt-in)
* **Instant text and link sharing:** Between Android, macOS, Windows and Linux, from the app, the Android Quick Settings tile, or the tray menu on desktop.
* **Background options on Android (non-Play builds):** An optional Accessibility Service or Shizuku lets clipboard sync work around Android's background clipboard limits. Neither is in Google Play builds.

### 4. Phone Notifications on Your Computer (opt-in)
* Pick which phone apps share notifications. Messages, email and other notifications are listed separately on the computer.
* Reply to messages or dismiss notifications on the phone from your computer.
* Nothing is stored, and verification codes stay on the phone by default.

### 5. Reaching Devices Away From Home (opt-in)
* **Tailscale:** Reach paired devices across networks through your tailnet.
* **Iroh:** Reach paired devices over the internet by device key, with no IP address needed.
* **Friends and Groups:** Invite contacts for file-only sending over Iroh without pairing them into your own device cluster.
* **Share as a link:** Turn one file into a single-use link that anyone can open in a browser, end-to-end encrypted through a relay that stores nothing.
* **Google account and Drive relay (opt-in):** Cloud presence, wake signals and an optional Drive relay for Bulletin Board files.
* **Docker daemon:** An always-on node for a NAS or server. See [Docker setup](Docker-setup).

### 6. Device Tools and Layouts
* **Device Details:** Battery, charging, processor, storage, memory and network for every paired device. (opt-in)
* **Locate phone:** Make a paired phone ring from your computer.
* **Six themes:** Simple, Clean, Flux Glass, Kinetic Sphere, Freestyle and Carousel (Mac only).
* **Adaptive layouts:** Phones, foldables, tablets and desktop windows each get a suitable navigation.
* **Languages:** English, Spanish (Latin America) and Simplified Chinese.

### 7. Desktop Integration, CLI and Browser Extension
* **macOS, Windows and Linux apps:** A menu-bar or system-tray app lists your devices by type, sends your clipboard to one, opens its files, checks batteries when you tap, posts to the Bulletin Board, and has a Drop Box for files.
* **System sharing:** Finder and Share extension on macOS, Share and Send To on Windows, Direct Share targets on Android.
* **Command line:** A CLI and terminal dashboard for scripting and headless use. See [CLI Usage](CLI-Usage).
* **Firefox extension:** Send the active tab to a paired device or your Bulletin Board with the signed extension from the Releases page.
