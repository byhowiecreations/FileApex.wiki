# FileApex FAQ & Troubleshooting

### General & Connection

* **Why are my devices not discovering each other on local Wi-Fi?**
  Ensure all devices are connected to the same local subnet. Because FileApex relies on mDNS and multicast (SSDP) for zero-configuration discovery, verify that your router's AP isolation (client isolation) is disabled and that local firewall rules are not blocking multicast traffic.
* **How does the optional Google Drive cloud sync handle data out-of-LAN?**
  When devices are outside of local Wi-Fi, larger files utilize a store-and-hold mechanism via your secure personal Google Drive account as a cloud intermediary, while small synchronization messages under 3KB route via push notifications.

### Android Specifics

* **Why isn't clipboard sync happening automatically in the background?**
  Android enforces strict background execution and clipboard access limitations. For instant background syncing, you can enable accessibility mode or configure Shizuku within the app settings to grant the required permission.
* **What permissions does FileApex require on Android?**
  * **Storage / All Files Access:** Required to browse remote directories, pick files to send, and save incoming downloads.
  * **Local Network & Wi-Fi:** Used for mDNS peer discovery and streaming encrypted payloads.

### Desktop & Extensions

* **Where can I find and install the Firefox extension?**
  The signed Firefox extension is self-hosted directly on the [GitHub Releases page](https://github.com/byhowiecreations/FileApex/releases). Because it is a signed XPI file, you can install it directly into Firefox without needing developer mode or `about:debugging`.
* **How do I secure remote access to my file system?**
  You can enable an optional 6-digit PIN in the settings. This ensures that any remote device attempting to browse your file tree must authenticate before gaining access.