# Lifecycle

```kotlin
enable {
    Bukkit.broadcastMessage("load") 
}

disable {
    Bukkit.broadcastMessage("unload")
}
```
# Event

```kotlin
event<PlayerJoinEvent> { event ->
    Bukkit.broadcastMessage("${event.player.name} join")
}

event<PlayerQuitEvent> { event ->
    Bukkit.broadcastMessage("${event.player.name} quit")
}
```

# Command

```kotlin
command("test-command") {
    aliases = listOf(
        "a", "b", "c"
    )
    permission = "test.command"
    tabCompleter = { sender, alias, args ->
        listOf(
            "1", "2", "3"
        )
    }
    executor = { sender, label, args ->
        Bukkit.broadcastMessage("command: ${sender.name}")
    }
}
```

# Function

```kotlin

// /es call script function

fun main() { 
    Bukkit.broadcastMessage("Hello world!")
}

fun test() {
    Bukkit.broadcastMessage("test world!")
}

fun abc() {
    Bukkit.broadcastMessage("abc world!")
}
```

# Import Script

```kotlin
// -util.kt

import org.bukkit.*

fun test() {
    Bukkit.broadcastMessage("a")
}

// other.kt

@file:Import("/-util.kt")

enable {
    test()
}
```

# Extension

*.kt | *.kts

# Ignore Script

-\*/*.kt | -\*.kt

# Sync Load Script

!\*/*.kt | !\*.kt

# Link

[Script](https://github.com/VectorTransformation/EternalScript/blob/master/src/main/kotlin/eternalScript/core/script/Script.kt)

[Paper](https://jd.papermc.io/paper/1.21.10/)

[Kotlin](https://kotlinlang.org/docs/kotlin-tour-hello-world.html)
