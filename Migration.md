# Version 2 Migration

[English](Migration) | [한국어](Migration-ko)

EternalScript 2.0 is a clean break. It does not provide compatibility aliases
for old packages, script formats, managers, or reflection APIs.

## Script changes

| Before | Version 2 |
| --- | --- |
| `.kt` or generic `.kts` source | `.eternal.kts` only |
| File annotation or wrapper class | Top-level script with no annotation |
| `enable` or plugin-style lifecycle | `onLoad {}` |
| `disable` or plugin-style lifecycle | `onUnload {}` |
| `event<T> {}` | `on<T> {}` |
| Exported/reflected function | Ordinary Kotlin function used by later scripts |
| Path including `scripts/` or a leading slash | Normalized logical path such as `a/b.eternal.kts` |

The command DSL remains top-level:

```kotlin
command("hello") {
    aliases("hi")
    permission(null)
    tabCompleter { _, _, _ -> emptyList() }
    executor { sender, _, _ -> sender.sendMessage("Hello") }
}
```

## External plugin changes

- Change imports from `eternalScript.*` to `eternalscript.api.*`.
- Compile against the complete EternalScript 2.0.0 JAR with `compileOnly`.
- Declare a required Paper server dependency with classpath joining.
- Obtain `EternalScriptApi` from Bukkit `ServicesManager` through `get()` or `getOrNull()`.
- Replace direct manager access with immutable `snapshot()` or asynchronous mutation methods.

See [External Plugin Integration](Plugin-Integration) for exact Gradle,
`paper-plugin.yml`, Java, and Kotlin examples.

## Removed features

- Reflective function calls and the `export` DSL
- Public manager, reloader, and general-purpose command builder APIs
- Script `instance`, `scripts`, and `script` lookup helpers
- Generated Gradle script workspace and workspace commands
- Sync, util, and task DSL layers
- Folia support
- Version 1 disk cache reads

The administrative command set is now `compile`, `load`, `unload`, `clear`,
`config`, and `list` under `/es`.

## Migration procedure

1. Back up `plugins/EternalScript/scripts` and remove old generated workspace files.
2. Rename every active script to `.eternal.kts`.
3. Remove annotations and wrapper classes; move code to top-level declarations.
4. Replace lifecycle and event names and remove reflection/export code.
5. Prefix filenames when necessary so declarations appear before their consumers.
6. Update external plugin imports and Paper dependencies.
7. Start Paper, run `/es compile`, then confirm `/es list`.

The old `scripts-v1` cache is not a migration source. Version 2 creates a new
`scripts-v2` cache after a complete generation activates successfully.
