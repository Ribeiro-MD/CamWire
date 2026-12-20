# CamWire

Your phone's camera is probably better than your laptop's. CamWire turns your Android phone into a webcam for your Linux PC.

Connect it by USB cable, Wi-Fi or Tailscale, then choose **CamWire** as the camera in your video apps.

| | Download |
|---|---|
| **Phone** (Android 7+) | [CamWire.apk](https://www.mediafire.com/file/xxgz1r2lsdwuevl/CamWire.apk/file) |
| **Linux** | [this repository as a ZIP](https://github.com/Ribeiro-MD/CamWire/archive/refs/heads/main.zip) |
| **Windows** | Not yet |

SHA-256 of the APK (version 0.1.0, about 0.9 MB), to check the file:

```
6277888736a4f5171e71e3245aceb1b33ae91ed439a5ceb9ce94ba8e8bd6f1be
```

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

## Options

On the phone, set these before pressing **Start** (they are locked while streaming):

| Option | Values | Default |
|---|---|---|
| Camera | Front, Back | Front |
| Resolution | 480p, 720p, 1080p | 720p |
| FPS | 15, 24, 30 | 30 |
| Bitrate | 2, 4, 6, 8 Mbps | 4 Mbps |
| Rotation | Automatic, 0°, 90°, 180°, 270° | Automatic |
| Connection | USB (cable), Wireless (Wi-Fi or Tailscale) | USB |

The phone uses the closest size its camera offers with the same proportions, so 480p can come out as 640×360.

On the PC, the window shows a preview, the fps and the Mbps, and has two options: **Landscape image (16:9) with the phone
upright**, which adds black bars, and **Open at login (in the tray)**. Closing the window keeps the webcam running in the
tray; use **Quit** in the tray menu to stop it.

### Command line

`camwire` does the same without the window:

| Option | What it does |
|---|---|
| `--usb` | Connects by cable through `adb forward` (default) |
| `--host IP --code 123456` | Connects without a cable, with the code shown on the phone |
| `--find` | Lists the phones in Wireless mode and exits |
| `--serial X` | Picks a phone when `adb` sees more than one |
| `--port N` | Uses another port (default 27184) |
| `--device /dev/videoN` | Picks the virtual webcam by hand |
| `--preview` | Shows the video in an `ffplay` window, without the virtual webcam |
| `--out file.h264` | Saves the raw H.264 |
| `--horizontal` | Sends 16:9 with black bars when the phone is upright |
| `--once` | Exits when the connection drops instead of trying again |

## Troubleshooting

| Problem | What to do |
|---|---|
| The camera is not in the list of a video app | It only shows up once video is arriving. Start streaming, then reopen the app. |
| "Virtual webcam not found" | Run `./pc/instalar.sh` and reboot. `cat /sys/class/video4linux/video*/name` should list `CamWire`. |
| The module does not load | Reboot if the kernel was updated. With Secure Boot, accept "Enroll MOK". |
| The phone does not show up by cable | `adb devices` must list it as `device`. Accept the USB debugging prompt on the phone. |
| The phone does not show up on Wi-Fi | The router may isolate devices, or a firewall on the PC may block UDP 27185. Use `camwire --host IP --code ...` or Tailscale. |
| The image is sideways | Automatic rotation is read when the connection starts. Reconnect, or pick the angle by hand. |
| A second PC gets no video | The phone serves one PC at a time. |

## What was tested

| | Status |
|---|---|
| USB cable | Galaxy A14 (Android 15) with Arch Linux: 720p at about 29 fps, 1080p at 30 fps |
| Wi-Fi and Tailscale | Only with a simulated phone so far. Reports are welcome. |
| Debian, Ubuntu, Fedora, openSUSE | Package names checked, but the installer was never run on them |

Decoding and rotating 720p at 30 fps takes about 12.5% of one CPU thread on an Intel i3-1115G4, and about 80 MB of RAM
(`ffmpeg` only, without the window).

## Security

- **By cable**, the phone only listens on its own loopback address, and the PC gets there through `adb forward`. There is no
  code, because nothing is open to the network.
- **Without a cable**, the phone listens on every network it is on, and the PC has to send the 6-digit code. Each wrong code
  costs 2 seconds, and a connection that says nothing is dropped after 5 seconds.
- **The video is not encrypted by CamWire.** On plain Wi-Fi, someone able to capture the traffic could see the video and the
  code. On a network you don't trust, use the cable or Tailscale, which encrypts the connection.
- The code is created once per installation and does not change. Clearing the app's data on the phone creates a new one.
- The phone announces its name on the local network every second while Wireless is on.
- The camera only turns on while a PC is connected, and a notification stays visible while the app is available to the PC.
- **Out of scope:** malware on the PC or the phone, and other apps on the phone, which can also reach its loopback address.

## How it works inside

Notes for whoever picks this up later. Code comments are in Portuguese. This repository has the PC side; the source of the
Android app is not published here.

```mermaid
flowchart LR
    subgraph Phone
        A[Camera2] --> B[MediaCodec<br>H.264]
    end
    B -->|"TCP 27184<br>USB, Wi-Fi or Tailscale"| C
    subgraph PC
        C[ribeiromd_link.py] --> D[ffmpeg<br>decode and rotate]
        D --> E["/dev/video10<br>v4l2loopback"]
        D --> F[Preview<br>320 px, 10 fps]
    end
    E --> G[Video apps]
```

### Where things are

| Path | What |
|---|---|
| `pc/ribeiromd_link.py` | The client, also the `camwire` command. Python standard library only: finds the phone, does the handshake, reads the packets and feeds `ffmpeg`. |
| `pc/ribeiromd_link_gui.py` | The window and tray icon (PySide6). `Engine` runs the connection loop in a thread and tells the window what happens through Qt signals. |
| `pc/instalar.sh` | Detects the distribution, installs the packages, sets up `v4l2loopback` to load at boot and links `~/.local/bin/camwire`. |
| `pc/instalar-app.sh` | Adds the window to the applications menu. No `sudo`. |
| `pc/assets/camwire.svg` | Icon |

**Important:** the commands are links to this folder. If you move or delete it, run both installers again from the new place.

### What is stored on the PC

| Path | What |
|---|---|
| `~/.config/RibeiroMD/Link.conf` | Chosen phone, landscape option and pairing codes (in plain text) |
| `~/.config/autostart/camwire.desktop` | Only exists with **Open at login** on |
| `/etc/modprobe.d/v4l2loopback.conf` | Virtual webcam options (`video_nr=10`, `exclusive_caps=1`) |
| `/etc/modules-load.d/v4l2loopback.conf` | Loads the module at boot |

### Finding the phone

The window looks for phones in this order: `adb devices`, then Wi-Fi, then `tailscale status --json`. On Wi-Fi, the phone
sends `CAMWIRE|<name>` by UDP broadcast to port 27185 every second. Broadcasts don't go through Tailscale, which is why the
PC asks Tailscale itself.

### Protocol (v3, TCP port 27184)

The PC speaks first. There is a single connection, and after the handshake data only flows from the phone to the PC.

```mermaid
sequenceDiagram
    participant PC
    participant T as Phone
    PC->>T: "RMDL" + 6-digit code ("000000" by USB)
    alt wrong code
        T-->>PC: "RMDL" + 0
        T->>T: waits 2 s
    else right code
        T-->>PC: "RMDL" + version (3)
        T-->>PC: type 3: size and rotation
        T->>T: turns the camera on
        T-->>PC: type 1: H.264 configuration
        loop until one side disconnects
            T-->>PC: type 2: H.264 frame
        end
    end
```

Every packet has a 14-byte big-endian header, `type u8 | flags u8 | size u32 | pts i64` (microseconds), followed by the data:

| Type | Data |
|---|---|
| 1 | H.264 configuration (SPS/PPS, Annex B) |
| 2 | H.264 frame (flag 1 = keyframe) |
| 3 | `width u16, height u16, rotation u16` (degrees, clockwise), sent before the video |

The PC ignores types it does not know, so new ones can be added without breaking older versions.

### Decisions worth knowing

- **The image is rotated on the PC, not on the phone.** On the phone every frame would have to go through the GPU, which means
  more heat and battery use.
- **Never use `-fflags nobuffer` with `ffmpeg` here.** It throws away the SPS/PPS read while probing, and since the phone only
  sends them once, no frame ever comes out.
- **One `ffmpeg` with `split`** makes both the webcam and the preview, so the video is decoded only once.
- **`exclusive_caps=1`** is what makes Chrome and Discord accept the camera. It is also why it only appears while streaming.

### Trying the installer without installing

```bash
CAMWIRE_DRY=1 ./pc/instalar.sh                                  # only shows the commands
CAMWIRE_DRY=1 CAMWIRE_OS_RELEASE=some-os-release ./pc/instalar.sh   # the same, for another distribution
```

## Uninstall

Quit CamWire from the tray, then:

```bash
rm -f ~/.local/bin/camwire ~/.local/bin/camwire-gui
rm -f ~/.local/share/applications/camwire.desktop ~/.local/share/icons/hicolor/scalable/apps/camwire.svg
rm -f ~/.config/autostart/camwire.desktop ~/.config/RibeiroMD/Link.conf
sudo rm -f /etc/modules-load.d/v4l2loopback.conf /etc/modprobe.d/v4l2loopback.conf
```

The last line also affects other programs that use `v4l2loopback`. The packages stay installed.

## License

[MIT](LICENSE)
