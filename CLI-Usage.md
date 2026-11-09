# FileApex CLI Reference

The command-line interface lets you work with your paired devices from a terminal on macOS, Windows or Linux: send files and messages, move the clipboard, check device status and manage the transfer queue, without opening the app window. The FileApex app must be installed and paired with your devices.

## Usage

```
fileapex <command> [options] [arguments]
```

## Available Commands

### Help & Overview

* **`help`**, **`-h`**
Display an overview of all available commands and options.

### Interactive Dashboard

* **`dash`**, **`dashboard`**
Launch an interactive terminal dashboard to monitor your devices, manage peers, track transfers, browse remote files and control the transfer queue.

### Device Management & Aliases

* **`devices`**
Output a table of paired devices, including generated aliases, online status and battery percentage.
* **`alias [full_name] [short_slug]`**
Map a short slug of your choice to a paired device for easier use in later commands.

### Sending Files, Messages & Utilities

* **`send <file path> [alias]`** or **`send [alias] <file path>`**
Send a file to a device. Use `bb` as the alias to send it to the Bulletin Board on all devices. The arguments can be in either order.
* **`send "message in quotes" [alias]`** or **`send [alias] "message in quotes"`**
Send a text message to a device, or to the Bulletin Board with `bb`.
* **`send clip [alias]`** or **`send [alias] clip`**
Send your current clipboard to the device.
* **`send beep [alias]`** or **`send [alias] beep`**
Make the device play a beep so you can find it.

### Clipboard Operations

* **`clip [device/alias]`**
Open an interactive prompt to send or retrieve the clipboard with a device.
* **`clip send [device/alias]`**, **`clip push [device/alias]`**
Send your current clipboard to the device.
* **`clip pull [device/alias]`**, **`clip rec [device/alias]`**, **`clip receive [device/alias]`**, **`clip retrieve [device/alias]`**
Retrieve the clipboard from a device. If the device is Android, keep FileApex in the foreground on it.

### Queue Management

* **`queue`**
Output a list of all pending transfers.
* **`queue remove <index>`** or **`queue rem <index>`**
Remove one transfer by its index.
* **`queue remove <range>`** or **`queue rem <range>`** (for example `2-4`)
Remove a range of transfers.
