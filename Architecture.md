DJI Link separates the desktop application from the Raspberry Pi transport bridge.

## System overview

```text
┌──────────────────────────┐
│ PC                       │
│                          │
│ C++ application          │
│  ├─ GUI                  │
│  ├─ DUML                 │
│  ├─ telemetry            │
│  ├─ drone API            │
│  ├─ video/ffmpeg         │
│  └─ discovery            │
└────────────┬─────────────┘
             │ Wi-Fi / TCP
             ▼
┌──────────────────────────┐
│ Raspberry Pi             │
│                          │
│ dji-netctl :9911         │
│ dji-bridge :9910         │
│ AOA / UDC / USB          │
└────────────┬─────────────┘
             │ USB
             ▼
┌──────────────────────────┐
│ DJI Remote Controller    │
└────────────┬─────────────┘
             │ DJI radio
             ▼
┌──────────────────────────┐
│ Mavic Mini 1 (WM160)     │
└──────────────────────────┘
```

The Pi is deliberately kept simple: its main job is to make the remote controller's USB accessory path available to the PC.

## Native application

The main C++ source tree is:

```text
src/
├── core/
├── gui/
├── pi/
└── main.cpp
```

`src/core/` contains the display-independent logic:

- DUML framing and CRC;
- composite transport;
- telemetry decoding;
- flight and camera API;
- network discovery;
- transports;
- logging;
- updater;
- ffmpeg integration.

`src/gui/` contains the SDL2 desktop interface.

`src/pi/` contains the native Raspberry Pi daemons.

## The Python beta

`dji_link_beta/` is the older Python implementation and the historical reverse-engineering workspace.

It remains useful for:

- protocol experiments;
- standalone diagnostics;
- comparing C++ behavior with the original implementation;
- reading the reverse-engineering notes.

The current desktop application is the native C++ implementation.

## Transport layers

At a high level:

```text
USB / AOA
   ↓
Composite stream
   ↓
DUML frames + video units
   ↓
Core decoders
   ├── telemetry
   ├── control
   ├── camera/gimbal
   └── video
```

The composite layer separates the different payload types before higher-level processing.

## Why the Pi exists

A normal PC is a USB host. The DJI remote controller expects the phone side of the official connection to behave as a USB accessory.

The Raspberry Pi can operate in USB peripheral mode and present the expected accessory connection. The PC then communicates with the Pi over TCP instead of trying to emulate the USB accessory directly.

## Important ports

| Port | Service | Purpose |
| --- | --- | --- |
| `9911` | `dji-netctl` | discovery and Pi/network management |
| `9910` | `dji-bridge` | flight-data transport |

Discovery should use `9911`. The bridge port is the actual data path.

## Further reading

- [Protocol Overview](Protocol-Overview)
- [Telemetry](Telemetry)
- [Raspberry Pi](Raspberry-Pi)
