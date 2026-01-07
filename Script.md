# Lifecycle

```kotlin
/**
 *
 * lifecycle
 *
 */

enable {
    Bukkit.broadcastMessage("enable: script")
}

disable {
    Bukkit.broadcastMessage("disable: script")
}
```
# Event

```kotlin
/**
 *
 * event
 *
 */

register<PlayerJoinEvent> { event ->
    val name = event.player.name
    Bukkit.broadcastMessage("join: $name")
}

register<PlayerQuitEvent> { event ->
    val name = event.player.name
    Bukkit.broadcastMessage("quit: $name")
}
```

# Command

```kotlin
/**
 *
 * command
 *
 */

register("test-command") {
    aliases("t1", "t2")
    permission(null)
    tabCompleter { _, _, _ ->
        emptyList()
    }
    executor { sender, _, _ ->
        val name = sender.name
        Bukkit.broadcastMessage("sender: $name")
    }
}
```

# Function

```kotlin
/**
 *
 * function /es call <script> <function>
 *
 */

fun f1() {
    Bukkit.broadcastMessage("call: f1")
}

fun f2() {
    Bukkit.broadcastMessage("call: f2")
}
```

# Import Script

```kotlin
// -util.kt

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

[Paper](https://jd.papermc.io/paper/1.21.11/)

[Kotlin](https://kotlinlang.org/docs/kotlin-tour-hello-world.html)
