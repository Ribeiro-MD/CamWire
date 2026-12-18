# CamWire

Your phone's camera is probably better than your laptop's. CamWire turns your Android phone into a webcam for your Linux PC.

Connect it by USB cable, Wi-Fi or Tailscale, then choose **CamWire** as the camera in your video apps.

| | Download |
|---|---|
| **Phone** (Android 7+) | [CamWire.apk](https://www.mediafire.com/file/xxgz1r2lsdwuevl/CamWire.apk/file) |
| **Linux** | [this repository as a ZIP](https://github.com/Ribeiro-MD/CamWire/archive/refs/heads/main.zip) |
| **Windows** | Not yet |

It's video only for now, so keep using your usual microphone.

It's still early: if you try it, [tell me what worked and what didn't](https://github.com/Ribeiro-MD/CamWire/issues).

## Install on Linux

The installer supports Arch, Manjaro, Debian, Ubuntu, Mint, Pop!_OS, Fedora and openSUSE, but so far it has only
been used on Arch. Extract the ZIP somewhere permanent
(the app runs from that folder) and, inside it, run:

```bash
./pc/instalar.sh       # virtual webcam, adb, ffmpeg and PySide6 (asks for your password)
./pc/instalar-app.sh   # adds CamWire to the applications menu
```

If the kernel was just updated, reboot first. With Secure Boot on, accept the "Enroll MOK" screen when rebooting.
In other programs, the camera is called **CamWire**.

## Connect the phone

**By cable:** turn on USB debugging on the phone, plug it in, pick **USB (cable)** under **Connection** and press **Start**.

**Without a cable:** with both on the same Wi-Fi, pick **Wireless (Wi-Fi or Tailscale)** and press **Start**.
The first time, type the 6-digit code from the phone into the PC app.

**On different networks:** [Tailscale](https://tailscale.com/download) puts the phone and the PC on one private network.
It works when the phone is on mobile data, or when the Wi-Fi hides devices from each other (schools, guest networks).

1. Install Tailscale on the PC and sign in: `sudo systemctl enable --now tailscaled`, then `sudo tailscale up`.
2. Install Tailscale on the phone, sign in with **the same account** and accept the VPN request.
3. Connect as you would without a cable. The phone shows up in CamWire marked "Tailscale".

On mobile data the video uses your data plan; 480p uses less.
