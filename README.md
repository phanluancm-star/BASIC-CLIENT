# BASIC Client 1.1 — Fabric source

Target: Minecraft Java **1.21.11**, Fabric, Java 21.

## Included
- Minimal dark ClickGUI, opened with Right Shift.
- Clickable module toggles and state labels.
- Module entries: Fullbright, Mob ESP, Block ESP, X-Ray, Tracers, Nametags, Zoom, Keystrokes, FPS and CPS.
- FPS is enabled by default as a saved UI state only.

## Important implementation status
This archive is a **source project**, not a compiled `.jar`. The menu and module-state framework are present. The visual/gameplay effects (ESP, X-Ray, Fullbright, Tracers, Nametags, Zoom, Keystrokes and CPS) still need their rendering/input implementations and in-game testing. A module showing ON currently means its toggle state changed; it does not mean its effect is finished.

## Build
Use JDK 21 and Gradle 9.x, then run:
```bash
gradle build
```
The remapped mod jar should be generated under `build/libs/`.

## Launcher
Install the resulting jar into the `mods` folder of a Cryogenic profile that uses Fabric for Minecraft 1.21.11. Keep a backup of the profile before testing.

## Toolchain notes
The Fabric docs identify the remap Loom plugin for obfuscated Minecraft versions through 1.21.11. The selected dependency versions are pinned for this target, but this source has not been compiled in this environment because Gradle dependencies cannot be downloaded here.
