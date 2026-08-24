This section explains what DJI Link has learned about the DJI Fly application, the WM160 aircraft and the communication layers used by the project.

The goal is not to reproduce DJI Fly. The goal is to understand the parts of the stack needed to communicate with hardware, decode telemetry, control supported functions, and document the protocol accurately.

> ⚠️ **Safety and scope**
>
> Reverse-engineering notes in this Wiki are intended for hardware that you own or are authorized to research. Flight-control experiments should be performed with the aircraft secured and with an understanding of the risks.

## Research target

The primary target is the **DJI Mavic Mini 1 / WM160**.

During analysis, the project used several evidence sources:

- public DJI Mobile SDK material;
- decompiled DJI Fly application code;
- native libraries such as `libsdk_jni.so`;
- captured protocol traffic;
- firmware and application strings;
- live hardware tests;
- correlation between high-level MSDK operations and low-level DUML frames.

The important distinction is between **static evidence** and **hardware-verified behavior**. A protocol field found in an SDK or smali class is not automatically considered correct until the behavior is confirmed against the target hardware.

## What is actually under the hood?

At a simplified level:

```text
DJI Fly / MSDK concepts
        │
        ▼
   KeyValue / DUML
        │
        ▼
  transport / composite
        │
        ├── video payloads
        └── control + telemetry
                │
                ▼
         Remote Controller
                │
             DJI link
                │
                ▼
             WM160 FC
```

DJI Link does not need to reproduce the entire DJI application. It implements the subset of protocol behavior required by the desktop client.

## Research areas

### Protocol

The project reverse-engineered DUML frame structure, command sets, checksums, addressing, and selected encrypted/configuration paths.

See:

- [Protocol Overview](Protocol-Overview)
- [DUML research in the repository](https://github.com/Kolya080808/DJI-Link/tree/main/dji_link_beta/reverse_docs)

### Flight control

Flight control required understanding several independent concepts:

- command authority;
- flight-state gates;
- virtual-stick input;
- takeoff/landing/RTH commands;
- control modes;
- flight-controller parameters.

See:

- [Flight Control](Flight-Control)
- [Flight Parameters](Flight-Parameters)

### Telemetry

Telemetry is decoded from push data into a stable application-level state model.

See:

- [Telemetry](Telemetry)
- `dji_link_beta/reverse_docs/TELEMETRY_TRUTH.md`

### Camera and media

Camera control and media access use separate command paths and state transitions.

See:

- [Camera and Media](Camera-and-Media)
- `dji_link_beta/reverse_docs/MEDIA_*.md`

## Evidence levels

The repository uses several practical levels of confidence:

| Level | Meaning |
| --- | --- |
| **Static** | Found in an SDK, APK, native library or data table. |
| **Correlated** | Matches multiple independent sources. |
| **Captured** | Observed in real traffic from the target application/device. |
| **Hardware-verified** | Sent/received and confirmed on WM160 hardware. |
| **Application-verified** | Used successfully by DJI Link itself. |

When documents disagree, prefer the most recent hardware-verified result and keep the older result as historical context.

## Why the notes are kept in the repository

The reverse-engineering corpus is intentionally larger than the Wiki.

The repository contains raw tables, command maps, reconstructed DEX material, research notes and historical experiments under:

```text
dji_link_beta/reverse_docs/
```

The Wiki provides the readable explanation. The repository remains the source of record for raw technical material.

## Start here

Recommended reading order:

1. [Protocol Overview](Protocol-Overview)
2. [Flight Control](Flight-Control)
3. [Telemetry](Telemetry)
4. [Camera and Media](Camera-and-Media)
5. [Flight Parameters](Flight-Parameters)
6. [Reverse Engineering Methodology](Reverse-Engineering-Methodology)
7. [Research Status](Reverse-Engineering-Status)
