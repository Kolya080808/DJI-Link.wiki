The WM160 communication path is built around DJI's DUML protocol and a composite USB/network transport.

## DUML

A DUML frame carries addressing, command-set information, payload data and integrity checks.

The project contains the codec in:

```text
src/core/duml.cpp
dji_link_beta/duml.py
```

The Python implementation is useful as a readable reference for protocol experiments.

## CRC

The project documents the DUML CRC algorithms and seeds in the reverse-engineering material.

The implementation is under:

```text
src/core/crc.cpp
```

and its Python counterpart in the beta client.

## Command sets

The reverse-engineering notes identify many command sets, including the major functional areas:

| Set | Area |
| --- | --- |
| `0x00` | General / media / activation |
| `0x01` | Special / virtual control |
| `0x02` | Camera |
| `0x03` | Flight controller |
| `0x04` | Gimbal |
| `0x06` | Remote controller |
| `0x07` | Wi-Fi |
| `0x0A` | Vision |
| `0x0D` | Smart battery |
| `0x49` | Control authority |

There are additional engineering and diagnostic command sets documented in the full tables.

## Composite transport

The USB/AOA path carries more than one logical stream.

The composite layer:

```text
src/core/composite.cpp
```

separates payload units before the application handles them as:

- DUML;
- video;
- other transport-specific units.

## Video

The WM160 liveview path uses H.265/HEVC payloads.

The client uses ffmpeg to decode the received Annex-B video stream.

## Parameter protocol

Flight-controller parameters are accessed through dedicated DUML commands for reading and writing parameter values.

The parameter name is converted to a 32-bit hash before transmission.

See [Flight Parameters](Flight-Parameters).

## Reference tables

The full protocol tables are not duplicated in the Wiki. The source of truth remains:

```text
dji_link_beta/reverse_docs/DUML_COMMANDS_FULL.md
dji_link_beta/reverse_docs/CMD_TABLE.txt
dji_link_beta/reverse_docs/full_table.txt
dji_link_beta/reverse_docs/cmdmap.txt
```
