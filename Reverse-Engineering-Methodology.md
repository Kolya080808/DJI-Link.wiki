The most important part of the reverse-engineering work is not the number of discovered commands. It is knowing **why a command is believed to work**.

## Source hierarchy

A useful research flow is:

```text
Public SDK / documentation
        ↓
Decompiled Java / smali
        ↓
Native library analysis
        ↓
Traffic capture
        ↓
Controlled hardware test
        ↓
Implementation in DJI Link
```

Each layer answers a different question.

### Public SDK

The Mobile SDK provides high-level names and data structures.

Examples include concepts such as:

- virtual stick;
- go-home;
- camera mode;
- media file requests;
- home point;
- flight parameters.

The SDK is especially useful because it often exposes the intended meaning of a field even when the low-level packet is not obvious.

### Decompiled application

DJI Fly contains implementation details that are not always visible in the public SDK.

Useful artifacts include:

- command IDs;
- enum values;
- pack/unpack methods;
- parameter names;
- capability checks;
- state-machine transitions;
- transport selection.

The important technique is to follow a feature from its public/high-level entry point down to the byte-packing code.

### Native libraries

Some behavior is implemented below the Java layer.

Native analysis was used to recover details such as:

- virtual-stick packing;
- low-level protocol helpers;
- parameter hashing;
- media/transport behavior;
- internal data structures.

### Hardware verification

Static analysis can tell us that a command *looks* correct. Hardware testing tells us whether it actually is.

A hardware test should ideally be minimal:

```text
1. Put the system in a known state
2. Send one operation
3. Capture request
4. Capture response/push
5. Compare expected and actual state
6. Repeat with a changed field
```

This makes it possible to identify which byte actually controls a behavior.

## Differential analysis

A particularly useful method is **differential capture**.

For example:

```text
Capture A: camera mode = photo
Capture B: camera mode = video

compare A and B
       ↓
identify changed bytes
       ↓
find matching enum / packer
       ↓
verify with a third value
```

The same method applies to:

- flight modes;
- camera settings;
- parameter values;
- media requests;
- RC state;
- telemetry fields.

## Avoiding false positives

Several things can look like a valid command and still be wrong:

- a command is accepted by the transport but ignored by the target;
- the command works only in a particular state;
- an asynchronous state transition causes a race;
- the checksum is correct but the payload layout is wrong;
- a field has a valid value but a different unit;
- the application silently sends a prerequisite command first.

Therefore a result should not be marked as solved from one successful capture alone.

## State machines matter

Many DJI features are not single commands.

A typical operation is better understood as:

```text
REQUEST
  │
  ▼
state transition
  │
  ▼
wait for readiness
  │
  ▼
ACTION
  │
  ▼
PUSH / ACK
  │
  ▼
new state
```

This was particularly important for:

- media playback;
- video recording;
- flight-control authority;
- parameter readback;
- camera mode changes.

## Reproducibility

Every reverse-engineering result should ideally record:

- hardware model;
- firmware/application version;
- transport path;
- request bytes;
- response/push bytes;
- timing assumptions;
- current aircraft state;
- whether the result was live-tested.

This makes future corrections much easier.

## Source of truth

For implementation details, prefer the files that are actually used by DJI Link.

For example:

```text
dji_link_beta/drone.py
dji_link_beta/duml.py
dji_link_beta/telemetry.py
dji_link_beta/media.py
dji_link_beta/param_hash.py
```

The C++ implementation in `src/core/` is the current native port, while the Python beta remains an important reference during protocol work.
