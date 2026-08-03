# Plugin Integration

[English](Plugin-Integration) | [한국어](Plugin-Integration-ko)

Kotlin project sources can compile against and call public APIs from plugins
that are currently enabled on the server.

## Availability model

When the server plugin set changes, EternalScript captures a new classpath
snapshot containing each enabled plugin's API files and actual class loader.
That snapshot is shared by runtime compilation, generated workspace metadata,
and the candidate generation class loader.

This means:

- An installed but disabled plugin is not available.
- Enabling or disabling a plugin refreshes the snapshot automatically.
- IntelliJ may need a Gradle refresh after the workspace metadata changes.
- A Maven dependency added only to the local Gradle file does not make an API
  available on the running server.

## Prefer the official API

Use the target plugin's documented provider or Bukkit service instead of
reaching into its internal implementation classes.

Generic Bukkit lookup:

```kotlin
val target = Bukkit.getPluginManager()
    .getPlugin("SomePlugin")
    ?.takeIf { it.isEnabled }
    ?: error("SomePlugin must be enabled")
```

Typed service lookup:

```kotlin
import com.example.someplugin.api.SomeApi
import eternalScript.api.script.EternalScript
import org.bukkit.Bukkit

class SomePluginBridge : EternalScript() {
    private var api: SomeApi? = null

    override fun onEnable() {
        api = Bukkit.getServicesManager().load(SomeApi::class.java)
            ?: error("SomePlugin API service is unavailable")

        api!!.performOperation()
    }

    override fun onDisable() {
        api = null
    }
}
```

Replace the package, API type, and service call with the target plugin's
documented API. Some plugins expose a static provider instead of a Bukkit
service; that pattern is also usable when its public API class is available.

## Which plugin does `plugin` mean?

The `plugin` property inherited by an `EternalScript` entry is always the
EternalScript plugin instance. It exists for Paper/Folia scheduler and event
APIs that require the owning plugin.

It is not the target integration plugin. Resolve the target through its
official provider, `ServicesManager`, or `PluginManager`.

## Dependency tracking and disable safety

After compilation, EternalScript inspects generated class references. When
project bytecode references a class owned by another plugin, that owner is
recorded as a generation dependency. Runtime class and resource resolution can
add dependencies as well.

If a recorded dependency is disabled, EternalScript immediately blocks new
callbacks, cancels tracked work, drains the generation, and unloads it. The
disabled plugin's classes are also removed from live generation class-loader
resolution.

A name-only lookup kept as the generic Bukkit `Plugin` type does not by itself
create a typed class reference to the target. For optional name-only
integrations, check `isEnabled` before every use, avoid retaining the plugin
instance across disable, and listen through a stable API where possible.

## Class identity conflicts

Two plugins can bundle classes with the same name under incompatible class
loaders. EternalScript does not guess which identity is correct. It reports the
class and providers before activation and keeps the previous working generation
active.

Prefer an official shared API artifact and avoid importing shaded or internal
implementation packages.

## IDE-only and runtime dependencies

Use `workspace.local.gradle.kts` when IntelliJ needs a repository or
`compileOnly` API artifact:

```kotlin
repositories {
    maven("https://repo.example.com/releases")
}

dependencies {
    compileOnly("com.example:some-plugin-api:1.2.3")
}
```

This customizes Gradle only. At runtime, the same API must come from an enabled
server plugin or a JAR directory configured through `libs`. Run
`/es workspace update`, refresh Gradle, and use both `gradlew.bat check` and
`/es check` to catch IDE/runtime classpath differences.

## Integration checklist

1. Install and enable the target plugin.
2. Run `/es workspace update` and refresh Gradle if advised.
3. Import only its public API.
4. Resolve the provider or service in `onEnable`; fail clearly when missing.
5. Release external registrations and references in `onDisable`.
6. Run `gradlew.bat check`, `/es check`, and `/es reload`.
7. Test target-plugin disable and re-enable behavior on a non-production
   server.

See [Troubleshooting](Troubleshooting) for unresolved imports and activation
failures.
