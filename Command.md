# Commands

[English](Command) | [한국어](Command-ko)

The primary command is `/eternalscript`; `/es` is its alias. The current
command tree requires operator status.

## Command reference

| Command | Behavior |
| --- | --- |
| `/es compile` | Force a complete compiler/evaluator generation rebuild |
| `/es load "path.eternal.kts"` | Load or replace one path and rebuild its dependent suffix |
| `/es unload "path.eternal.kts"` | Remove one path and rebuild its dependent suffix |
| `/es clear` | Immediately unload all scripts and invalidate late results |
| `/es config` | Reload `config.yml` and language files, then invalidate the compilation environment |
| `/es list` | List sorted active logical paths |

There are no `call`, `check`, `status`, `workspace`, or cache-management
subcommands.

## Logical paths

The path is relative to a configured script root:

```text
plugins/EternalScript/scripts/combat/a.eternal.kts
                           -> combat/a.eternal.kts
```

Paths must use forward slashes, end in `.eternal.kts`, and be normalized.
Absolute paths, drive prefixes, `.` or `..` segments, backslashes, and other
extensions are rejected.

## Background operations

`compile`, `load`, and `unload` return immediately after acceptance when
compilation continues in the background. A terminal success, no-change,
failure, or cancellation message is sent when the main thread processes the
result. The current generation remains active while compilation runs.

Only one ordinary mutation is accepted at a time. Another request receives the
busy message. `clear` runs immediately and invalidates pending or late
compiler results. `config` also invalidates the compilation environment.

## Typical workflows

Recompile everything:

```text
/es compile
/es list
```

Apply a single changed path and its suffix:

```text
/es load "combat/a.eternal.kts"
```

Remove one active path:

```text
/es unload "combat/a.eternal.kts"
```

The server console uses the same commands without the leading slash.
