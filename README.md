# OpenMio

Open-source repository for the Mio Client (Minecraft 1.21.1 Fabric utility mod), structured as a buildable Fabric Loom project mapped to Yarn.

## Build

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 21)   # Java 21
./gradlew runClient                                # launch with the mod loaded
./gradlew build                                    # build/libs/mioclient-1.0.jar
```

> Java 26 is **not** supported — Mixin 0.8.7's bundled ASM can't read class file major version 70 (`ClassNotFoundException: java.lang.System` during transform).

## Stack

- Minecraft 1.21.1 · Yarn `1.21.1+build.3` · Fabric Loom 1.7
- Mixin 0.8.7 + MixinExtras 0.4.0

## Layout

src/main/java/me/mioclient/
├── internal/        core architecture (modules, settings, event bus, GUI plumbing)
├── module/          200+ feature modules (combat / movement / render / …)
├── mixin/           Minecraft mixins
├── clickgui/        ClickGUI implementation
└── command/         in-game commands and client utilities

Markdown
## What works

- 200+ modules registered, 36 commands, full ClickGUI with structured setting categories
- Clean module lifecycle and reflection-free field initialization handled centrally by `MioModules`
- Strongly-typed setting definitions and plaintext metadata managed through `MioSettingNames`

## Runtime

The mod builds as a standalone Fabric artifact with no external loader dependencies. Once built, simply drop the output jar into your Minecraft `mods/` folder:

```sh
./gradlew build
cp build/libs/mioclient-1.0.jar /path/to/.minecraft/mods/
For development testing, ./gradlew runClient launches the game directly with all modules, commands, and mixins loaded via standard Fabric entrypoints.

## Runtime

The mod builds as a standalone Fabric artifact with no external loader dependencies. Once built, simply drop the output jar into your Minecraft `mods/` folder:

```sh
./gradlew build
cp build/libs/mioclient-1.0.jar /path/to/.minecraft/mods/
For development testing, ./gradlew runClient launches the game directly with all modules, commands, and mixins loaded via standard Fabric entrypoints.

## Development Workflow

1. Set up the Minecraft 1.21.1 workspace with Fabric Loom 1.7 and Yarn mappings (`1.21.1+build.3`)
2. Register core modules, commands, and mixins in `fabric.mod.json`
3. Verify compilation, Mixin injection, and runtime stability via `./gradlew runClient`
4. Package the standalone release artifact using `./gradlew build`

## License

Released under the MIT License. See `LICENSE` for details.
