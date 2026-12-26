# Beam

Sends files of any size between a Windows laptop and a phone, iPhone or Android, straight from one to the other.
No cloud and no account. The only limit is the free space on the device that receives.

![Beam on a laptop](laptop.png)

<img src="phone.png" width="300" alt="Beam on a phone">

## Download

Get the newest version from the **[download page](https://github.com/myasamoah1/beam/releases/latest)**. You need the laptop app and one phone app.

| File | For |
|---|---|
| `BeamSetup.exe` | Laptop with Windows 10 or 11, 64-bit |
| `Beam.apk` | Android 8 or later (**beta**: tested on emulated phones, not yet on many real ones) |
| `Beam.ipa` | iPhone with iOS 16 or later |

## What it does

- Sends files and folders both ways, over a USB cable, the same Wi-Fi or the phone's hotspot.
- Continues where it stopped when the connection breaks.
- Lets you look through the laptop's files from the phone, and the phone's from the laptop. It can copy, never change or delete.
- Reaches the laptop from far away through Tailscale, if you turn that on.
- Encrypts everything between your devices. Only a phone that scanned the laptop's code can connect.

## Install

**Laptop:** run `BeamSetup.exe`. Windows may say it protected your PC, because the app has no paid certificate: click *More info*,
then *Run anyway*. In Beam open *Ways to connect* and press *Allow*, so the phone can get in over Wi-Fi.

**Android:** open `Beam.apk` on the phone and allow installs when Android asks. If Play Protect does not know the app, choose to install it anyway.

**iPhone:** Apple only allows apps from outside its store when they are signed with your own Apple ID.

1. Install [Sideloadly](https://sideloadly.io) and iTunes on the laptop, and plug the iPhone in.
2. Drag `Beam.ipa` into Sideloadly, enter your Apple ID and press Start.
3. On the iPhone: Settings, General, VPN & Device Management, tap your Apple ID, Trust.
4. Settings, Privacy & Security, Developer Mode, on. The iPhone restarts.

With a free Apple ID the app stops opening after 7 days. Install it again the same way; your files stay.

**Connect them:** open Beam on the phone, tap *Scan code* and point it at the code in Beam on the laptop.
You do this once. Later the code is under *Ways to connect*, *Connect another phone*.

## Updates

Beam tells you when a newer version is out. Install it over the old one; your phones stay connected.

## Something wrong, or an idea?

[Report it here](https://github.com/myasamoah1/beam/issues) with a free GitHub account. Say which phone and Android or iOS version you have, and what you did
just before. Everyone can read what you write there, so leave out private details, and never post a picture of your pairing code.

## Privacy

Your files go only between your own devices. Beam has no server, no ads and no tracking. Once a day it asks GitHub for the number of the
newest version. Like any website, GitHub sees your internet address when it does.

## Terms

Beam is free to use. See [LICENSE.txt](LICENSE.txt). The Android app contains open-source parts, listed in [THIRD-PARTY.md](THIRD-PARTY.md).
