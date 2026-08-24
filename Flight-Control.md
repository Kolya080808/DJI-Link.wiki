DJI Link exposes high-level flight operations while the low-level implementation communicates through the WM160's DUML flight-controller paths.

## High-level API

The core drone API provides operations such as:

- takeoff;
- landing;
- return-to-home;
- control-authority handling;
- virtual-stick movement;
- gimbal control;
- camera control;
- supported flight limits.

The main implementation is:

```text
src/core/drone.cpp
```

The historical Python implementation is:

```text
dji_link_beta/drone.py
```

## Virtual stick

The reverse-engineering work identified and verified the native WM160 joystick path.

The project also contains an older special-TLV virtual-stick implementation kept for reference.

The native research page to read first is:

```text
dji_link_beta/reverse_docs/VIRTUAL_STICK_RESEARCH_2026.md
```

Related historical notes:

```text
VIRTUAL_STICK_NATIVE.md
MSDK_FLIGHT_UNLOCK.md
FLIGHT_GATING.md
TAKEOFF_UNLOCK.md
```

## Control authority

The aircraft and remote controller have a concept of control authority.

DJI Link acquires authority for computer control and should release it when the control session ends.

The application keeps the remote controller available as a manual fallback.

## Flight modes

The documented modes are:

- Cine;
- Normal;
- Sport.

Mode handling and speed-related configuration are documented in:

```text
FLIGHT_MODE_SPEED_RESEARCH_2026.md
```

## Flight gates

Successful flight is not the same thing as sending a stick packet.

The aircraft can require:

- valid login/session state;
- proper control authority;
- calibration/preflight state;
- appropriate flight mode;
- home-point state;
- acceptable limits;
- required controller/flight parameters.

See:

```text
FLIGHT_GATING.md
TAKEOFF_UNLOCK.md
```

## Safety

The Wiki deliberately describes the supported workflow rather than publishing a recipe for bypassing aircraft safety systems.

Low-level factory, diagnostic and fault-injection commands are kept in the reverse-engineering material and should not be treated as normal user features.
