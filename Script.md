# Script API

[English](Script) | [한국어](Script-ko)

## One Kotlin project

Every included lowercase `.kt` file under `plugins/EternalScript/scripts/` is
compiled as one ordinary Kotlin/JVM module. Normal Kotlin package, import,
visibility, overload, class, object, function, and property rules apply.

Files in the same package can use each other's declarations directly. Files in
different packages use normal imports; no script-specific import annotation is
required.

```kotlin
// state.kt
package my.server

var joinCount = 0

fun nextJoinCount(): Int = ++joinCount
```

```kotlin
// players.kt
package my.server

import eternalScript.api.script.EternalScript
import org.bukkit.event.player.PlayerJoinEvent

class PlayerEvents : EternalScript() {
    override fun onEnable() {
        event<PlayerJoinEvent> { event ->
            event.player.sendMessage("Join #${nextJoinCount()}")
        }
    }
}
```

## Entry classes

Each concrete `EternalScript` subclass with an accessible no-argument
constructor becomes one managed entry. No annotation is required. A project may
contain multiple entries, including multiple classes in one file.

```kotlin
package my.server

import eternalScript.api.script.EternalScript

class PlayerFeatures : EternalScript()

class WorldFeatures : EternalScript()
```

Entries are created and enabled in fully qualified class-name order. They are
disabled in reverse order. `/es list` shows the active entry names.

Abstract classes and declaration-only files are useful for shared code but are
not entries. At least one concrete entry is required for activation.

## Lifecycle

Override `onEnable` and `onDisable`:

```kotlin
package my.server

import eternalScript.api.script.EternalScript
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

class Lifecycle : EternalScript() {
    override fun onEnable() {
        Bukkit.getServer().broadcast(Component.text("Feature enabled"))
    }

    override fun onDisable() {
        Bukkit.getServer().broadcast(Component.text("Feature disabled"))
    }
}
```

Create EternalScript-managed listeners, commands, tasks, and coroutines during
initialization or `onEnable`. Late registration from an already active callback
is rejected so reload ownership remains deterministic.

Use `onDisable` for external resources that EternalScript cannot own, such as a
database subscription or a registration made through another plugin. Managed
listeners, commands, and tracked work are cleaned up automatically.

## Events

Use `event<T>` inside `onEnable`:

```kotlin
import org.bukkit.event.EventPriority
import org.bukkit.event.player.PlayerJoinEvent

override fun onEnable() {
    event<PlayerJoinEvent>(EventPriority.NORMAL) { event ->
        event.player.sendMessage("Welcome, ${event.player.name}")
    }
}
```

The callback only enters while its generation is active. Registrations are
removed when the generation is unloaded, replaced, or rolled back.

## Commands

Use `command(name)` inside `onEnable`:

```kotlin
override fun onEnable() {
    command("hello") {
        aliases("hi")
        permission("my.server.hello")
        tabCompleter { _, _, _ -> emptyList() }
        executor { sender, _, args ->
            val target = args.firstOrNull() ?: sender.name
            sender.sendMessage("Hello, $target")
        }
    }
}
```

Use `permission(null)` for no permission requirement. Command names and aliases
must not conflict within the candidate generation. Script commands disappear
when the generation is unloaded.

## Coroutines

Use the entry-owned `launch` and `async` functions:

```kotlin
override fun onEnable() {
    launch {
        // Generation-owned coroutine work.
    }
}
```

They are tracked before starting, cancelled during cleanup, and restore the
generation context class loader whenever they resume. Do not launch long-lived
work in an unrelated global scope if it captures script classes.

## Scheduler tasks

`plugin` is the EternalScript plugin instance needed by Paper/Folia scheduler
APIs. Wrap callbacks with `task { ... }` and track the returned handle:

```kotlin
override fun onEnable() {
    track(
        plugin.server.scheduler.runTaskTimer(
            plugin,
            task {
                // Runs only while this generation remains active.
            },
            1L,
            20L
        )
    )
}
```

`track(...)` accepts coroutine `Job`, Bukkit `BukkitTask`, and Paper/Folia
`ScheduledTask` handles. Tracking owns cancellation; `task { ... }` additionally
guards callback entry and supplies the correct class-loader context.

On Folia, choose the scheduler that owns the target region or entity. Lifecycle
hooks use the global scheduler; this does not make arbitrary world access safe
from the global thread.

## Reload and rollback

`/es reload` builds a complete candidate before publication. Replacement then
freezes the current generation, drains callbacks, cancels tracked work, disables
the old entries, enables the candidate, and publishes it. If candidate
activation fails, successfully enabled candidate entries are disabled in
reverse order and the previous generation is restored when safe.

EternalScript can roll back only resources inside its managed boundary. World
changes, filesystem writes, network calls, database operations, and arbitrary
other-plugin effects need application-level compensation.

## State across reloads

A successful reload creates new JVM classes and new entry instances. Ordinary
top-level mutable properties are initialized again. Store data that must
survive reload in a database, file, or other explicit persistent store.

Avoid external side effects in top-level initializers. JVM file-facade
initialization order depends on first use and is not a lifecycle guarantee.

## Source discovery

- The extension must be lowercase `.kt`.
- A file is ignored when its name or any parent path segment starts with `-`.
- Ignored files are not available as shared project code.
- An empty included source set reports `NO_SOURCES`.
- Every check, reload, and unload operates on the complete project, never one
  selected file.

For APIs from installed plugins, see [Plugin Integration](Plugin-Integration).
