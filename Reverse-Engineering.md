DJI Link implements the WM160 protocol based on independent reverse engineering of DJI Fly, DJI's SDK materials, captured frames and hardware tests.

The detailed research remains in the repository:

```text
dji_link_beta/reverse_docs/
```

## Where to start

The best entry points are:

- `MASTER_REPORT.md` — consolidated overview;
- `APP_MAP_INDEX.md` — map of DJI Fly subsystems;
- `FLIGHT_GATING.md` — flight preconditions;
- `DUML_COMMANDS_FULL.md` — verified command layouts;
- `ERROR_CODES.md` — diagnostic text;
- `TELEMETRY_TRUTH.md` — verified telemetry decoding.

## What is authoritative?

The reverse-engineering directory contains both historical experiments and later corrections.

Where documents disagree, prefer the documents explicitly marked as later, hardware-verified or authoritative.

Examples include newer research around:

- virtual stick;
- home point;
- RTH altitude;
- recording/photo sequencing;
- WM160 media transport.

Do not copy an old protocol hypothesis into new code without checking its status.

## Main research areas

### Protocol

DUML framing, CRCs, encryption modes and transport are documented in:

- `DUML_COMMANDS_FULL.md`
- `DUML_ENCRYPTION.md`
- `PARAM_WIRE.md`
- `KEYVALUE_DUML_TRANSPORT.md`

See [Protocol Overview](Protocol-Overview).

### Flight control

The reverse-engineering notes cover flight authority, virtual stick, takeoff gates, modes and limits.

See [Flight Control](Flight-Control).

### Telemetry

The OSD stream and verified offsets are documented in:

- `TELEMETRY_TRUTH.md`
- `TELEMETRY_TABLE.txt`
- `ERROR_CODES.md`

See [Telemetry](Telemetry).

### Camera and media

The repository contains several generations of media research. The later WM160 findings supersede earlier transport guesses.

See [Camera and Media](Camera-and-Media).

### Parameters

Flight-controller parameters use hashed parameter names.

See [Flight Parameters](Flight-Parameters).

## Research discipline

The repository is a reverse-engineering project, so findings can change.

When adding a new result, record:

1. where the information came from;
2. whether it was observed in app code, SDK code, captured frames or hardware;
3. the exact aircraft/firmware context when known;
4. whether the result is verified or still experimental;
5. which older document it supersedes.

This makes the documentation much easier to trust later.
