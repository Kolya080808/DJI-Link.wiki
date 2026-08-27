The project supports camera and gimbal functionality, while media download/list/delete remains an area with different levels of implementation between the Python research code and the native C++ client.

## Camera control

The supported camera layer includes functionality such as:

- photo capture;
- video recording;
- camera mode;
- zoom;
- ISO;
- shutter;
- exposure compensation.

The native API is implemented in the core drone/camera code.

## Gimbal

Gimbal control includes:

- angle/tilt control;
- speed control;
- recentering where supported.

The desktop UI maps mouse movement to spectator-style yaw and gimbal movement.

## Video

WM160 liveview uses H.265/HEVC.

The video payload reaches the PC through the composite stream and is decoded by ffmpeg.

The liveview stream does not provide a self-contained periodic keyframe cadence, so the application requests an I-frame and re-injects cached parameter sets when required.

## Recording

The reverse-engineering notes found an important camera behavior:

```text
switch to video mode
    ↓
wait for mode transition
    ↓
send START again
```

Sending the start command too early can be dropped during the asynchronous mode switch.

The authoritative research note is:

```text
RECORD_PHOTO_RESEARCH_2026.md
```

## Media transport

The WM160 media protocol is still **largely unknown**. The project has identified the AOA/DUML transport,
camera firmware routing, and three distinct DJI file-transfer families, but no successful retained capture
yet proves which family DJI Fly selects for list, download, thumbnail, and delete on WM160.

For current WM160 work, start with:

```text
FIRMWARE_MEDIA_HOME_LIMITS_2026.md
```

The older `MEDIA_*.md` files remain useful research history and serializer references, but their claims
about a selected `0x20/0x1F`, `0x22/0x24`, or litchis `0x26/0x27` path are not current ground truth.

## Native C++ status

The main README currently notes that the native C++ client does not yet expose the complete media list/download/delete path.

The Python implementation contains experimental media probe code, not a verified implementation.

This difference is intentional: the native client is only taking functionality across after the underlying protocol behavior is sufficiently verified.
