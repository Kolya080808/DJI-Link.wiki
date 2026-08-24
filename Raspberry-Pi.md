The Raspberry Pi is the bridge between the PC and the DJI remote controller.

## Recommended hardware

The project documents a Raspberry Pi Zero 2 W as the reference platform.

Requirements:

- Raspberry Pi with USB OTG/peripheral support;
- Raspberry Pi OS 64-bit;
- a suitable data USB cable;
- separate Pi power.

## Install

From the Pi:

```bash
curl -fsSL https://github.com/Kolya080808/DJI-Link/releases/latest/download/install-pi.sh | sudo bash
```

The installer installs the Pi bundle and configures the required system services.

A reboot may be required on the first setup.

## Services

The Pi setup provides:

| Service | Port | Role |
| --- | --- | --- |
| `dji-ap` | — | Wi-Fi access point |
| `dji-netctl` | `9911` | discovery and Wi-Fi control |
| `dji-bridge` | `9910` | flight-data bridge |
| `dji-update.timer` | — | release update check |

Useful commands:

```bash
systemctl status dji-ap
systemctl status dji-netctl
systemctl status dji-bridge
```

## Logs

Bridge logs:

```bash
journalctl -u dji-bridge
```

File log:

```text
/var/log/dji-link/bridge.log
```

Network-management logs:

```bash
journalctl -u dji-netctl
```

## Wi-Fi access point

The current Pi setup uses `hostapd` + `dnsmasq` rather than relying exclusively on NetworkManager's shared AP mode.

The access point is designed to stay reachable even when the Pi has no upstream internet connection.

Typical verification:

```bash
iw dev
systemctl status dji-ap
journalctl -u dji-ap -n 40 --no-pager
```

## Discovery

The desktop client discovers the Pi through the management service on `9911`.

This is intentional: the bridge on `9910` is the flight-data path and may depend on the remote controller's USB/UDC state.

## Single-radio limitation

The Pi Zero 2 W has a single Wi-Fi radio. Running the local access point and an upstream Wi-Fi connection simultaneously can therefore be fragile.

For field use, the standalone Pi access point is the simplest configuration.

## Recovery

The repository contains recovery tooling under:

```text
dji_link_beta/pi/
```

In particular, `rescue.sh` is intended for cases where the Pi is no longer reachable over the network.

See the Pi README in the repository for the latest recovery procedure:

`dji_link_beta/pi/README.md`

## Source layout

Current native Pi services:

```text
src/pi/
├── bridge.cpp
├── aoa_device.cpp
├── raw_gadget.cpp
└── netctl.cpp
```

Historical Python implementation:

```text
dji_link_beta/pi/
```
