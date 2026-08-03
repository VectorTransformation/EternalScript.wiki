# Commands

[English](Command) | [한국어](Command-ko)

The primary command is `/eternalscript`; `/es` is its alias. The current
administrative command tree requires operator status.

## Command reference

| Command | Result |
| --- | --- |
| `/es` | Same as `/es status` |
| `/es status` | Shows project state, active/disk source counts, entry count, last user operation, workspace state, and one next action |
| `/es check` | Compiles the complete source snapshot without initialization or activation |
| `/es reload` | Compiles and transactionally activates the complete project |
| `/es unload` | Stops and removes the complete active project |
| `/es list` | Lists fully qualified names of active `EternalScript` entries |
| `/es workspace` | Shows generated workspace state, conflicts, classpath metadata, and IDE-refresh advice |
| `/es workspace update` | Reconciles managed workspace files and refreshes runtime dependency metadata |
| `/es config reload` | Reloads `config.yml` and language catalogs, then refreshes workspace metadata |
| `/es cache clear` | Clears compiled-project caches |

These commands do not accept `all`, `script`, or source-path arguments. There
is no per-file operation: every included `.kt` file forms one Kotlin project.

## Recommended workflows

Normal edit and activation:

```text
/es check
/es reload
/es status
```

Intentionally stop all script behavior:

```text
/es unload
/es status
```

Refresh IntelliJ after installing, removing, enabling, or disabling a plugin:

```text
/es workspace
/es workspace update
```

When an update reports changed files, refresh the Gradle project in IntelliJ.

## Feedback behavior

Each accepted user operation follows one presentation sequence:

1. Start message
2. Zero or more diagnostic details
3. One terminal result
4. One recommended next action

Replies go directly to the player, console, RCON connection, command block, or
other sender that invoked the command. Routine command replies are not
duplicated into the server log.

Player output limits large diagnostic sets to a concise number of details. The
full details are still written to the server log when truncation occurs.

Only one project-changing operation runs at a time. If another operation is in
progress, the new request reports that the project is busy instead of running
concurrently.

## Result meanings

### Check

- `PASSED`: compilation succeeded; no lifecycle code ran.
- `FAILED`: compilation failed; fix the diagnostics and check again.
- `NO_SOURCES`: no included lowercase `.kt` source exists.

### Reload

- Success: the candidate generation became active.
- Failure before replacement: the current generation remains active.
- Failure during activation: the candidate is rolled back and the previous
  generation is restored when safe.

### Unload

`/es unload` is the only command that intentionally removes an active project.
Deleting or excluding every source and running `/es reload` does not silently
unload it.

## Server console

The same commands can be entered without the leading slash in the server
console:

```text
es status
es check
es reload
```

For Gradle-side validation and exit codes, see [Workspace](Workspace).
