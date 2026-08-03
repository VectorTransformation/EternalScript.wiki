# Getting Started

[English](Getting-Started) | [한국어](Getting-Started-ko)

This guide takes a new server from installation to a checked and active Kotlin
project.

## Requirements

- Java 25
- Paper 26.2 or a compatible Folia 26.2 build
- EternalScript 2.0.0
- IntelliJ IDEA is recommended, but any editor can edit the generated project

## 1. Install and start once

Place the EternalScript JAR in the server's `plugins` directory and start the
server. On the first successful start, EternalScript creates:

```text
plugins/EternalScript/
├─ scripts/
│  └─ -examples/
├─ libs/
├─ lang/
├─ cache/
├─ config.yml
├─ build.gradle.kts
├─ settings.gradle.kts
├─ gradlew
├─ gradlew.bat
├─ WORKSPACE.md
├─ workspace.local.gradle.kts
└─ .eternalscript/
```

The bundled examples stay under `scripts/-examples/`. A path segment beginning
with `-` is ignored, so examples never activate without an explicit copy or
rename.

## 2. Open the generated project

Open `plugins/EternalScript/` in IntelliJ IDEA as a Gradle project. Use the
generated Gradle Wrapper and the configured Java 25 toolchain.

If IntelliJ asks which Gradle JVM to use, select Java 25. Do not open only the
`scripts` directory; the project root contains the generated dependencies and
source-set rules required for correct completion.

## 3. Enable the first source

Copy:

```text
scripts/-examples/hello.kt
```

to:

```text
scripts/hello.kt
```

Alternatively, create the file yourself:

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

An active project must contain at least one concrete `EternalScript` subclass
with an accessible no-argument constructor. Shared declaration-only files are
allowed once the project has an entry class.

## 4. Check before activation

From `plugins/EternalScript/`, run:

```powershell
.\gradlew.bat check
```

On Linux or macOS:

```bash
./gradlew check
```

The generated `check` task runs both the normal Kotlin compile and
EternalScript's runtime-equivalent `checkScripts` validation. It does not
initialize or activate the project.

You can also check through the running server:

```text
/es check
```

## 5. Activate and inspect

Run:

```text
/es reload
/es status
/es list
```

`reload` compiles the complete source snapshot and activates it as one new
generation. `status` reports the active state and one recommended next action.
`list` shows the fully qualified names of active `EternalScript` entries.

## Normal edit loop

```text
Edit scripts/*.kt
→ Run gradlew.bat check or /es check
→ Fix diagnostics
→ Run /es reload
→ Confirm with /es status
```

There is no source copy or deployment command. The generated workspace points
directly at the runtime `scripts` directory.

## Safe failure behavior

- An empty source set reports `NO_SOURCES`; it does not unload an active
  project.
- A compile failure leaves the current generation active.
- An initialization or activation failure rolls back the candidate and
  restores the previous generation when possible.
- Use `/es unload` when you intentionally want no active project.

Continue with [Script API](Script), [Commands](Command), and
[Workspace](Workspace).
