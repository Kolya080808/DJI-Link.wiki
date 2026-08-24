DJI Link is distributed as native packages for Windows, macOS and Linux. Raspberry Pi uses a separate installer.

## PC application

Open the latest release:

https://github.com/Kolya080808/DJI-Link/releases/latest

Available release targets include:

| Platform | Package |
| --- | --- |
| Windows x64 | `.msi` or portable `.zip` |
| Windows x86 | `.msi` or portable `.zip` |
| Windows arm64 | `.msi` or portable `.zip` |
| macOS Apple Silicon | `.dmg` or `.tar.gz` |
| macOS Intel | `.dmg` or `.tar.gz` |
| Linux x86_64 | `.deb`, `.rpm` or `.tar.gz` |
| Linux arm64 | `.deb`, `.rpm` or `.tar.gz` |

Release packages include an architecture-matching `ffmpeg` runtime for live video. A local developer build may use `ffmpeg` from `PATH`.

## Windows

Install the MSI matching the machine architecture.

For a portable setup, extract the ZIP and launch `dji-link`.

## macOS

Open the DMG and copy the application to the usual Applications location.

Use the Intel package on x86_64 Macs and the Apple Silicon package on arm64 Macs.

## Linux

Debian/Ubuntu:

```bash
sudo apt install ./dji-link-linux-x86_64.deb
```

Fedora/RHEL/openSUSE:

```bash
sudo rpm -i ./dji-link-linux-x86_64.rpm
```

The exact package name depends on the release architecture.

## Raspberry Pi

The Pi has a separate installer:

```bash
curl -fsSL https://github.com/Kolya080808/DJI-Link/releases/latest/download/install-pi.sh | sudo bash
```

The installer sets up the USB gadget bridge, Pi management service, access point service and update timer.

See [Raspberry Pi](Raspberry-Pi) for the complete Pi procedure and recovery instructions.

## Building from source

Use:

```bash
cmake -S . -B build
cmake --build build
```

For more detail see [Development](Development).

## Simulation

Before connecting real hardware, the application can be launched without hardware:

```bash
dji-link --sim
```

This is the preferred first test for a new PC installation.
