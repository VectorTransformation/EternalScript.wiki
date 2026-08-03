# EternalScript

[English](Home) | [한국어](Home-ko)

EternalScript runs ordinary Kotlin source code on Paper and Folia and replaces
the active Kotlin project without restarting the server. Scripts can register
events, commands, lifecycle hooks, coroutines, and scheduler tasks.

> Current target: EternalScript 2.0.0, Paper/Folia 26.2, Java 25, Kotlin 2.4.10.

## How it works

- Every included `plugins/EternalScript/scripts/**/*.kt` file belongs to one
  ordinary Kotlin/JVM project.
- A project may contain multiple concrete `EternalScript` classes. Each class
  is an independently managed feature entry.
- `/es check` compiles without activation. `/es reload` compiles and replaces
  the complete active generation transactionally.
- A failed compile, initialization, or activation keeps or restores the last
  working generation.
- EternalScript generates an IntelliJ-ready Gradle workspace directly in its
  server data directory. The files you edit are the files the server runs.

There is intentionally no per-file reload. Kotlin declarations may reference
each other across files, so the project is checked and activated as one unit.

## Five-minute start

1. Run Paper 26.2 or a compatible Folia 26.2 build with Java 25.
2. Put the EternalScript JAR in the server `plugins` directory and start the
   server once.
3. Open `plugins/EternalScript/` as a Gradle project in IntelliJ IDEA.
4. Copy `scripts/-examples/hello.kt` to `scripts/hello.kt`.
5. Run `gradlew.bat check` on Windows or `./gradlew check` on Linux/macOS.
6. Run `/es reload`, followed by `/es status` in the server.

The first script can be as small as:

```kotlin
package my.server

import eternalScript.api.script.EternalScript
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

class Hello : EternalScript() {
    override fun onEnable() {
        Bukkit.getServer().broadcast(Component.text("Hello, world!"))
    }
}
```

See [Getting Started](Getting-Started) for the complete first-run walkthrough.

## Documentation

| Page | Purpose |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, first script, and normal edit loop |
| [Script API](Script) | Project model, lifecycle, events, commands, and managed work |
| [Commands](Command) | Exact `/es` command surface and result behavior |
| [Workspace](Workspace) | IntelliJ/Gradle files, checks, configuration, and dependencies |
| [Plugin Integration](Plugin-Integration) | Using APIs and services from other enabled plugins |
| [Troubleshooting](Troubleshooting) | Common failures, recovery, and diagnostics |

## Operational guarantees

EternalScript owns registrations created through its script API. On unload or
replacement it drains active callbacks, cancels tracked work, unregisters
listeners and commands, runs lifecycle cleanup, and closes generation
resources. If safe replacement cannot be completed, activation is rejected
instead of silently discarding the active project.

Effects performed outside that managed boundary—world changes, files, network
requests, database writes, or arbitrary changes made through another
plugin—cannot be rolled back automatically. Keep setup and cleanup idempotent
and persist important state explicitly.

## Languages

Bundled server feedback languages are `en_US`, `ko_KR`, `ja_JP`, and `zh_CN`.
Set `lang` in `plugins/EternalScript/config.yml`, then run
`/es config reload`.
