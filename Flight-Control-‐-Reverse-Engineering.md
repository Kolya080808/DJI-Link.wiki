Flight control is one of the most stateful areas of the protocol.

The important discovery was that sending a stick-like packet is not enough. The aircraft also has to be in a compatible control state and the correct authority path has to be established.

## High-level control path

```text
keyboard / mouse
      │
      ▼
control mapping
      │
      ▼
high-level drone API
      │
      ▼
virtual-stick / flight command
      │
      ▼
DUML
      │
      ▼
remote controller / aircraft
```

In the current C++ implementation these layers are represented by:

```text
src/core/control.cpp
src/core/drone.cpp
src/core/duml.cpp
```

## Two different concepts

It is useful to distinguish:

### Discrete flight commands

Examples:

- takeoff;
- land;
- return-to-home;
- control authority changes.

These are individual protocol operations.

### Continuous virtual input

Stick control is a stream of commands.

The aircraft expects continuously refreshed input while the control mode is active.

This is why a single valid virtual-stick packet does not represent a complete flight-control session.

## Authority and gating

The application may need to satisfy several independent conditions before flight control is accepted.

Conceptually:

```text
connection
   ↓
controller state
   ↓
authority
   ↓
flight mode / readiness
   ↓
parameter gates
   ↓
virtual input
```

This is why troubleshooting flight control should start with state and authority rather than immediately changing packet bytes.

## MSDK correlation

Public MSDK material was especially valuable because it provided high-level semantics.

The reverse-engineering process maps:

```text
MSDK operation
      ↓
internal DJI application call
      ↓
DUML builder
      ↓
wire representation
```

The current research includes a hardware-verified native virtual-stick path and several historical variants. The latest repository research documents should be preferred when two notes disagree.

## Safety

The project deliberately keeps the reverse-engineering notes separate from the normal user guide.

Do not treat low-level command discovery as a recommendation to use undocumented factory, diagnostics, fault-injection or firmware commands.

For normal operation use the supported DJI Link application paths documented in the main Wiki.
