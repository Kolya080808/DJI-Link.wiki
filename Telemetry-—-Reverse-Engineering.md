Telemetry is the process of turning raw push frames into a stable aircraft state.

## Pipeline

```text
DUML push frame
      ↓
telemetry decoder
      ↓
typed fields
      ↓
OsdState
      ↓
HUD / application logic
```

The implementation lives in:

```text
dji_link_beta/telemetry.py
src/core/telemetry.cpp
```

## What is decoded?

Depending on the available push stream, DJI Link can expose information such as:

- aircraft position;
- altitude;
- speed;
- battery state;
- satellite/GPS information;
- flight state;
- home-point state;
- warnings and diagnostic information;
- camera state.

The exact list depends on firmware and available pushes.

## Why offsets need verification

Telemetry packets are often positional binary structures.

A guessed layout can look correct until a field changes at the edge of its range.

For example, a value can appear to be:

```text
u16
```

while actually being:

```text
scaled int16
```

or a field can be interpreted correctly only for one firmware revision.

For this reason the project keeps:

```text
TELEMETRY_TABLE.txt
TELEMETRY_TRUTH.md
```

as explicit research artifacts.

## Validation strategy

A useful validation sequence is:

```text
hover / stationary
      ↓
change one physical variable
      ↓
observe raw packet
      ↓
identify changed bytes
      ↓
map field
      ↓
repeat over a range
```

Useful variables include:

- movement;
- altitude;
- yaw;
- battery;
- GPS/satellite state;
- flight mode.

## Application state

The decoder should keep wire-format details out of the UI.

The preferred architecture is:

```text
wire bytes
   ↓
decoder
   ↓
typed state
   ↓
UI / control logic
```

This makes protocol changes much easier to isolate.

## Diagnostics

DJI Link also maintains local diagnostic-code mappings.

The repository contains:

```text
dji_link_beta/diag_codes.py
dji_link_beta/diag_codes_full.py
```

These translate numeric fault information into readable text where known.
