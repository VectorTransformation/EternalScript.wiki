# EternalScript

[English](Home) | [한국어](Home-ko)

EternalScript 2.0 is a Kotlin Scripting runtime for Paper. Files ending in
`.eternal.kts` form one ordered REPL chain. A later file can directly use the
imports, variables, classes, and functions declared by every earlier file.

## Requirements

- Java 25
- Paper 26.2
- EternalScript 2.0.0

Folia is not supported.

## First script

Install the plugin JAR, start Paper once, and edit
`plugins/EternalScript/scripts/hello.eternal.kts`:

```kotlin
onLoad {
    Bukkit.broadcastMessage("Hello from EternalScript")
}

on<PlayerJoinEvent> { event ->
    event.player.sendMessage("Welcome, ${event.player.name}")
}
```

No file annotation, wrapper class, Gradle project, or API dependency is needed
for a script. Apply changes with `/es compile`, or use `/es load` for one
logical path and its dependent suffix.

## Core behavior

- Only lowercase `.eternal.kts` files are discovered.
- A file or directory beginning with `-` is ignored.
- Logical paths omit `plugins/EternalScript/scripts/` and use forward slashes.
- Explicit imports and environment default imports are shared through the chain.
- `onLoad`, `onUnload`, `on<T>`, and `command` are the complete script DSL.
- Compilation happens in the background while the current generation remains active.
- Compile failure preserves the current generation; later failures attempt rollback.
- Successful complete generations use the `scripts-v2` startup cache.

## Continue

- [Getting Started](Getting-Started)
- [Script API](Script)
- [Commands](Command)
- [Configuration](Configuration)
- [External plugin API](Plugin-Integration)
- [Version 2 Migration](Migration)
- [Troubleshooting](Troubleshooting)
