# Script API

[English](Script) | [한국어](Script-ko)

An `.eternal.kts` file is evaluated with EternalScript's `Script` base
configuration automatically. Write top-level Kotlin declarations and DSL calls;
do not add a file annotation or define a wrapper class.

## Ordered shared REPL

All active sources are sorted by logical path. Every successful snippet extends
the same compiler and evaluator history.

```kotlin
// 00-model.eternal.kts
import java.time.Instant

var sequence = 0
data class Notice(val text: String, val number: Int, val time: Instant)
fun notice(text: String) = Notice(text, ++sequence, Instant.now())
```

```kotlin
// 10-use.eternal.kts
val initializedAt: Instant = Instant.now()

onLoad {
    val value = notice("ready")
    Bukkit.broadcastMessage("${value.number}: ${value.text}")
}
```

The second file uses the first file's explicit `Instant` import, variable,
class, and function. Paper, installed plugin, configured library, and public
EternalScript DSL classes are collected into a sorted shared default-import
set for the compilation environment.

## Lifecycle

```kotlin
onLoad {
    Bukkit.broadcastMessage("loaded")
}

onUnload {
    Bukkit.broadcastMessage("unloaded")
}
```

For a successful replacement, old suffix `onUnload` callbacks run in reverse
path order before their listeners and commands are removed. Candidate commands
and listeners activate before candidate `onLoad` callbacks run in path order.

Use `onUnload` to release resources that EternalScript does not own, such as a
database subscription or a registration made through another plugin.

## Events

```kotlin
on<PlayerJoinEvent> { event ->
    event.player.sendMessage("Welcome")
}

on<PlayerQuitEvent>(EventPriority.MONITOR) { event ->
    Bukkit.getLogger().info("${event.player.name} left")
}
```

The priority defaults to `EventPriority.NORMAL`. EternalScript unregisters the
listener when the script is unloaded, replaced, or rolled back.

## Commands

```kotlin
command("hello") {
    aliases("hi")
    permission("my.server.hello")
    tabCompleter { _, _, args ->
        val current = args.lastOrNull().orEmpty()
        listOf("world", "server").filter { it.startsWith(current, true) }
    }
    executor { sender, label, args ->
        val target = args.firstOrNull() ?: sender.name
        sender.sendMessage("$label: Hello, $target")
    }
}
```

Use `permission(null)` for no permission requirement. A candidate fails
activation if its command name or alias conflicts with another candidate or an
existing server command. Partial registrations are removed before rollback.

## Replacement and rollback

- A compile failure invokes no lifecycle code and preserves the active generation.
- A changed middle file recompiles that file and the dependent suffix when compiler history is aligned.
- Evaluation, command registration, listener registration, or `onLoad` failure disposes the candidate in reverse order.
- EternalScript then reevaluates the previous in-memory artifacts. Disk cache is not used for live rollback.
- If rollback also fails, only the successfully retained prefix remains active and the failure is reported.

There is no reflective function call, `export` DSL, public manager, task DSL,
sync DSL, or util DSL. Ordinary Kotlin functions are shared only forward
through the REPL chain.
