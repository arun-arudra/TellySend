# TellySend

**Send files from your phone to your Android TV — without installing a phone app.**

TellySend turns an Android TV into a file receiver on your local Wi-Fi network. The TV shows a QR code. Scan it with a phone camera, open the transfer page in a mobile browser, select files and send them to the TV.

No companion phone app or account is required for the transfer flow.

## How it works

1. Install and open TellySend on your Android TV.
2. Open the **Receive** screen.
3. Scan the QR code shown on the TV with your phone camera.
4. Open the local transfer page in your phone's browser.
5. Select one or more files and start the transfer.
6. Find received files in the TV's downloads library.

Keep the TV and sending device connected to the same local network while transferring files.

## Features

- **QR-code pairing:** connect to the TV without manually typing its local address.
- **Browser-based sending:** send from a phone or computer browser; no sender-side app is required.
- **Local-network transfers:** files are sent to the TV over the local network.
- **Downloads and history:** browse received files and review transfer history.
- **Built-in media viewing:** play compatible video and audio files and view images on the TV.
- **Playback controls:** select available audio/subtitle tracks and use supported subtitle options, including online subtitle lookup.

Feature availability can depend on the Android TV device, media format and network environment.

## Download

**[Open the latest TellySend release](https://github.com/arun-arudra/TellySend/releases/latest)**

Download the `.apk` asset to install TellySend directly on Android TV. Releases may also include an Android App Bundle (`.aab`) for store-distribution workflows; an AAB is not the file to sideload onto a TV.

If the Releases page does not show a published release yet, a public APK is not available yet.

### Verify the download

Official releases include a matching `.sha256` checksum file when provided. Compare the checksum before installing.

On Linux or macOS:

```bash
sha256sum --check tellysend-vX.Y.Z.apk.sha256
```

On Windows PowerShell:

```powershell
Get-FileHash .\tellysend-vX.Y.Z.apk -Algorithm SHA256
```

Compare the resulting SHA-256 value with the value in the release's matching checksum file.

## Install on Android TV

1. Download the APK from the official [TellySend Releases](https://github.com/arun-arudra/TellySend/releases) page.
2. Move the APK to the TV (for example, with USB storage or another transfer method available on your device).
3. Open the APK using a file manager or package installer.
4. When Android asks, allow that installer to install apps from that source.
5. Complete installation and open TellySend.

The exact settings screens vary by Android TV device and Android version. Only install APKs from a source you trust.

## Requirements and network notes

- Android TV / Google TV running **Android 9 (API 28) or newer**.
- A phone or computer with a modern web browser.
- The TV and sending device must be able to communicate over the same local network.
- The TV's local transfer receiver uses HTTP on port **8080**. Open the exact transfer address shown by TellySend; do not guess or share the local address outside your trusted network.

Guest Wi-Fi, client isolation, VLAN rules, VPNs or router firewall settings can prevent devices on the same Wi-Fi name from reaching each other. Transfer performance depends on the router, signal quality, device hardware and file size.

## Privacy and safe use

The core file-transfer flow sends files directly across your local network to the TV; this public repository is for application releases and does not receive the files you transfer.

The local transfer page uses HTTP rather than an encrypted public-cloud upload. Use TellySend on a trusted private network, and only send files to a TV you control or trust. Optional features such as online subtitle lookup and checking public releases for updates require internet access.

## Updating TellySend

Open the app's update prompt when a newer version is available, then follow Android's installation flow. Depending on the device and installer, Android may ask you to allow TellySend to install updates from this source.

You can also check the [official Releases page](https://github.com/arun-arudra/TellySend/releases) and install the latest APK manually.

Automatic update checks are available in builds that include the public-release updater integration.

## About this repository

This is the public distribution repository for TellySend APK releases and release notes. The Android application source code is maintained separately and is not published here.

For a problem report, include the TellySend version, Android TV device/model, Android version and the steps needed to reproduce the issue. Do not include private files, local network URLs, passwords or other sensitive information in public reports.
