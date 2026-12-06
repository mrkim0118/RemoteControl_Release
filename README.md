<p align="center">
  <img src="Assets/icon.png" width="128" alt="RemoteControl icon">
</p>

<h1 align="center">RemoteControl</h1>

<p align="center">Encrypted one-to-one remote desktop control for Windows on your LAN or VPN.</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a></p>

![Screenshot](Assets/screenshot.png)

One PC runs the host and shows its IP address and a one-time password; the other connects as a viewer to see and control its screen. The password never crosses the network, and every frame, key press and clipboard text is encrypted with AES-256-GCM.

## Download

Get the latest release from the [Releases](https://github.com/mrkim0118/RemoteControl_Release/releases/latest) page:

- `RemoteControl-Setup-x.y.z.exe`: installer (installs to `C:\Program Files\RemoteControl` for all users)

## Features

- **Host and viewer in one app**: Pick "Host" to share this PC or "Client" to control another.
- **One-time password**: The host shows a new random numeric password each time (4 to 12 digits), or a fixed password of 8 or more characters for unattended access.
- **Encrypted session**: ECDH key exchange plus the password, AES-256-GCM for all traffic, and per-connection keys.
- **Brute-force protection**: After too many failed or stalled logins, the host blocks that IP for a while (5 tries / 300 seconds by default).
- **Sends only what changed**: The screen is compared in 64 px tiles and only changed tiles are sent, so typing or moving the mouse costs a few KB per frame instead of a whole screen.
- **GPU capture and H.264 video**: The host captures the screen with DXGI Desktop Duplication and sends large changes (scrolling, video, dragging windows) as H.264 from the GPU's hardware encoder (NVIDIA, Intel or AMD through Media Foundation, with a software fallback) at up to 60 fps. Small changes still go as sharp JPEG tiles, and 0.5 s after the screen stops a sharp full frame replaces the video image. Turn it off in Settings to use JPEG only.
- **Quality presets**: Switch between best quality, high quality, balanced and speed first while connected.
- **Full screen**: Full screen viewer with a slim top bar for the view menu, input, window mode, minimize and exit.
- **View menu**: Fit, stretch or actual size (1:1, scrolls when the remote screen is larger than the window), plus the options below.
- **Mini window**: A small always-on-top window in the corner of the screen, with adjustable opacity.
- **System shortcuts**: Alt+Tab, Win, Alt+F4, Ctrl+Esc and similar keys go to the remote PC instead of this one while the viewer is in front (can be turned off in the view menu).
- **Cursor mode**: Show the remote cursor drawn into the video (exact shape) or your own cursor (no delay).
- **File transfer**: Drop files on the remote screen, or click **Send files**, to copy them to the host's Desktop in a `RemoteControl 받은 파일` folder.
- **Monitor selection**: Pick which of the host's monitors to view. Monitors with different resolutions and scaling are captured and controlled in physical pixels.
- **Remote sound**: Hear what the host is playing. Turn it on or off with the **Sound** check box.
- **Connection info**: The title bar and a small panel in the lower right of the remote screen show the session time, resolution, frame rate, received bandwidth, round-trip latency and the host's capture and encode time.
- **Session control on the host**: The host window shows who is connected and for how long, and **Disconnect** drops that viewer while the host keeps waiting for the next one.
- **Special keys**: Send Alt+Tab, Win, Win+D, Win+E, Alt+F4 and Esc from a menu, or lock the remote PC (Win+L).
- **Clipboard sync**: Text copied on either side after connecting appears on the other side.
- **Recent connections**: Reconnect to recent hosts by address and alias. Passwords are never saved.
- **Auto reconnect**: Retries up to 5 times when the connection drops.
- **Update check**: On launch, checks the latest GitHub release and asks whether to download and install the new version.

### Security

- The viewer proves it knows the password with an HMAC bound to a fresh ECDH secret, so someone who only records the traffic cannot test password guesses or decrypt the session.
- Each direction has its own key and a packet counter as the nonce, so replayed, reordered or altered packets end the session.
- The fixed password is stored encrypted with Windows DPAPI for the current user.
- The viewer runs as a normal user. Only the host asks for administrator rights, so it can control elevated windows.

See [SECURITY.md](SECURITY.md) for the protocol and the remaining limits.

## Requirements

- Windows 10 or 11 (x64)
- The .NET runtime is included, so nothing else needs to be installed.
- Both PCs on the same LAN or VPN, with TCP port 7777 (changeable) reachable on the host.

## Usage

### Share this PC (host)

1. Start RemoteControl and choose **Host**. Allow the administrator prompt so remote input also reaches elevated windows.
2. Tell the other person the **IP address** and **password** shown in the window. **New password** issues a fresh one. When [Tailscale](https://tailscale.com) is connected, the window also shows the **Tailscale IP**; a viewer on another network connects to that address.
3. While a viewer is connected, the status badge turns green and shows its IP address and the session time. **Disconnect** drops that viewer only; **Stop server** ends hosting.

### Control another PC (client)

1. Choose **Client**, enter the host's IP address, port and password, and click **Connect**.
2. Move the mouse over the remote screen and type to control it. Pick a quality preset and the monitor in the toolbar. **View** holds the view mode (fit, stretch or actual size), full screen, the mini window, the cursor mode and the shortcut and connection-info options.
3. To copy files to the host, drop them on the remote screen or click **Send files**. They are saved on the host's Desktop in `RemoteControl 받은 파일`; a name that already exists gets a number, such as `report (1).pdf`.
4. **Disconnect** ends the session. Any keys still held down are released on the host.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Ctrl+Alt+F` | Toggle full screen |
| `Ctrl+Alt+U` | Toggle the mini window (double-clicking its title bar also returns to the normal window) |
| `Pause` | Pause / resume sending input (works even when the remote app has focus) |

### Quality presets

| Preset | FPS | JPEG quality | Scale |
|---|---|---|---|
| Best quality | 30 | 95 | 100% |
| High quality (default) | 30 | 88 | 100% |
| Balanced | 40 | 65 | 100% |
| Speed first | 60 | 55 | 75% |

Screens larger than 1920 px on the long edge are scaled down automatically (can be turned off in Settings).

With H.264 on, the frame rate is up to 60 fps regardless of the preset, and the preset sets the video bitrate: Best quality 20 Mbps, High quality 12 Mbps, Balanced 8 Mbps, Speed first 5 Mbps.

## Data & Settings

| Data | Location |
|---|---|
| Settings (port, quality, security, encrypted fixed password) | `%AppData%\RemoteControl\settings.json` |
| Recent connections (address and alias only) | `%AppData%\RemoteControl\recents.json` |
| Files received on the host | `Desktop\RemoteControl 받은 파일` |

## Limitations

- One viewer at a time. A second viewer times out after 10 seconds while a session is active.
- One monitor is shown at a time; pick it in the toolbar.
- Files go from the viewer to the host only, and folders cannot be sent.
- After **Lock remote PC**, the lock screen cannot be controlled remotely, so someone has to unlock that PC in person.
- Remote sound is turned off when you connect to the same PC, because the host would capture the sound the viewer plays.
- Ctrl+Alt+Del and the UAC prompt on the secure desktop cannot be captured or controlled; this is a Windows restriction.
- The host's identity is not verified with a certificate, so an attacker who can sit in the middle of the connection can try password guesses offline. Use it on a trusted LAN or VPN, and prefer longer passwords.
- Windows Firewall asks to allow the host the first time it starts listening.
- Version 1.3 changed the protocol and cannot connect to 1.2 or earlier.
- The installer is signed with a self-signed certificate, so Windows SmartScreen may still show a warning.

## Build from Source

Requires the .NET 8 SDK.

### Build

```powershell
dotnet build RemoteControl.csproj
```

### Test

```powershell
dotnet test Tests/RemoteControl.Tests.csproj
```

The loopback handshake test captures the screen, so run it in a desktop session.

### Release

```powershell
powershell -ExecutionPolicy Bypass -File scripts\Build-Installer.ps1
```

The script publishes the app (self-contained, without PDB files) to `artifacts\publish`, signs `RemoteControl.exe` with the `CN=Manggdy` certificate, and builds `artifacts\installer\RemoteControl-Setup-<version>.exe` with [Inno Setup 6](https://jrsoftware.org/isinfo.php) and the portable zip next to it. The version comes from `<Version>` in `RemoteControl.csproj`. Pass `-NoSign` to build without a certificate.

## Project Layout

| Path | Contents |
|---|---|
| `Program.cs` | Entry point; `--host` starts the host window directly (used for the elevated relaunch) |
| `Forms/MainForm.cs` | Start window and update check |
| `Forms/HostForm.cs` | Host window |
| `Forms/ClientForm.cs` | Viewer window |
| `Forms/SettingsForm.cs` | Settings dialog |
| `Forms/Theme.cs` | Dark theme colors, fonts and custom controls |
| `Core/HostServer.cs` | Host: handshake, screen streaming, input |
| `Core/RemoteClient.cs` | Viewer connection |
| `Core/SessionCrypto.cs` | Key exchange, key derivation and AES-GCM |
| `Core/Protocol.cs` | Packet types and framing |
| `Core/ScreenCapture.cs` | Screen capture and scaling |
| `Core/FrameEncoder.cs`, `Core/FrameCanvas.cs` | Changed-tile encoding on the host and compositing on the viewer |
| `Core/InputSimulator.cs` | Mouse and keyboard input on the host |
| `Core/Monitors.cs` | Monitor list and physical-pixel coordinates |
| `Core/FileReceiver.cs` | Saving received files on the host |
| `Core/Audio.cs` | Host sound capture and viewer playback |
| `Core/DxgiCapture.cs` | GPU screen capture (DXGI Desktop Duplication) |
| `Core/VideoCodec.cs` | H.264 encoder and decoder (Media Foundation) and NV12 color conversion |
| `Core/AppSettings.cs`, `Core/RecentConnections.cs` | Settings and recent connections |
| `Core/GitHubUpdater.cs` | GitHub release update check |
| `Tests/` | Tests |
| `Assets/` | App icon and screenshot |
| `installer/RemoteControl.iss` | Inno Setup installer script |
| `installer/sign.ps1` | Code signing |
| `scripts/Build-Installer.ps1` | Release build and installer packaging |

## Libraries

- [NAudio](https://github.com/naudio/NAudio): sound capture and playback
- [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows): Direct3D 11, DXGI and Media Foundation bindings
- [Inno Setup](https://jrsoftware.org/isinfo.php): installer
- [xUnit](https://xunit.net/): tests
