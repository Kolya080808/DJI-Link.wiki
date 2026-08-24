The flight controller exposes many configuration parameters through a hash-based parameter interface.

DJI Link uses this mechanism for selected settings.

## Name → hash

The application does not always put the human-readable parameter name directly on the wire.

Instead:

```text
parameter name
      ↓
hash function
      ↓
32-bit parameter hash
      ↓
DUML parameter request
```

The implementation is in:

```text
dji_link_beta/param_hash.py
src/core/param_hash.cpp
```

The exact hashing behavior is documented in:

```text
dji_link_beta/reverse_docs/PARAM_HASH.md
```

## Read and write

The research identified separate operations for:

```text
read parameter
write parameter
```

The DJI Link code performs a readback after important writes so the application state matches the value actually reported by the flight controller.

## Why readback matters

A write acknowledgement does not necessarily mean that:

- the value was accepted;
- the new value is active;
- the application should display the requested value.

The safe application pattern is:

```text
write
  ↓
read back
  ↓
update UI from read value
```

## Parameter metadata

The repository contains tables with:

- parameter name;
- hash;
- data type;
- access mode;
- current value;
- minimum;
- maximum;
- default.

Not every parameter is equally safe or useful.

The native project intentionally exposes only the subset needed by its user-facing features.

## Research notes

See:

```text
PARAM_HASH.md
PARAM_WIRE.md
PARAM_WRITE_TRUTH.md
PARAM_TABLE_WM160.md
```

for the detailed protocol investigation.

## Important distinction

A parameter discovered during reverse engineering is **not automatically a feature**.

Some parameters are:

- factory-only;
- diagnostic;
- firmware-specific;
- undocumented;
- dangerous to change.

The user-facing Wiki therefore documents the concepts, while the repository retains the raw research material.
