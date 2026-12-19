# Voice thread fix

The voice thread no longer runs avatar Lua at the same time as the render thread (commit `fce6866`).

## Symptoms

Both have the same cause.

- `…:<line with require> vm error: java.lang.ArrayIndexOutOfBoundsException: Index N out of bounds for length M`
- Occasional errors on avatars whose Blockbench animation keyframes use expressions for pos and rot

## Cause

Upstream called `avatar.run(...)` directly from the voice chat thread.

1. The Lua of the same avatar runs at the same time as the render thread.
   The debug call stack of LuaJ (`DebugLib.CallStack`) then mixes calls and returns from both threads.
   Figura's `require` calls `debug.getinfo` to find the folder of the calling script.
   So it goes out of bounds in `DebugLib.getfuncname`.
   Keyframe expressions are Lua on the main thread, so they collide too.
2. `Avatar.run` first drains the queued pings and the avatar init.
   Those then run on the voice thread.
3. The legacy `svc.microphone` path called `avatar.run` for every voice frame (about 20 ms), even with no handler.
   So avatars that never use microphone events were still exposed to 1 and 2 while their owner was talking.

## Fixes

| File | What |
|---|---|
| `svc/SVCPlugin.java` | MICROPHONE runs only when a handler exists. It copies the PCM and hands it to the main thread (`Minecraft.execute`). HOST_MICROPHONE needs a result, so it stays on the voice thread. It takes an avatar lock (`tryLock` 5 ms; on failure that frame stays unmodified) and calls `runtime.run` instead of `Avatar.run`, which does not drain the queue. |
| `legacy/VoiceChatEventLegacy.java` | Checks mute, the avatar and whether a handler exists first, then hands over to the main thread. |
| `mixin/FiguraLuaRuntimeMixin.java` (new) | Wraps `FiguraLuaRuntime.run` and `init` with a per-avatar `ReentrantLock` (`@WrapMethod`). These are the only two entry points where Lua runs. |
| `LuaLockAccessor.java` (new) | An interface to get that lock. |
| common | Avatars are looked up with `AvatarManager.getLoadedAvatar`. `getAvatarForPlayer` has a backend-fetch side effect and must not be called per voice packet. |
