> Sanitized mirror of Forgejo `serhii/vr-workspace`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/vr-workspace` | Synced: 2026-12-30T23:40:09Z

---

# VR Workspace

VR Workspace extends a Hyprland Linux desktop to a Meta Quest 3 over Wi-Fi or a USB network link.

Each monitor is a separate 3D panel in passthrough. The layout follows Hyprland. The native OpenXR client renders the panels, decodes PyroWave video, and controls placement with Touch controllers.

## Components

- `server/core` — .NET 10 server. It handles TCP JSON control, UDP discovery, layout profiles, QR pairing, virtual outputs, cursor sampling, and helper processes.
- `server/helper` — Rust helper. It captures a Wayland output with `wlr-screencopy`, encodes with PyroWave (Vulkan) or FFmpeg VAAPI HEVC/H.264, and sends UDP fragments.
- `client/native-openxr` — native C++ OpenXR client for Quest 3. It uses passthrough, MediaCodec for HEVC/H.264, Vulkan fragment-path decode for PyroWave, and GLES rendering.
- `docs` — architecture, decisions, protocol, and glossary.
- `protocol` — JSON schemas and header definitions.
- `scripts` — build and end-to-end test scripts.
- `tools` — Python control and UDP test tools.

## Features

- One 3D panel for each physical and virtual monitor; up to 8 active streams.
- PyroWave 4:4:4 for full frames, lossless 64x64 tiles for small changes, HEVC/H.264 fallback.
- NACK retransmission, keyframe requests, sequence gap recovery, and ACK-based flow control.
- Idle capture mode: helper slows to 15 fps after 800 ms without changes.
- Virtual monitors follow the client connection: server restores them on connect, moves workspaces to the physical display, and removes them on disconnect.
- Layout keeper restores virtual output geometry after Hyprland config reloads.
- USB network mode (`cdc_ncm`): Quest `usb0` and PC USB Ethernet interface, no Wi-Fi video traffic.
- Toolbar: `+ ADD`, `- DEL`, `FIX/UNFIX`, `HIDE`, `COLOR`, and render scale `1X`–`4X`.
- Color settings: brightness, contrast, gamma, reset, saved to client config.
- Controller interaction: trigger selects/drags a panel, thumbstick rotates, two-hand trigger gesture scales and moves a panel, panel poses and sizes persist.
- Ray pointers show hit markers, highlight toolbar buttons, and hide after 3 seconds of inactivity.

## Requirements

- Linux with Hyprland 0.57.2 (Lua config with `hl.monitor`)
- .NET 10 SDK
- Rust toolchain
- FFmpeg development libraries (`libavcodec`, `libswscale`)
- Wayland client libraries
- Android SDK, NDK 29.0.14206865, and Android OpenXR loader in `client/native-openxr/libs`
- Vulkan runtime on the PC and Quest 3
- PyroWave shared libraries are included in the repository for Linux and Android

## Build

```bash
./scripts/build.sh
./scripts/build_openxr_client.sh
```

`build.sh` builds `server/helper` and `server/core`. `build_openxr_client.sh` builds `client/native-openxr/build/vrspatial.apk`.

Optional: rebuild the bundled PyroWave libraries from source. The script clones the pinned PyroWave commit and Granite dependency into `third_party/pyrowave` (ignored by git):

```bash
./scripts/build_pyrowave.sh
```

Install the client:

```bash
adb install -r client/native-openxr/build/vrspatial.apk
```

## Run

Server:

```bash
cd server/core
dotnet run -c Release -- pair --show
dotnet run -c Release -- serve
```

Client over Wi-Fi:

```bash
adb shell am start -n com.vrworkspace.spatial/com.vrworkspace.spatial.MainActivity \
  --es host 192.168.50.197 --ei port 47801 --es token "<token>"
```

Client over USB network:

```bash
adb shell cmd usb set-functions ncm
# Quest usb0: 10.86.13.37/29; assign 10.86.13.33/29 to the PC cdc_ncm interface
adb shell am start -n com.vrworkspace.spatial/com.vrworkspace.spatial.MainActivity \
  --es host 10.86.13.33 --ei port 47801 --es token "<token>"
```

The client stores host, port, token, render scale, and color settings in its internal `config.json`. The client binds its sockets to the USB network when it is present.

## Test

```bash
./scripts/e2e_test.sh
```

The test creates a temporary virtual output, streams HEVC to a UDP receiver, checks decoded frames and tile batches, and removes the output.

## Documents

- `docs/architecture.md` — components, data flow, and current limits.
- `docs/decisions.md` — initial design decisions and later implementation notes.
- `docs/protocol.md` — control messages, video header, PyroWave packets, tile batches, ACK/NACK/keyframe packets.
- `docs/glossary.md` — project terms.
- `THIRD_PARTY_NOTICES.md` — PyroWave and Granite licenses.

## Repository layout

```text
client/native-openxr/   Quest 3 OpenXR client (C++, Java, GLES, Vulkan)
docs/                   Design and protocol documents
protocol/               Protocol schemas
scripts/                Build and test scripts
server/core/            Linux server (.NET 10)
server/helper/          Capture and encode helper (Rust, PyroWave bridge)
tools/                  Python test utilities
```
