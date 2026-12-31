> Sanitized mirror of Forgejo `serhii/vr-workspace`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/vr-workspace` | Synced: 2026-12-31T21:24:30Z

---

# VR Workspace

VR Workspace extends a Hyprland Linux desktop to a Meta Quest 3 through Wi-Fi or a USB network link.

Each monitor is a separate 3D panel in passthrough. The layout follows Hyprland. The native OpenXR client renders the panels, decodes PyroWave video, and controls placement with Touch controllers.

## Components

- `server/core` — .NET 10 server. It handles TCP JSON control, UDP discovery, layout profiles, QR pairing, virtual outputs, cursor sampling, and helper processes.
- `server/helper` — Rust helper. It captures a Wayland output with `wlr-screencopy`, encodes with PyroWave (Vulkan) or FFmpeg VAAPI HEVC/H.264, and sends UDP fragments.
- `server/desktop` — Rust desktop controller. It gives the server a system tray icon (`ksni`) and a Ratatui TUI for all server settings.
- `client/native-openxr` — native C++ OpenXR client for Quest 3. It uses passthrough, MediaCodec for HEVC/H.264, Vulkan fragment-path decode for PyroWave, and GLES rendering.
- `docs` — architecture, decisions, protocol, and glossary.
- `protocol` — JSON schemas and header definitions.
- `scripts` — build and end-to-end test scripts.
- `tools` — Python control and UDP test tools.

## Features

- One 3D panel for each physical and virtual monitor. Up to 8 active streams.
- PyroWave 4:4:4 for full frames, lossless 64x64 tiles for small changes, HEVC/H.264 fallback.
- NACK retransmission, keyframe requests, sequence gap recovery, and ACK-based flow control.
- Client UDP discovery and automatic reconnect retries when the server restarts or the network changes.
- Camera QR pairing: when the client has no token or the token is rejected, it opens the Quest passthrough camera, scans the server pairing QR with quirc, and saves host, port, and token automatically. Manual ADB provisioning remains available.
- AprilTag tracking: after the control connection starts, the client camera detects tag36h11 markers, estimates pose and scale in meters, filters unstable detections across frames, and logs tag id, distance, pose, confidence, and lost state. The screen tag uses a 32 mm physical size; other printed markers use 50 mm. The latest scale is exposed to keyboard and layout tracking.
- Keyboard PnP anchor: the client detects keycaps in camera frames, matches the ThinkPad T14s Gen 4 template using the AprilTag desk orientation and metric scale, refines the pose with nonlinear PnP, and saves the calibration in `config.json`. After calibration the keyboard anchor tracks the laptop, applies only stable filtered movements when the head is still, and falls back to the last known pose with `KB LOST - LAST POSE` in the toolbar and status line. Start calibration with `Menu` → `SCREENS` → `CALIB`; the AprilTag is required during calibration and can be hidden afterward. `LEVEL` in the `SCREENS` tab removes pitch and roll from every panel to restore the horizon.
- Keyboard tracking template: the client loads the ThinkPad T14s Gen 4 key grid and TrackPoint template from APK assets and logs a clear diagnostic when the template is missing or invalid. See `docs/keyboard-calibration.md` for the photo calibration procedure and tolerances.
- Screen tag overlay: a layer-shell overlay draws an AprilTag 36h11 marker and dark area cover in the top-right corner of eDP-1. The helper blanks that cover rectangle before frame classification, so neither PyroWave frames nor lossless tile updates ever contain the tag. The overlay is off by default; enable it from the TUI Server page or the tray Server menu only when screen-tag calibration is needed.
- Idle capture mode: helper slows to 15 fps after 800 ms without changes.
- Virtual monitors follow the client connection: server restores them on connect, moves workspaces to the physical display, and removes them on disconnect.
- Layout keeper restores virtual output geometry after Hyprland config reloads.
- USB network mode (`cdc_ncm`): Quest `usb0` and PC USB Ethernet interface, no Wi-Fi video traffic.
- Toolbar: `+ ADD`, `- DEL`, `FIX/UNFIX`, `HIDE`, `COLOR`, and render scale `1X`–`4X`.
- Color settings: brightness, contrast, gamma, reset, saved to client config.
- Controller interaction works on all panels: trigger drag moves a panel freely in 3D space, thumbstick rotates it, and the two-hand trigger gesture scales and moves it. Each monitor stays in its own plane; per-panel poses and sizes persist. Direct manipulation automatically leaves fixed layout mode.
- After a panel moves, the client detects the change, projects panel positions onto the physical anchor frame, rebuilds an adjacent Hyprland monitor layout, and sends layout moves to the server. The physical monitor stays at Hyprland `0,0`.
- Cursor transitions between arbitrary panel planes are projected and interpolated: the cursor glides from the exit point on one panel to the entry point on the next instead of jumping.
- AR/VR mode toggle in the toolbar: passthrough AR by default, opaque VR mode without restart, persisted in `config.json`.
- Spatial anchor persistence: the SCREENS tab has `ANCHOR` to create and save a persistent Quest spatial anchor with all panels attached relative to it, and `RESET` to erase the anchor and return to keyboard/marker fallback. On start the client queries the saved UUID, enables the locatable component, and restores the saved panel layout relative to the anchor. The manifest requests the Quest anchor permissions for native OpenXR spatial entities.
- Display refresh rate setting in the VIEW tab cycles through supported rates from 70 Hz to the headset maximum (72, 80, 90, 120 Hz on Quest 3). The default is the maximum rate and the choice persists in `config.json` as `refresh_rate`. The Android manifest declares `com.oculus.supportedDevices` so Quest 3 exposes all rates.
- Client-side mouse cursor from the active Xcursor theme: the server sends the cursor bitmap, size, and hotspot; the client draws it on the panel at the sampled pointer position.
- Compact toolbar with category tabs: `SCREENS` (add/delete/fix), `VIEW` (render scale, AR/VR mode), `COLOR` (brightness, contrast, gamma, reset), and `LINK` (USB/Wi-Fi selection and connection details). The toolbar stays hidden on connect; press `Menu` on the controller to show it.
- `LINK` page buttons select the client transport. The `LINK ... PREF ...` line shows the active transport, USB generation (`2.0` or `3.0`), and server endpoint. The client does not fall back to the other transport. It reconnects automatically when the selected transport becomes available.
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

## Install

```bash
make install
```

`make install` builds the Rust helper, the .NET server, the Rust desktop controller, and the Quest APK. It then:

- Installs `vr-server`, `vr-helper`, `libvrpw_bridge.so`, `libpyrowave-shared.so`, and `vr-workspace` in `~/.local`.
- Installs and starts the systemd user units `vr-workspace.service` (server) and `vr-workspace-tray.service` (tray icon).
- Installs the desktop entry and icon.
- Installs `vrspatial.apk` on a connected Quest 3 over ADB if an authorized device exists.
- Starts the headset client and injects the current pairing token. The client finds the server automatically with UDP discovery.

Default prefix is `~/.local`. Change it with `PREFIX=/path make install`.

If the headset is not connected, `make install` prints a warning. Connect the Quest 3 with USB debugging enabled and run:

```bash
make install-headset
```

After a token rotation or a client reinstall, send the current token to the headset and restart the client:

```bash
make provision-headset
```

The client retries the connection automatically. It tries the saved address first and uses UDP discovery on port 47800 when the saved address does not answer.

## Desktop TUI and tray

Run the TUI:

```bash
vr-workspace tui
```

The tray icon opens a menu with server start/stop/restart, streaming presets, idle capture settings, layout actions, server ports, pairing QR actions, and the TUI launcher. The Pairing submenu toggles between `Show pairing QR` and `Close pairing QR`; the QR window is managed by the controller and closes on demand. The TUI Pairing tab and `vr-workspace qr --close` provide the same close action.

The TUI has five sections:

1. `Status` — service state, ports, preset, token, paths, and recent journal log.
2. `Streaming` — preset, idle capture FPS, and idle timeout.
3. `Layout` — fixed layout toggle, virtual monitors, and virtual monitor fields (name, size, refresh, position, scale, physical size).
4. `Pairing` — show or close the pairing QR window, rotate the token, and show the token.
5. `Server` — control port, discovery port, and helper path override.

The TUI and tray edit `~/.config/vr-workspace/settings.json` and `~/.config/vr-workspace/profile.json`. Press `S` in the TUI to restart the server and apply changes.

## Build without install

```bash
./scripts/build.sh
./scripts/build_openxr_client.sh
```

`build.sh` builds `server/helper`, `server/core`, and `server/desktop`. `build_openxr_client.sh` builds `client/native-openxr/build/vrspatial.apk`.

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

With the systemd unit installed:

```bash
systemctl --user status vr-workspace.service
systemctl --user restart vr-workspace.service
vr-workspace status
```

The server reads ports and idle settings from `~/.config/vr-workspace/settings.json`. Command-line options override these values.

Client over Wi-Fi:

```bash
adb shell am start -n com.vrworkspace.spatial/com.vrworkspace.spatial.MainActivity \
  --es host 192.168.50.197 --ei port 47801 --es token "<token>"
```

Client over USB network:

```bash
adb shell cmd usb set-functions ncm
# Quest usb0: 10.86.13.37/29. Assign 10.86.13.33/29 to the PC cdc_ncm interface.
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
server/desktop/         Rust TUI and tray controller (Ratatui, ksni)
packaging/              systemd user units and desktop entry templates
tools/                  Python test utilities
```
