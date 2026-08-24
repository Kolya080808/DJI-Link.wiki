Telemetry is the aircraft state stream decoded by DJI Link.

## What the application displays

The current UI can show information including:

- attitude;
- altitude;
- speed;
- battery state;
- flight mode;
- home-point state;
- GPS/satellite information where available;
- diagnostic reasons for flight restrictions.

## Implementation

The native decoder lives in:

```text
src/core/telemetry.cpp
```

The historical Python decoder lives in:

```text
dji_link_beta/telemetry.py
```

## Reverse-engineering references

The main documents are:

```text
TELEMETRY_TRUTH.md
TELEMETRY_TABLE.txt
ERROR_CODES.md
OSD_TELEMETRY_RESEARCH_2026.md
```

`TELEMETRY_TRUTH.md` is the preferred human-readable description of the verified offsets and decoding.

## Telemetry path

```text
Aircraft
   ↓
DUML / composite stream
   ↓
transport
   ↓
telemetry decoder
   ↓
OsdState / application state
   ↓
HUD + diagnostics
```

The exact lower-level transport can vary, but the application should see a decoded state structure rather than raw bytes.

## Diagnostics

The project includes a large diagnostic code table and maps codes to readable text.

This is especially useful when the aircraft refuses a command or does not enter the expected flight state.

The source tables are kept in the repository instead of being duplicated into the Wiki.

## Debugging telemetry

When telemetry stops updating, investigate in this order:

```text
network
  ↓
Pi bridge
  ↓
composite packets
  ↓
DUML frames
  ↓
telemetry decoder
  ↓
HUD state
```

This avoids confusing a transport failure with a decoding bug.
