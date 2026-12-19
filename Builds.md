# Builds

Since 2026-12-18, `main` is the Minecraft 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/MCmod_FiguraSVC_quadaFork/tree/1.21.8) branch.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Mod version | `2.0.0.3+26.4.1` | `2.0.0.2` |
| Minecraft | 26.4.1, Fabric | 1.21.8, Fabric |
| Java | 25 | 21 |
| Figura fork | MCmod_Figura_quadaFork `main` (26.4.1, built against the `0.1.6.25+26.4` jar) | MCmod_Figura_quadaFork `0.1.6.4+1.21.8` |
| Requires | Simple Voice Chat `2.6.27+26.4` (built against the API `2.6.0`) | Simple Voice Chat API `2.6.0`, Fabric Loader 0.16+ (MixinExtras `@WrapMethod`) |
| Release tags | `v<version>+26.4.1`, "Latest" on `main` | `v<version>`, no suffix |

## Single Fabric build

Commit `26cf97a` made the single Fabric build, with no behavior change.

- The fork is based on upstream branch `1.21.4` at `9d4b743`.
- The multi-loader setup of upstream (architectury, Forge, NeoForge) was removed.
- Loom `1.17-SNAPSHOT` (`net.fabricmc.fabric-loom-remap`), Gradle 9.5.1 and official mappings are used on 1.21.8.
- Figura comes from the MCmod_Figura_quadaFork build jar in `.libs/` instead of the official Maven.

## What differs on 26.4.1

- The 26.4.1 build is the 1.21.8 code plus the voice level API.
  See [Lua API](Lua-API).
- The build setup is 26.4.1.
- The empty access widener of the 1.21.8 build is gone.

## Building

26.4.1 (`main`): JDK 25, Loom 1.19.7 without mappings (26.x is not obfuscated), Gradle 9.8.

```bash
# put the Figura fork jar in .libs/
#   .libs/figura-0.1.6.25+26.4-fabric-mc.jar
./gradlew build
# → build/libs/figurasvc-2.0.0.3+26.4.1.jar
```

1.21.8 (`1.21.8` branch): JDK 21.

```bash
# 1) Build MCmod_Figura_quadaFork and put its jar in .libs/
#    .libs/figura-0.1.6.4+1.21.8-fabric-mc.jar
# 2) Build with JDK 21
./gradlew build
# → build/libs/figurasvc-2.0.0.2+1.21.8.jar
```

- LuaJ (`com.github.FiguraMC.luaj:luaj-core:3.0.8-figura`) only exists as a nested jar inside the core jar.
  So it is added separately (jitpack).
- If the signatures of `FiguraLuaRuntime.run/init` or `EventsAPI.events` in the core change, copy the `.libs/` jar again and rebuild.
