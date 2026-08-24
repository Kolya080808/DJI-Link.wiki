# DJI Link Wiki

DJI Link is an unofficial project for controlling and monitoring a DJI Mavic Mini 1 (WM160) from a computer.

The project contains:

* a native C++ desktop application;
* Raspberry Pi bridge software;
* telemetry and flight-control support;
* camera and gimbal control;
* a reverse-engineered DUML protocol implementation;
* extensive reverse-engineering documentation for DJI Fly and the WM160 platform.

> ⚠️ **Warning**
>
> This project can control a real aircraft. Use it only with hardware you own or are authorized to operate. Unofficial flight-control software can cause crashes, flyaways, damage or injury.

## Start here

* **[[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)** — install the software and make the first connection.
* **[[Architecture](https://chatgpt.com/c/Architecture)](Architecture)** — understand how the PC, Raspberry Pi, remote controller and drone communicate.
* **[[Installation](https://chatgpt.com/c/Installation)](Installation)** — platform-specific installation instructions.
* **[[How to Fly](https://chatgpt.com/c/How-to-Fly)](How-to-Fly)** — controls, flight workflow and safety notes.
* **[[Raspberry Pi](https://chatgpt.com/c/Raspberry-Pi)](Raspberry-Pi)** — setup and troubleshooting for the Pi bridge.
* **[[Development](https://chatgpt.com/c/Development)](Development)** — build the project and run tests locally.
* **[[CI/CD and Releases](https://chatgpt.com/c/CI-CD-and-Releases)](CI-CD-and-Releases)** — builds, release tags and packaged artifacts.
* **[[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)** — common problems and fixes.
* **[[Reverse Engineering](https://chatgpt.com/c/Reverse-Engineering)](Reverse-Engineering)** — protocol and platform research.

## Project structure

The current project is organized into three main areas:

```text
src/
├── core/       # protocol, telemetry, drone API, transports, networking
├── gui/        # desktop GUI
└── pi/         # Raspberry Pi services

dji_link_beta/
├── pc_client.py
├── drone.py
├── duml.py
├── telemetry.py
├── transport.py
├── pi/
└── reverse_docs/

docs/
├── CI_CD.md
└── NETWORK_FIX.md
```

## Documentation philosophy

The Wiki describes how the project works and how to use or develop it.

Detailed reverse-engineering notes, raw protocol tables and experimental research remain in the repository under `dji_link_beta/reverse_docs/`.

This keeps the Wiki easier to navigate while preserving the complete technical record in the source tree.

## Project status

DJI Link is an independent project and is not affiliated with, endorsed by or supported by DJI.

See the repository README for the current limitations, supported platforms and release downloads.

---

**Next:** [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)