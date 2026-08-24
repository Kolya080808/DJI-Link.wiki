This page describes the normal flight workflow and the controls exposed by DJI Link.

> ⚠️ **Flight warning**
>
> This software is unofficial. Flight-control failures can result in a crash, flyaway or injury. Test new builds without propellers first, then in a controlled area, and keep the official remote available.

## Before flight

Make sure:

- the aircraft and remote controller are connected;
- telemetry is stable;
- the correct aircraft is shown;
- the flight area is legal and clear;
- battery levels are sufficient;
- you understand what the current flight mode and limits mean.

The Mini 1 has no obstacle sensors, so automated or computer-controlled flight is inherently blind.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Look / yaw and gimbal tilt |
| `W A S D` | Horizontal movement |
| `Space` / `Shift` | Up / down |
| `Enter` | Arm / disarm |
| `T` | Takeoff |
| `L` | Land |
| `H` | Return-to-home |
| `P` | Photo |
| `R` | Start/stop recording |
| `K` | Request a video keyframe |
| `Esc` | Settings |
| `F1` | Help overlay |
| `F3` | HUD on/off |
| `F11` | Fullscreen |
| `Tab` | DUML console |

## Recommended test order

Use this progression:

```text
Simulation
   ↓
PC ↔ Pi connectivity
   ↓
Telemetry
   ↓
Camera / gimbal
   ↓
Ground test with props removed
   ↓
Controlled flight test
```

Do not use flight as a connectivity test.

## Flight modes

The project supports the documented Cine, Normal and Sport modes.

Mode-specific limits come from the aircraft's flight-controller configuration. See [Flight Parameters](Flight-Parameters).

## Virtual stick

Flight movement is implemented through the aircraft's virtual-stick/control path.

The current reverse-engineering notes document the WM160 joystick implementation and its authority-handling sequence. The native C++ implementation uses the verified protocol path described in the source documentation.

See [Flight Control](Flight-Control).

## Takeoff, landing and RTH

The application exposes high-level operations for:

- takeoff;
- landing;
- return-to-home.

Before trusting these operations in the air, test them with the aircraft secured and verify that telemetry and control authority behave as expected.

## Settings

The settings panel includes supported flight-controller settings such as:

- maximum altitude;
- maximum distance;
- RTH altitude;
- home-point actions.

The C++ application deliberately does not expose every experimental or factory-level parameter.

## Control handoff

The project can acquire control authority for computer flight and later return it to the remote controller.

Always keep the remote controller ready for manual intervention.

## When motors refuse to start

The application includes diagnostic decoding and can show plain-language reasons from the aircraft's diagnostic tables.

Start with:

1. check telemetry;
2. check the displayed diagnostic reason;
3. verify the aircraft's normal safety state;
4. stop and investigate before changing low-level parameters.

Do not treat a missing precondition as a reason to bypass a safety mechanism.
