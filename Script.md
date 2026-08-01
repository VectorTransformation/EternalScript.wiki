# Script API

[English](Script) | [한국어](Script-ko)

## Entry function

Each Kotlin source file can have at most one lifecycle-registration entry:

```kotlin
package my.server

import eternalScript.api.script.EternalScriptEntry
import eternalScript.core.script.Script

@EternalScriptEntry
internal fun Script.configureLifecycle() {
    onEnable {
        // Register startup behavior here.
    }

    onDisable {
        // Release script-owned behavior here.
    }
}
```

The entry must be a top-level, non-suspending extension function on `Script`
with no value parameters and a `Unit` return type. A source file containing
only declarations does not need an entry function.

`enable` and `disable` remain compatibility aliases, but new scripts should
use `onEnable` and `onDisable`.

## Events

Register Paper events with `event<T>`:

```kotlin
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit
import org.bukkit.event.player.PlayerJoinEvent

@EternalScriptEntry
internal fun Script.configureEvents() {
    event<PlayerJoinEvent> { event ->
        Bukkit.getServer().broadcast(
            Component.text("${event.player.name} joined the server")
        )
    }
}
```

The old generic `register<T>` name is kept only for compatibility.

## Commands

Register a script command with `command(name)`:

```kotlin
command("test-command") {
    aliases("t1", "t2")
    permission("eternals.command.test")
    executor { sender, _, _ ->
        sender.sendMessage("Command executed by ${sender.name}")
    }
}
```

The old `register(name)` command form is a compatibility alias.

## Tasks and coroutines

Script-owned work should be tracked so it is cancelled when the generation is
unloaded or replaced:

```kotlin
onEnable {
    track(
        instance().server.scheduler.runTaskTimer(
            instance(),
            task {
                // Runs while this generation is active.
            },
            1L,
            20L
        )
    )
}
```

Use `launch { ... }` and `async { ... }` for script-owned coroutines. They are
tracked automatically and restore the generation class loader when resumed.

## Source rules

- Use ordinary Kotlin packages, imports, classes, objects, functions, and
  properties.
- Runtime sources use the lowercase `.kt` extension.
- A file or parent directory whose name starts with `-` is ignored.
- All discovered source files are compiled as one project generation.
- `/es reload script <path>` selects a source path, but the project is still
  compiled and activated as a generation.
- Use normal Kotlin imports; `@file:Import` is not required.

Reload replaces the active generation transactionally. Managed listeners,
commands, tasks, and coroutines are cleaned up with the old generation. Effects
outside EternalScript, such as arbitrary filesystem, network, world, or other
plugin changes, are not automatically rolled back.
