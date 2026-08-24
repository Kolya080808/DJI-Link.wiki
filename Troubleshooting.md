The easiest way to diagnose DJI Link is to find the first broken layer.

```text
PC app
  ↓
Wi-Fi
  ↓
Pi :9911 / :9910
  ↓
USB / AOA
  ↓
Remote controller
  ↓
Drone
```

## Pi is not discovered

Check the Pi first:

```bash
systemctl status dji-netctl
systemctl status dji-bridge
```

The management endpoint is `9911`. Discovery should not depend on the bridge's USB/UDC state.

If the Pi is using its own access point, check:

```bash
systemctl status dji-ap
iw dev
```

## Pi access point is missing

Check:

```bash
journalctl -u dji-ap -n 50 --no-pager
iw dev
```

The access point setup uses `hostapd` and `dnsmasq`.

The Pi Zero 2 W also has a single-radio limitation, so AP + upstream Wi-Fi can be unreliable.

## Windows asks for a WPS PIN

The current Pi AP setup disables WPS.

Check the hostapd configuration:

```bash
grep -E 'wps_state|wpa|channel' /run/dji-ap/hostapd.conf
```

`wps_state=0` is expected.

## Pi has Wi-Fi but no internet

Internet access is not required for the basic PC ↔ Pi ↔ remote path.

When uplink is needed, inspect:

```bash
journalctl -u dji-ap
journalctl -u dji-netctl
```

Also verify the uplink interface and channel.

## Bridge is not accepting the flight connection

Check:

```bash
systemctl status dji-bridge
journalctl -u dji-bridge -n 100 --no-pager
```

The bridge should open TCP `9910` early and retry USB AOA/UDC initialization in the background.

## No telemetry

First determine whether the problem is transport or decoding.

Check:

```text
Does the PC discover the Pi?
        ↓
Can the PC reach :9910?
        ↓
Does the bridge see the USB accessory?
        ↓
Are composite packets arriving?
        ↓
Are DUML frames being decoded?
        ↓
Does telemetry update?
```

For protocol-level details see [Telemetry](Telemetry).

## No video

The WM160 liveview stream is HEVC/H.265.

Check that:

- ffmpeg is available in the development environment;
- the packaged build contains its bundled ffmpeg;
- the client has requested an I-frame/keyframe;
- the composite video units are arriving.

The Python reverse-engineering notes contain additional video details.

## Camera works but recording does not start

The camera can require a mode transition before accepting the recording start command.

The documented implementation waits for the mode change and retries the start operation.

See [Camera and Media](Camera-and-Media).

## Motors do not start

Do not immediately change low-level parameters.

First inspect the diagnostic reason shown by the application, then verify the aircraft's normal preflight state.

The repository contains a large diagnostic-code table under:

```text
dji_link_beta/reverse_docs/
```

## Network regression notes

The repository's detailed network history is documented in:

```text
docs/NETWORK_FIX.md
```

That document records known issues with discovery ports, Windows WPS behavior, NetworkManager AP mode and single-radio operation.

## Emergency recovery of the Pi

When the Pi is completely unreachable, use the recovery tooling under:

```text
dji_link_beta/pi/
```

The project includes `rescue.sh` for restoring a broken network setup.
