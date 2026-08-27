Reverse engineering is an ongoing process. This page is intended to prevent the Wiki from presenting unfinished research as established fact.

## Confirmed areas

The project has strong evidence and implementation coverage for:

- DUML frame encoding/decoding;
- core CRC handling;
- WM160 telemetry decoding;
- core flight-control commands;
- virtual-stick control paths;
- camera control;
- gimbal control;
- selected flight-controller parameters;
- Raspberry Pi transport and discovery;
- HEVC live video path.

## Well understood, but evolving

These areas have significant implementation and research material but may still have firmware- or state-dependent behavior:

- home-point details;
- flight-mode configuration;
- no-GPS / flight gating behavior;
- parameter coverage;
- capability discovery.

## Experimental / incomplete

The following should be treated as research rather than stable application features:

- undocumented factory operations;
- diagnostics and fault-injection commands;
- firmware-bank/upgrade internals;
- commands without a stable hardware test;
- reverse-engineered subsystems not used by DJI Link.
- media listing, thumbnail/original transfer, and delete: transport and candidate families are known, but
  the WM160 protocol remains largely unknown and lacks a successful official-app wire capture;

## How to interpret repository documents

A document name may contain a date or an older hypothesis.

When reading the reverse-engineering directory:

1. prefer documents explicitly marked **authoritative** or **latest**;
2. check whether the note says **hardware-verified**;
3. check the implementation file referenced by the document;
4. treat older notes as historical context.

## Research roadmap

The long-term reverse-engineering direction includes:

```text
protocol coverage
      ↓
state-machine coverage
      ↓
capability discovery
      ↓
stable cross-version abstractions
      ↓
native implementation
```

The goal is not maximum command count. The goal is a reliable, understandable implementation of the subset that is useful to DJI Link.
