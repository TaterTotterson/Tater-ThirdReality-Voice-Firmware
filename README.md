# Tater ThirdReality Voice Firmware

<p align="center">
  <a href="https://taterassistant.com">
    <img alt="Visit Tater Assistant" src="https://img.shields.io/badge/Tater%20Assistant-Visit%20Website-F28C28?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://taterwakewords.com/">
    <img alt="Tater Wake Words: browse or request a wake word" src="https://img.shields.io/badge/Tater%20Wake%20Words-Browse%20and%20Request-F28C28?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" />
  </a>
</p>

Tater firmware for the
[ThirdReality Voice & Music Assistant](https://github.com/thirdreality/voice-music-assistant).
This is an independent firmware fork that retains the vendor's Amlogic board
support while replacing its voice application with
[Tater Linux Satellite](https://github.com/TaterTotterson/Tater-Linux-Satellite).

Pair and manage the satellite through **Tater** or the
[Home Assistant bridge](https://github.com/TaterTotterson/Tater-Home-Assistant-Satellites),
including wake words, volume, name, and room settings.

The hardware is not a Pine64 board. It is an Amlogic A113X/S420 Linux appliance
with 256 MB RAM and 512 MB NAND. It belongs in the same broad embedded-Linux
satellite category, but it requires ThirdReality's kernel, bootloader, device
tree, audio routing, LEDs, and recovery image format.

Continuous Bluetooth scanning is **off by default**. In Tater's global satellite
settings or the Home Assistant bridge's Voice Defaults, enable **Continuous
Bluetooth scanning** to receive ongoing BLE sensor broadcasts. Each capable
satellite can choose **Use global setting**, **On**, or **Off**. Scanning pauses
during voice activity. Turning it off preserves active GATT connections and
manual discovery. This does not restore Tater room presence or movement tracking;
HA integrations can consume the forwarded advertisements independently.

## Architecture

```text
ThirdReality Amlogic BSP / Buildroot
├── Tater Linux Satellite (pinned Git commit)
│   ├── local Hey Tater wake word and playback-reference AEC
│   ├── outbound authenticated Tater WebSocket
│   ├── on-demand BLE discovery, opt-in continuous listening and GATT proxy
│   ├── timers, live settings, and signed OTA
│   └── localhost hardware API
├── Official Sendspin Linux player
│   ├── Music Assistant and Tater discovery over mDNS
│   ├── synchronized PCM/FLAC playback and render-clock feedback
│   └── stereo, left, right, and mono output routing
├── ThirdReality hardware bridge
│   ├── LED ring
│   ├── home and mute buttons
│   └── system volume and microphone mute
└── Tater-native voice, TTS overlays, announcements, and audio scenes
```

The application source is pinned in
`buildroot/package/thirdreality/tater-linux-satellite/tater-linux-satellite.mk`.
A weekly CI check reports when Tater Linux Satellite `main` moves ahead.
Shared wake engines, boundary handling, Bluetooth, and audio features come
directly from that published source. This repository keeps the S420 hardware,
provisioning, and signed-update adapter; see [runtime ownership](docs/PARITY.md#shared-runtime-ownership).

## Current status

The S420 is now a supported Tater-native satellite with released factory and
OTA images. The current release is `s420-0.2.29`. The complete first-install
path has been exercised on physical hardware: Tater can use the ThirdReality
debug board to enter Amlogic USB-burn mode, write the verified factory image,
boot the speaker, and verify the installed Tater runtime.

The everyday device path is also in place:

- first-boot `Tater-Setup-XXXX` hotspot and captive portal
- authenticated pairing with Tater or the HA bridge, with persistent Wi-Fi,
  room, name, and settings
- live name and room changes from Tater, the HA bridge, or HA's device editor
  through the updated bridge, saved in `/data/conf/tater.json` without resetting
  Wi-Fi, credentials, or the stable device ID
- local wake word, microphone streaming, STT/TTS, continued chat, and timers
- selectable microWakeWord, ONNX openWakeWord, or NanoWakeWord CNN/GRU
  detection, plus MWW+OWW and MWW+NWW confirmation modes on the same
  beamformed microphone stream with model-provided calibration
- **speak without pausing:** a matching wake-boundary model helps preserve
  commands spoken immediately after the wake phrase, such as
  “Hey Tater, turn on the lights.”
- **recommended wake setup:** use **dual mode (MWW + OWW or MWW + NWW)** for
  fully on-device false-wake prevention. Both detectors must agree on the same
  wake phrase; this check needs no STT service
- **MWW-only setups:** enable **STT wake verification** in Tater or the Home
  Assistant bridge for false-wake prevention through your configured STT service
- playback-gated WebRTC AEC from the S420 codec loopback, with unchanged mic
  gain and automatic fallback to the existing mono capture path
- live wake sensitivity and a `tv_nearby` candidate profile that requires the
  configured STT verifier but safely fails open when verification is unavailable
- optional STT wake verification through Tater or the HA bridge, with observe,
  enforce, and fail-open modes
- wake models, thresholds, and wake-sound settings managed through Tater or the
  HA bridge, including the complete built-in sound catalog, No Sound, and
  cached custom WAV URLs
- ThirdReality LEDs, Home/Tap buttons, volume controls, and microphone mute
- on-demand BLE discovery and a BlueZ GATT proxy using the onboard BCM43438,
  with discovery paused during voice, streamed playback, and OTA work
- official Sendspin playback for Tater, Music Assistant, and other compatible
  controllers, including synchronized multi-room and stereo-pair routing
- Tater-native ducked voice overlays and audio-scene v1 foreground/background
  mixing, with stalled-playback recovery and optional TTS wake-word barge-in
- animated listening, thinking, tool-call, and replying LED states using the
  selected Tater color, brightness, and animation style
- signed OTA from Tater or the HA bridge, with routine updates preserving
  pairing and settings
- serial logs and full factory recovery through the debug board

The debug board is required only for a clean factory install or recovery; it is
not required for routine OTA. Browser USB flashing is not supported because the
S420 uses Amlogic USB-burn mode rather than the ESP WebUSB protocol.

The Sendspin player, scene, scheduled-overlay, recovery, and barge-in paths are
implemented and covered by automated tests; further physical S420 regression
testing can refine their tuning. Tater does not claim ownership of
the proprietary Amlogic secure-boot root, and real-world stereo calibration can
still be refined. The new Bluetooth GATT path supports two active connections
and secure six-digit PIN pairing; physical pairing, reconnect, and radio
coexistence checks remain to be completed on S420 hardware. Bluetooth speaker
audio profiles are not included. Sendspin uses Wi-Fi for local playback.

See [the parity matrix](docs/PARITY.md) for the exact supported and deferred
features. See [the runtime network policy](docs/NETWORK.md) for every fixed or
configured outbound destination in the Tater image.

## Build

Linux CI from a case-sensitive checkout is authoritative. The vendor kernel
and toolchain contain filenames that differ only by case, so neither a native
build nor a bind-mounted Docker build from case-insensitive macOS can faithfully
represent every source path. The Docker builder explicitly uses `linux/amd64`
for compatibility with ThirdReality's x86_64 toolchains.

Initialize the vendor toolchain:

```sh
git submodule update --init --depth 1
```

For a disposable development build:

```sh
./script/generate_development_ota_key.sh
TATER_SWUPDATE_PRIVATE_KEY_FILE=.secrets/swupdate-development-private.pem \
  ./go --docker trspk 0.2.29
```

Artifacts are written to `image/` as an Amlogic USB-burn image and a signed
SWUpdate package. Production builds must use an externally escrowed OTA signing
key; see [the security model](docs/SECURITY.md).

For release packaging, first-install requirements, artifact verification, and
recovery instructions, see [Flashing the S420](docs/FLASHING.md).

## Provision and operate

On first boot, the speaker creates an open `Tater-Setup-XXXX` Wi-Fi network.
Join it and use the captive portal (or open `http://192.168.4.1`) to enter the
2.4 GHz Wi-Fi credentials, controller URL from Tater or the HA bridge, pairing
code or token, room, and speaker name. The setup network has no internet route and disappears after the
speaker saves its configuration and restarts.

Bluetooth provisioning and Improv are not included in the production image.
Sendspin and its mDNS advertisement start automatically after provisioning.
Bluetooth remains off until an explicit **Scan for devices** or a device operation
from Tater or the HA bridge. Discovery times out automatically; active device
connections keep Bluetooth enabled until disconnected. Bonds are retained under
`/data/conf/bluez`, with authenticated bond markers in
`/data/conf/bluetooth-bonds.json`; PINs are never saved by Tater. Broadcast-only
sensors are not monitored continuously. This requires a system image update to
install BlueZ and Bleak; an application-only update cannot add those dependencies.
The local serial recovery console can still configure Tater directly:

```sh
tater-configure \
  --server-url https://tater.example.com \
  --pairing-code YOUR_ONE_TIME_CODE \
  --room Kitchen \
  --name "Kitchen Tater"
```

Long-press the Tap button to erase Wi-Fi and Tater pairing and reopen the setup
hotspot. See [provisioning](docs/PROVISIONING.md) for the full flow, storage
paths, and recovery controls.

For a non-recording channel-map check on physical hardware, speak and play
local audio while running:

```sh
tater-s420-audio-diagnostic --seconds 8
```

The expected map is physical microphones on channels 0/1 and rendered stereo
playback references on channels 2/3. The production voice path uses mic 0;
mic 1 remains diagnostic-only until measured hardware data justifies a
two-microphone algorithm.

## Validate without building an image

```sh
python3 script/validate_firmware.py
python3 -m unittest discover -s tests -v
```

## Upstreams

- Board support: [thirdreality/voice-music-assistant](https://github.com/thirdreality/voice-music-assistant)
- Voice application: [TaterTotterson/Tater-Linux-Satellite](https://github.com/TaterTotterson/Tater-Linux-Satellite)
- Synchronized playback: [Sendspin/sendspin-cpp-cli](https://github.com/Sendspin/sendspin-cpp-cli)

This fork retains the upstream Apache-2.0 license.

## Trademarks

The Tater name and logo are governed by the [Tater Trademark Policy](TRADEMARKS.md).
