The WM160 flight controller exposes a large parameter set. DJI Link can read and write selected parameters through the DUML parameter protocol.

## Parameter hashing

Parameter names are converted to 32-bit hashes.

The project contains the implementation in:

```text
src/core/param_hash.cpp
dji_link_beta/param_hash.py
```

The algorithm and examples are documented in:

```text
dji_link_beta/reverse_docs/PARAM_HASH.md
```

## Wire format

The parameter read/write protocol is documented in:

```text
PARAM_WIRE.md
PARAM_WRITE_TRUTH.md
```

The project uses dedicated flight-controller commands for parameter read/write operations.

## Important supported parameters

The documented WM160 configuration includes parameters related to:

- maximum altitude;
- maximum distance/radius;
- RTH altitude;
- flight modes;
- speed and attitude behavior;
- external-control-related configuration.

The verified parameter table is:

```text
PARAM_TABLE_WM160.md
```

## Limits

The WM160 flight-controller limits include a maximum altitude and maximum radius/distance. The native application exposes supported limit controls through its settings UI.

The current client reads the displayed values back after writes so the HUD does not keep stale numbers.

## RTH altitude

RTH altitude is represented as a flight-controller parameter rather than a separate one-off command.

The current research reference is:

```text
RTH_ALTITUDE_RESEARCH_2026.md
```

## Parameter access

Not every parameter is safe or appropriate to expose through the GUI.

The reverse-engineering dataset contains engineering, factory, diagnostic and fault-related parameters that are intentionally not normal user features.

Treat the full parameter table as a research reference, not as a list of recommended changes.

## When documenting a new parameter

Record:

- exact parameter name;
- hash;
- data type;
- access mode;
- default;
- observed current/min/max values;
- aircraft/firmware context;
- whether the value was hardware-verified.

This prevents a one-off experiment from becoming a misleading permanent assumption.
