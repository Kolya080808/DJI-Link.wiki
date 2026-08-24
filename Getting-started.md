This guide explains how to get DJI Link running for the first time.

DJI Link consists of a desktop application and, depending on the setup, a Raspberry Pi bridge used to communicate with the DJI remote controller and aircraft.

> ⚠️ **Safety**
>
> DJI Link can interact with real flight hardware. Make sure the aircraft is secured, the area is safe, and you understand the risks before enabling flight-control functionality.

## What you need

Before starting, make sure you have:

* a DJI Mavic Mini 1 (WM160);
* the DJI remote controller;
* a computer running a supported operating system;
* a reliable network connection between the computer and the bridge, when using Raspberry Pi;
* the required USB/network connections;
* the DJI aircraft and controller charged sufficiently for testing.

For development and reverse-engineering work, additional hardware or tools may be required.

## Project components

At a high level, the system looks like this:

```text
Computer
   │
   │ network / TCP
   ▼
Raspberry Pi bridge
   │
   │ USB / RC connection
   ▼
DJI Remote Controller
   │
   │ DJI link
   ▼
Mavic Mini (WM160)
```

The exact transport and configuration depend on the selected setup.

## 1. Clone the repository

Clone the project from GitHub:

```bash
git clone https://github.com/your-user/your-repository.git
cd DJI-Link
```

Replace `your-user/your-repository` with the actual GitHub repository path.

## 2. Check the repository documentation

Before building anything, review:

* the main [README](../);
* [Raspberry Pi](Raspberry-Pi);
* [Architecture](Architecture);
* [Troubleshooting](Troubleshooting).

The repository may contain additional setup instructions for the current development branch.

## 3. Build the desktop application

The main native application is located under:

```text
src/
├── core/
├── gui/
└── pi/
```

The project uses CMake for the native build.

A typical build looks like:

```bash
cmake -S . -B build
cmake --build build
```

The exact dependencies and build options depend on the platform.

> **Note**
>
> Use the platform-specific instructions from the repository README if your system requires additional packages or configuration.

## 4. Set up the [Raspberry Pi](Raspberry-Pi) bridge

When using the Raspberry Pi setup, configure the Pi according to:

**[Raspberry Pi](Raspberry-Pi)**

The Pi-side software is located under:

```text
src/pi/
```

There is also a Python-based implementation under:

```text
dji_link_beta/pi/
```

The two implementations serve related purposes but should not be assumed to be interchangeable.

## 5. Connect the hardware

Connect the Raspberry Pi, remote controller and aircraft according to the selected configuration.

Before continuing, verify that:

1. the aircraft is powered on;
2. the remote controller is powered on;
3. the Raspberry Pi is reachable from the computer;
4. the required interfaces are detected;
5. the application can establish the expected transport connection.

## 6. Start the application

Launch the desktop application after the bridge is available.

The application is responsible for the higher-level interaction with the aircraft, including telemetry and supported control functions.

Start with telemetry and connection testing before attempting any flight-related features.

## 7. Verify telemetry

A successful initial setup should allow the application to receive telemetry from the aircraft.

Check that expected values are changing and that the connection remains stable.

If telemetry is unavailable, see:

**[Troubleshooting](Troubleshooting)**

## 8. Test non-flight functionality first

Before testing flight control, verify:

* connection status;
* telemetry;
* camera functionality;
* gimbal functionality;
* media-related features supported by the current implementation.

This makes it easier to distinguish a general connectivity problem from a flight-control problem.

## 9. Flight control

Flight-control functionality should be treated as an advanced feature.

Do not begin testing with the aircraft in the air.

Read:

**[How to Fly](How-to-Fly)**

before attempting any flight-control operation.

## Development setup

Developers who want to modify DJI Link should continue with:

**[Development](Development)**

The development guide covers the source tree, build process, tests and useful development workflows.

## Common first problems

### The Raspberry Pi cannot be reached

Check:

* network connectivity;
* Pi IP address;
* firewall rules;
* bridge process status;
* the expected listening port.

See [`docs/NETWORK_FIX.md`](../docs/NETWORK_FIX.md) in the repository for additional network troubleshooting.

### No telemetry

Start by verifying the transport connection.

Then check whether the required bridge and protocol components are running.

See:

* [`dji_link_beta/reverse_docs/TELEMETRY_TRUTH.md`](../dji_link_beta/reverse_docs/TELEMETRY_TRUTH.md)
* [`dji_link_beta/reverse_docs/TELEMETRY_TABLE.txt`](../dji_link_beta/reverse_docs/TELEMETRY_TABLE.txt)

### The application builds but does not connect

A successful build does not guarantee a working hardware connection.

Check the complete communication path:

```text
Application
    ↓
Network
    ↓
Raspberry Pi
    ↓
Remote Controller
    ↓
Aircraft
```

Find the first point where communication stops.

## Next steps

Once the basic setup works, continue with:

* **[Architecture](Architecture)** — understand the internal structure.
* **[Raspberry Pi](Raspberry-Pi)** — configure the bridge in detail.
* **[How to Fly](How-to-Fly)** — learn the supported flight workflow.
* **[Development](Development)** — start modifying the project.
