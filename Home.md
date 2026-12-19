# MCmod_FiguraSVC_quadaFork

A fork of the Figura add-on [FiguraSVC](https://github.com/KnownSH/FiguraSVC) (Simple Voice Chat integration).
It moves the mod to a single Fabric build against [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork).
It fixes errors caused by the voice chat thread running avatar Lua at the same time as the render thread.

This is an unofficial fork and is not affiliated with the original author.
Most changes were written with an AI coding assistant (Claude Code) and checked by the maintainer in real use.
Before you report a problem upstream, make sure this fork does not cause it.

## Pages

- [Lua API](Lua-API): the events and functions avatar Lua gets, which thread runs each, and the voice level API.
- [Voice thread fix](Voice-thread-fix): why the voice thread broke `require` and keyframe expressions, and how this fork fixes it.
- [Builds](Builds): the 26.4.1 build on `main`, the 1.21.8 build on the `1.21.8` branch, and how to build each.
- [History](History): the version number rule and the releases.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCmod_FiguraSVC_quadaFork#readme).
