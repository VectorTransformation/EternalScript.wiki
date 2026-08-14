# Getting Started

[English](Getting-Started) | [한국어](Getting-Started-ko)

## Install

1. Run Paper 26.2 with Java 25.
2. Put `EternalScript-2.0.0.jar` in the server's `plugins` directory.
3. Start the server once.

EternalScript creates this runtime layout:

```text
plugins/EternalScript/
├─ scripts/
│  ├─ -example/             # ignored reference examples
│  └─ hello.eternal.kts     # active starter script
├─ libs/
├─ lang/
├─ cache/
│  └─ scripts-v2/
└─ config.yml
```

There is no generated Gradle workspace. The scripts themselves are Kotlin
scripts and do not become a separate plugin project.

## Create an ordered chain

Create `scripts/00-state.eternal.kts`:

```kotlin
import java.time.Instant

var joinCount = 0
data class JoinSummary(val name: String, val count: Int, val time: Instant)

fun nextJoin(name: String) = JoinSummary(name, ++joinCount, Instant.now())
```

Create `scripts/10-events.eternal.kts`:

```kotlin
// The earlier explicit import and declarations are already visible here.
val loadedAt: Instant = Instant.now()

on<PlayerJoinEvent> { event ->
    val summary = nextJoin(event.player.name)
    Bukkit.broadcastMessage("${summary.name} joined (#${summary.count})")
}
```

The lexical logical-path order is significant. `10-events.eternal.kts` can use
`00-state.eternal.kts`; the reverse direction is not available.

## Apply and inspect

```text
/es compile
/es list
```

The command returns an acceptance message when compilation continues in the
background and a final result when the main thread applies it. Existing events
and commands remain active during compilation.

For an individual path:

```text
/es load "10-events.eternal.kts"
/es unload "10-events.eternal.kts"
```

Do not include a leading slash, an absolute path, `..`, a backslash, or the
physical `scripts/` prefix in the logical path.

## Next steps

- Use [Script API](Script) for lifecycle, event, and command definitions.
- Use [Configuration](Configuration) for extra script and library roots.
- Another compiled plugin can use [Plugin Integration](Plugin-Integration).
- Existing version 1 users should read [Version 2 Migration](Migration).
