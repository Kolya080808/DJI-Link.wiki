DJI Link is a C++20/CMake project with a legacy Python implementation retained for experiments and protocol research.

## Source tree

```text
src/
├── core/       # display-independent application logic
├── gui/        # SDL2 GUI
├── pi/         # Raspberry Pi services
└── main.cpp

tests/
    └── netctl_parse_test.cpp

dji_link_beta/
    ├── Python beta
    ├── Pi tools
    └── reverse_docs/
```

## Requirements

The native project uses:

- CMake 3.21 or newer;
- a C++20 compiler;
- platform threading support;
- SDL2 for the GUI build;
- ffmpeg for local development of live video paths.

CI and release builds fetch/package the required build-time or runtime components according to the workflow.

## Configure and build

Default GUI build:

```bash
cmake -S . -B build
cmake --build build
```

Headless build:

```bash
cmake -S . -B build -DDJI_LINK_GUI=OFF
cmake --build build
```

The default version used for a local bare configure is `0.0.0`.

## Tests

The top-level project contains a display-free test target:

```bash
ctest --test-dir build --output-on-failure
```

The current test suite is intentionally small and focused on portable core logic.

## Formatting

The repository uses `.clang-format`.

Check the same formatting rules used by CI before opening a PR.

## Pi build

Pi services are disabled by default:

```bash
cmake -S . -B build -DDJI_LINK_PI=ON
cmake --build build
```

The Pi targets are POSIX/Linux-only.

Cross-compilation is supported through:

```text
cmake/pi-aarch64.toolchain.cmake
```

## Python beta

The Python code is under:

```text
dji_link_beta/
```

Useful scripts include:

```bash
python pc_client.py --sim
python full_test.py
```

The Python implementation is especially useful when validating a new DUML hypothesis before porting it to C++.

## Reverse-engineering workflow

Keep experiments separate from the stable client.

A good workflow is:

```text
research / capture
    ↓
document the observation
    ↓
verify against hardware or source material
    ↓
update reverse_docs
    ↓
implement in Python if useful
    ↓
port and test in C++
```

Do not silently turn an unverified reverse-engineering hypothesis into a documented protocol fact.

## Versioning

Release metadata is controlled by `UPDATE.md` and git tags. See [CI/CD and Releases](CI-CD-and-Releases).
