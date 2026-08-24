Camera and media are separate from flight control and have their own state transitions and transport behavior.

## Camera control

Camera functions are represented by DUML commands in the camera command set.

Typical high-level operations include:

- camera mode;
- photo;
- video recording;
- zoom;
- exposure-related settings;
- gimbal interaction.

The application should treat camera mode as state, not as a stateless parameter.

## Recording is stateful

A common example is video recording.

The effective sequence can involve:

```text
set video mode
      ↓
wait for mode transition
      ↓
start recording
      ↓
observe recording state push
```

Sending `START` immediately after a mode change can create a race where the command is lost.

This is why the implementation waits for the relevant state before issuing the next operation.

## Media is a separate protocol path

Media storage operations use dedicated camera/general commands and a FileChannel-style inner protocol.

Conceptually:

```text
enter playback
      ↓
wait for readiness
      ↓
list files
      ↓
request file / thumbnail
      ↓
receive chunks
      ↓
reassemble
      ↓
exit playback
```

This is not equivalent to downloading a regular application file over HTTP.

## File transfers

The media implementation has to account for:

- record metadata;
- file indexes;
- thumbnail/original/screennail grades;
- offsets;
- chunking;
- acknowledgements;
- transfer completion;
- playback state.

The authoritative research notes are under:

```text
dji_link_beta/reverse_docs/MEDIA_*.md
```

## Why multiple media documents exist

Media research evolved over time.

Some early hypotheses were later corrected by:

- additional captures;
- DJI SDK sources;
- firmware analysis;
- hardware tests.

The latest research notes explicitly mark superseded findings.

For current implementation work, use the newest hardware-verified document and check the corresponding `media.py` implementation.
