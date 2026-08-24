DJI Link communicates with DJI components using DUML-family frames.

The project does not treat DUML as a single universal packet. Different command sets and transports carry different application semantics.

## Conceptual frame

At a high level, a frame contains:

```text
┌──────────┬──────────┬──────────────┬──────────┐
│ length   │ header   │ payload      │ checksum │
└──────────┴──────────┴──────────────┴──────────┘
```

The exact bit layout depends on the DUML variant and flags.

The implementation is in:

```text
dji_link_beta/duml.py
src/core/duml.cpp
```

## Command addressing

A DUML operation is commonly described by:

```text
command set
command id
sender
receiver
payload
```

A useful mental model is:

```text
0x03 / 0x2A
 │      │
 │      └── command id
 └───────── command set
```

The repository contains command maps for the sets discovered during research.

## Checksums

DJI Link implements the DUML checksum mechanisms used by the target traffic.

The code should be treated as the authoritative implementation rather than hand-copying checksum examples into new code.

See:

```text
src/core/crc.cpp
dji_link_beta/duml.py
```

## Command families

The research identified commands across multiple functional domains:

| Area | Examples |
| --- | --- |
| General | activation, files, upgrades |
| Special | virtual input and low-level helpers |
| Camera | camera state and media |
| Flight controller | flight commands and parameters |
| Gimbal | angles and speed |
| Remote controller | RC-side state/control |
| Wi-Fi / link | networking and radio configuration |
| Battery | battery state |
| Health / diagnostics | diagnostics and fault reporting |
| SDK / authority | control ownership |

Not every discovered command is implemented or safe to use.

## Transport is separate from protocol

A common mistake is to think:

```text
DUML = transport
```

It is better to think:

```text
application feature
      ↓
DUML message
      ↓
transport
      ↓
physical/link layer
```

The same logical feature can have different transport behavior depending on the path through the remote controller or Pi.

## Composite transport

The Pi path can carry a composite stream containing multiple logical unit types.

DJI Link separates:

```text
composite stream
      ├── DUML/control
      └── video
```

See:

```text
src/core/composite.cpp
dji_link_beta/composite.py
```

## Logging and capture

For protocol debugging, preserve complete frame captures.

Useful things to record:

```text
timestamp
direction
sender
receiver
command set
command id
payload
transport
aircraft state
```

This is much more valuable than logging only the decoded high-level event.

## Further reading

- [Reverse Engineering](Reverse-Engineering)
- [Flight Control](Flight-Control)
- [Telemetry](Telemetry)
- [Camera and Media](Camera-and-Media)
