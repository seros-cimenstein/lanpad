<div align="center">

<img src="docs/logo.svg" width="84" alt="Phone with a touchpad gesture">

# LanPad

**Use your Android phone as a Linux touchpad over USB or Wi-Fi.**

The phone app keeps the display on and pitch black while it sends finger positions to the
PC. The Linux daemon creates a virtual touchpad that your compositor can configure like a
built-in one.

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white) ![Android 8+](https://img.shields.io/badge/Android-8%2B-2e7b60?logo=android&logoColor=white) ![Linux uinput](https://img.shields.io/badge/Linux-uinput-36465a?logo=linux&logoColor=white) ![MIT](https://img.shields.io/badge/license-MIT-7c9cff)

</div>

---

## What you get

- Pointer acceleration, tap-to-click, tap-and-drag, two-finger scrolling, pinch, and
  three- and four-finger swipes through libinput. Your compositor's touchpad settings
  apply (for example, on Sway, GNOME, or KDE).
- A USB connection that comes back when you reconnect the phone, or Wi-Fi discovery when
  the cable is out.
- Optional [kbfollow integration](#following-kbfollow-between-machines) to move a pointer
  on whichever machine the Bluetooth keyboard is using.

## How it works

```mermaid
flowchart LR
  you(("You<br/>Android phone<br/>move your fingers"))
  app(("Android app<br/>black display<br/>streams touch frames"))
  you -->|"touch gestures"| app
  pc(("PC daemon<br/>USB or Wi-Fi<br/>checks and smooths"))
  app -->|"send touch frames"| pc
  pad(("Virtual touchpad<br/>uinput and libinput<br/>interprets gestures"))
  pc -->|"multitouch events"| pad
  pad -.->|"pointer and gestures"| you
```

## Quick start

```sh
git clone https://github.com/seros-cimenstein/lanpad.git
cd lanpad
```

### Android app

**Needs:** Android 8 or newer, a USB cable, and USB debugging enabled on the phone. On the
Linux PC, have Python 3.10+, [python-evdev](https://pypi.org/project/evdev/), and `adb`
(`android-tools` or `ADB=/path/to/adb`). Building the APK needs a JDK that supports
`javac --release 11`; first-time SDK downloads also need `curl`, `unzip`, and internet access.

Plug in the phone, accept its USB debugging prompt, and run:

```sh
./lanpad.py pair  # builds the APK if needed, installs it over USB, and shares a random key
```

No Android Studio is needed. `pair` downloads the Android build tools into `.sdk/` on
first build unless you supply them. See [Android SDK pieces](#android-sdk-pieces) below.
Use `pair -s SERIAL` if several phones are connected, or `pair --rebuild` to rebuild the app.
Hold the phone in landscape with its top on the left.

### Linux daemon

**Needs:** Linux with uinput and libinput, Python 3.10+, `python-evdev`, and write access
to `/dev/uinput` (logind grants it to the active seat user on most distros). USB needs
`adb`; Wi-Fi-only serving does not, but initial pairing still uses USB.

After pairing, run `./lanpad.py serve` in the foreground and open LanPad on the phone.
Or, on a systemd desktop, install and start the user service instead:

```sh
./lanpad.py install-service  # starts now and with the graphical session
journalctl --user -u lanpad.service -f
```

The service uses the script at its current absolute path. Keep the checkout in place
after installation.

### USB or Wi-Fi

- **USB**: works whenever the phone is plugged in. The daemon keeps `adb reverse` set up
  across reconnects and opens the app when the phone appears. If the phone goes to sleep
  while LanPad is in front (a grip easily presses the power button), the daemon wakes it
  and LanPad reappears over the lock screen; to turn the phone off on purpose, leave the
  app (Home/Back) first.
- **Wi-Fi**: works when the cable is out; the app finds the PC by broadcast. If a firewall
  is active, allow the port once, e.g. `sudo ufw allow in on wlan0 to any port 47474 proto udp`.

Pair once over USB even if you plan to use Wi-Fi only.

### Android SDK pieces

The SDK is not part of this repository. `android/build.sh` (run by `pair`) needs only two
packages from Google's repository and fetches them into `.sdk/` (about 150 MB unpacked):

- `https://dl.google.com/android/repository/build-tools_r37_linux.zip` → `.sdk/android-37.0/`
  (`aapt`, `aapt2`, `d8`, `zipalign`, `apksigner`)
- `https://dl.google.com/android/repository/platform-30_r03.zip` → `.sdk/android-11/android.jar`

To use build-tools and a platform jar you already have, set `ANDROID_BUILD_TOOLS=<dir>` and
`ANDROID_JAR=<path>/android.jar`; then nothing is downloaded. The APK is signed with the
standard Android debug key (`~/.android/debug.keystore`, created if missing).

## Following kbfollow between machines

If a [kbfollow](https://github.com/seros-cimenstein/lan-tools/tree/main/kbfollow) sender
(formerly called lanmouse) runs on this PC, LanPad follows its keyboard-driven target (read
from `~/.config/kbfollow-indicator/config.json`: `status_url`, `token`):

- target `local`: the phone is this PC's native touchpad, as above;
- target is a receiver (`laptop`, `desktop`, …): the phone drives a relative mouse,
  `LanPad pointer`, which kbfollow grabs and forwards over its existing connection. The sender's
  `mouse_match` must list it, e.g. `["Logitech M215", "LanPad pointer"]`.

kbfollow only carries mouse events, so on a receiver LanPad interprets gestures itself, with
libinput's conventions: move, tap = left click, two-finger tap = right, three-finger tap =
middle, double-tap, tap-and-drag, two-finger (natural) scrolling. Pinch and three/four-finger
swipes stay local-only.

## Settings

| Option | Default | What it changes |
|---|---|---|
| `--diagonal INCHES` | `5.0` | Phone screen size used by libinput for acceleration and gesture distances. |
| `--remote-gain` | `0.5` | Pointer speed on kbfollow receivers. |
| `--remote-natural-scroll` / `--no-remote-natural-scroll` | On | Scroll direction on kbfollow receivers. |
| `--kbfollow PATH` / `--no-kbfollow` | `~/.config/kbfollow-indicator/config.json` if present | Use a different kbfollow indicator config or turn off integration. |
| `--no-usb` | Off | Serve over Wi-Fi only; do not manage `adb reverse`. |
| `--port PORT` | `47474` | UDP port on Wi-Fi and TCP port for the USB tunnel. |

Put `--port` **before** `pair`, `serve`, or `install-service`, and use the same value for
pairing and serving. Put other options in this table after `serve` or `install-service`.

## Project layout and protocol

- [`android/`](android/) is a single-activity app built with
  [`android/build.sh`](android/build.sh) (javac → d8 → aapt2 → apksigner, no Gradle).
  Every finger-down gets a fresh track ID; frames are repeated every 40 ms while fingers
  rest so the PC can tell a resting finger from packet loss.
- [`lanpad.py`](lanpad.py) authenticates packets (HMAC-SHA256, truncated, with per-session sequence
  numbers against replay), converts frames to evdev multitouch protocol B, and smooths
  each finger with a [1€ filter](https://gery.casiez.net/1euro/). Cheap touch panels
  report coarse, "sticky" positions; without smoothing a slow drag arrives as stalls plus
  jumps, which libinput accelerates like flicks and precision is lost.

Wire format (big endian): `"LPD1" | type:u8 | body | mac[16]`, see
[`MainActivity.java`](android/src/dev/lanpad/MainActivity.java).
Over USB each packet is prefixed with a u16 length.

## Status and limitations

- Developed with a single Android phone and a sway desktop; other phones, panels and
  compositors are untested.
- Linux only (uinput, libinput). The phone app is sideloaded with a debug key.
- Packets are authenticated, not encrypted. Not security-audited.

## License

MIT, see [LICENSE](LICENSE).
