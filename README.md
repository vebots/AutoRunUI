# AndroidUDP (AutoRun)

[日本語版はこちら / Japanese version](./readme-ja.md)

A .NET MAUI tablet application (app name: **AutoRun**) for remotely monitoring and operating an autonomous vehicle (robot) over **UDP**. It communicates with a control PC on the vehicle: it sends operation commands and receives telemetry (position, attitude, battery, error status, etc.) which is displayed in real time.

## Requirements

- .NET 8 SDK with the MAUI workload (`dotnet workload install maui`)
- Visual Studio 2022 (recommended) with the ".NET Multi-platform App UI development" workload
- Target platforms: Android (primary), iOS, Mac Catalyst, Windows
- The tablet and the control PC must be on the same network (Wi-Fi)

## Build & Run

Open `AndroidUDP.sln` in Visual Studio, select the Android target and deploy to a device, or use the CLI:

```bash
dotnet build AndroidUDP/AndroidUDP.csproj -f net8.0-android
```

A release build is signed with the bundled keystore (see `AndroidUDP.csproj`).

## Network / Protocol Overview

| Item | Value |
|---|---|
| Receive port (app listens) | UDP `50070` |
| Send port (control PC listens) | UDP `50071` |
| Default server IP | `192.168.43.103` (changeable in the Settings tab) |
| Payload | UTF-8 text, comma-separated values |

The server IP is persisted with MAUI `Preferences`, so it survives app restarts.

### Messages received from the control PC

**1. Telemetry (13 comma-separated fields)**

| Index | Content | Notes |
|---|---|---|
| 0 | Count | Message counter |
| 1 | NaviStatus | Red background if it contains `ERRORSTOP`, green otherwise |
| 2 | ErrorStatus code | Integer, see the error code table below |
| 3 | Lat | Latitude |
| 4 | Lon | Longitude |
| 5 | RTK status | GNSS fix quality, see below |
| 6 | Yaw | Attitude angle |
| 7 | Pitch | Attitude angle |
| 8 | Roll | Attitude angle |
| 9 | SOC | Battery state of charge (%) |
| 10 | Mode | `1` = Auto, otherwise Manual |
| 11 | StartSwitch | `1` = pressed (navigation started) |
| 12 | LiDAR status | See below |

**2. Mower status (7 fields, first field contains `!`)**

| Index | Content |
|---|---|
| 1 | MG1 |
| 2–6 | Mower1 … Mower5 |

**3. Map info (first field contains `$`)**

| Index | Content | Example |
|---|---|---|
| 0 | Map (plan) file name | `field1.pln` |
| 1 | Waypoint sequence, `-` separated | `1-10-20-0` |
| 2 | Value to highlight (current position in the sequence) | `0` |

### Commands sent to the control PC

| Command string | Trigger | Meaning |
|---|---|---|
| `Auto` | "Auto mode" button | Switch to autonomous mode and start CAN communication (followed by a `Speed,<v>` message after 1 s) |
| `Manual` | "Manual mode" button | Switch to manual mode and end CAN communication |
| `StartSwitch` | "Start switch" button | Start navigation (autonomous driving) |
| `go` / `stop` | Go / Stop buttons | Resume / stop the vehicle |
| `Speed,<value>` | Send button | Set target speed in km/h (1.0–4.0, step 0.1) |
| `ImpOn` / `ImpOff` / `ImpAuto` | Implement buttons | Implement (work machine) on / off / automatic |
| `LiDARon` / `LiDARoff` | LiDAR toggle button | Enable / disable LiDAR obstacle detection |
| `Spray,11` / `Spray,10` | "Force spray" toggle | Forced spraying on / back to normal |
| `Spray,0` / `Spray,1` / `Spray,2` / `Spray,3` | Nozzle buttons | Nozzle selection: ALL / L&R / L / R |
| `Map,1` … `Map,6` | Route 1–6 buttons | Load registered route (plan) 1–6 |
| `Map,0` | "Unload" button | Unload / reset the selected route |
| `Shutdown` | "Shutdown" button (with confirmation dialog) | Shut down the control PC |

## Screens and What They Show

The app has three tabs: **Control**, **Map**, and **Settings**. The UI language can be switched between Japanese and English in the Settings tab; the labels below use the English UI texts.

### Basic operation flow (starting autonomous driving)

1. On the **Map tab**, select a **registered route (Route 1–6)**
2. On the **Control tab**, press **Auto mode** — **CAN communication with the vehicle starts**
3. Press **Start switch** — **navigation (autonomous driving) starts** and the vehicle begins to move

Notes:

- After the start switch, press **Stop** to stop the vehicle and **Go** to resume driving
- The speed can be set in the range of **1–4 km/h** (adjust Target speed and press **Send**)
- Pressing **Manual mode** **ends the CAN communication**
- The **comm status** at the top of the screen shows the communication with the autonomous-driving PC; **OK** means communication is established

### Control tab (Tab1)

Main operation screen.

- **Comm status with control PC**: shows the communication status with the autonomous-driving PC; `OK` (green dot) means communication is established. If nothing is received for more than 3 seconds (checked every 2 s), it turns red (`NG`), a spinner appears, and the app automatically re-creates the UDP sockets and reconnects.
- **Manual mode / Auto mode / Start switch**: Auto mode starts CAN communication, and the Start switch starts navigation (autonomous driving). Manual mode ends the CAN communication. Button enabled/disabled states follow the current mode reported by the vehicle (e.g. "Start switch" is only enabled in Auto mode before the switch has been pressed).
- **Target speed**: target speed in km/h, adjusted with `－`/`＋` (range 1.0–4.0, step 0.1). The value turns orange until it is transmitted with **Send**.
- **Go / Stop**: after the start switch, **Stop** stops the vehicle and **Go** resumes driving. `Stop` is also sent automatically when the LiDAR reports *Danger*.
- **Implement ON / OFF / AUTO**: implement control (enabled only in Auto mode).
- **SOC**: battery level. Background color: green (≥50 %), yellow-green (30–49 %), red (<30 %).
- **NaviStatus**: navigation state string from the vehicle. Red if it contains `ERRORSTOP`.
- **ErrorStatus**: human-readable message decoded from the error code (see table below).
- **RtkStatus**: GNSS positioning quality:
  - `4` — High-precision GNSS (RTK Fix) — green
  - `5` — Almost high-precision (RTK Float) — yellow-green
  - `1`, `2` — Preparing high-precision GNSS — red
- **Count / Lat / Lon / Mode**: telemetry counter, latitude, longitude, current mode (Auto/Manual).
- **Yaw / Pitch / Roll**: vehicle attitude.
- **Switch**: start switch state — `Navigating` (navigation started), `Press` (waiting for press), `Yet` (manual mode).
- **MG1, Mower1–Mower5**: mower unit statuses.
- **LiDAR** label and **LiDARon/off** button:
  - `Safe` (green), `Warning` (yellow-green), `Danger` (red — an automatic `stop` is sent), `Shutdown` (red), `Not working` (red)
- **Force spray / Nozzle ALL / LR / L / R**: sprayer control. The active selection is highlighted in green.

#### ErrorStatus codes

| Code | Displayed message (English UI) | Color |
|---|---|---|
| 0 | Driving normally | Green |
| 1 | Waiting for operation | Yellow-green |
| 2 | Obstacle detected by LiDAR | Yellow-green |
| 3 | Obstacle detected by camera | Yellow-green |
| 4 | Command operation | Green |
| 5 | GNSS is not fixed. | Yellow-green |
| -1 | GNSS connection or signal failure. | Red |
| -2 | Unexpected reverse motion. | Red |
| -3 | Lateral error is too big. | Red |
| -4 | The map is invalid. | Red |
| -5 | IMU is not updating. | Red |
| -6 | Facing the wrong way. Please turn the vehicle around. | Red |
| -7 | Off the planned route of the map. | Red |
| -8 | IMU bias is too big. Unplug and re-plug the IMU USB to re-initialize. | Red |
| -9 | Too much slip. Please move the vehicle. | Red |
| -10 | Battery level too low | Red |
| -11 | GNSS overspeed | Red |
| -12 | Encoder overspeed | Red |
| -13 | Torque too weak, not rotating | Red |
| -14 | Steering node is not connected | Red |
| other | Undefined error | Red |
| parse failure | Parse error | Red |

The Japanese messages for each code are listed in [readme-ja.md](./readme-ja.md).

### Map tab (Tab2)

Route (plan) selection screen.

- **Route 1–6**: sends `Map,1` … `Map,6` to load the corresponding registered route on the control PC. After selecting, all route buttons are disabled and the chosen one is highlighted; press **Unload** (`Map,0`) to unload and re-enable selection.
- **Shutdown**: shuts down the control PC after a confirmation dialog (disabled while a route is loaded).
- **Map name / map info labels**: when the control PC sends map info (a `$`-prefixed message), the plan file name and the waypoint sequence (e.g. `1-10-20-0`) are shown. The waypoint matching the current position is highlighted in green.

### Settings tab (NewPage1)

- **UDP Server IP**: IP address of the control PC. Enter the address and press **Save**. The value is stored persistently and used for all outgoing commands. The current setting is shown below the entry field.
- **Language (言語 / Language)**: display language of the app (`日本語` / `English`). The choice is applied immediately to all tabs (button captions, status messages, error messages, dialogs) and persisted across app restarts. The default is Japanese.

## Project Structure

```
AndroidUDP.sln
AndroidUDP/
├── MainPage.xaml(.cs)      # Shell with the 3 tabs (Control / Map / Settings)
├── L10n.cs                 # Japanese/English string resources + language switching
├── Pages/
│   ├── Tab1Page.xaml(.cs)  # Control tab + UdpService (singleton UDP send/receive)
│   ├── Tab2Page.xaml(.cs)  # Map tab (route selection, map info display)
│   └── NewPage1.xaml(.cs)  # Settings tab (server IP, language)
├── MauiProgram.cs
└── Platforms/              # Platform-specific bootstrapping
```

`UdpService` (defined in `Tab1Page.xaml.cs`) is a singleton that owns both UDP sockets, persists the server IP, raises a `MapInfoChanged` event for `$`-prefixed messages, and supports reconnection when the link is lost.

`L10n` is a static localization helper: every user-visible string is looked up by key (`L10n.T("...")`), the selected language is stored in `Preferences` (`AppLanguage`), and a `LanguageChanged` event tells each page to re-apply its texts.
