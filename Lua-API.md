# Lua API

## Events and functions

| Name | When | Thread (this fork) |
|---|---|---|
| `events.MICROPHONE(name, pcm)` | another player's voice arrives, on the avatar of that player | main thread (handed over) |
| `events.HOST_MICROPHONE(pcm)` returns a modified `pcm` | you speak, on your avatar. The returned table changes your voice. | voice thread (inside a lock) |
| `events["svc.microphone"](pcm)` | legacy name, when you speak | main thread (handed over) |
| `svc.amplify(pcm, n)` | API called from Lua | the caller's thread |

See [Voice thread fix](Voice-thread-fix) for why the threads are set up this way.

## Voice level (26.4.1 build, `2.0.0.3`)

Only the math was taken from the "Voice changing API" of upstream `main`.
The voice thread and lock design stays the same.

- `svc:getLevel(pcm)` returns 0 to 1.
  The RMS is turned into dBFS (-127 to 0), then into `(dBFS + 127) / 127`.
  It accepts PCM tables that start at 0 or at 1.
- `svc:smoothing(level, sensitivity)` returns 0 to 1.
  It computes `sensitivity × level + (1 - sensitivity) × previous`.
  It starts again from 0 after 1 second without a call.
- The events get extra arguments at the end, so old avatars keep working:
  - `HOST_MICROPHONE(pcm, level, whispering)`
  - `svc.microphone(pcm, level, whispering)`
  - `MICROPHONE(name, pcm, level)`

Differences from upstream:

- The RMS is measured correctly.
  Upstream reads about 3 dB louder.
- The global stays `svc`.
- Changing received audio and `change_pitch` were not taken.
