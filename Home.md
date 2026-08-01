# EternalScript

EternalScript is a Kotlin runtime-script plugin for Paper. It compiles ordinary
Kotlin source files, activates their lifecycle registrations, and can replace
the active script generation without restarting the server.

[English](Home) | [한국어](Home-ko)

## Requirements

- Java 25
- Paper 26.2, or a compatible Folia 26.2 build
- IntelliJ IDEA is recommended for editing the generated Kotlin workspace

## Install

1. Put the EternalScript JAR in the server `plugins` directory.
2. Start or restart the server once.
3. EternalScript creates `plugins/EternalScript/scripts/` and its generated
   Gradle workspace.
4. Open `plugins/EternalScript/` in IntelliJ IDEA.

Create `plugins/EternalScript/scripts/hello.kt`:

```kotlin
package my.server

import eternalScript.api.script.EternalScriptEntry
import eternalScript.core.script.Script
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

@EternalScriptEntry
internal fun Script.configureHello() {
    onEnable {
        Bukkit.getServer().broadcast(Component.text("Hello, world!"))
    }
}
```

Check and load the project:

```text
/es check all
/es reload all
```

See [Script](Script) for the script API and [Command](Command) for all
administrative commands.

## Languages

The server-wide language is configured in `plugins/EternalScript/config.yml`:

```yaml
lang: en_US
```

Bundled languages are `en_US`, `ko_KR`, `ja_JP`, and `zh_CN`. Language files
are JSON files under `plugins/EternalScript/lang/`. The selected language falls
back to English when a key is missing.

## Workspace

The generated workspace uses the same `scripts/**/*.kt` files that the server
loads. Run `gradlew.bat check` from `plugins/EternalScript/` to compile and
validate the workspace before using `/es reload all`.

## Wiki pages

- [Script API](Script)
- [Commands](Command)
- [한국어 홈](Home-ko)
- [한국어 스크립트 API](Script-ko)
- [한국어 명령어](Command-ko)
