# Commands

[English](Command) | [한국어](Command-ko)

The command aliases are `/eternalscript` and `/es`. The command currently
requires operator permission.

| Command | Description |
| --- | --- |
| `/es` or `/es status` | Show the current script state, loaded count, and available source count. |
| `/es reload all` | Compile and activate the complete Kotlin project. |
| `/es reload script <path>` | Reload using a selected source path; activation still replaces the complete project generation. |
| `/es unload all` | Unload the active project generation. |
| `/es unload script <path>` | Remove a script selection from the active project. |
| `/es list` | List loaded scripts. |
| `/es check all` | Compile-check all scripts without activating them. |
| `/es check script <path>` | Check the project using a selected source path. |
| `/es workspace status` | Show generated workspace, classpath, conflicts, and Gradle sync state. |
| `/es workspace update` | Refresh managed workspace files and dependency metadata. |
| `/es config reload` | Reload `config.yml`. |
| `/es cache clear` | Clear the compiled-script cache. |

The generated Gradle workspace is at `plugins/EternalScript/`. Run
`gradlew.bat check` there for IDE/compiler validation, then use `/es check all`
or `/es reload all` on the server.
