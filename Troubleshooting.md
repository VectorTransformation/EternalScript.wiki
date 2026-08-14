# Troubleshooting

[English](Troubleshooting) | [한국어](Troubleshooting-ko)

## Common results

| Symptom or status | Meaning | Action |
| --- | --- | --- |
| `NO_CHANGE` | Disk and active source chains match | No action is required; use `/es compile` only when a forced rebuild is intended |
| `BUSY` | Another mutation is compiling or applying | Wait for its terminal message |
| `NOT_FOUND` | The requested logical source does not exist | Check `/es list` and the disk path |
| `INVALID_PATH` | Path is absolute, traverses, uses backslashes, or has the wrong extension | Use a normalized path such as `combat/a.eternal.kts` |
| `FAILED` in compile phase | Kotlin diagnostics rejected the candidate | Fix the reported source, line, and column; the old generation remains active |
| `FAILED` in evaluate/activate phase | Top-level code, registration, or `onLoad` failed | Fix the diagnostic; confirm rollback status in the log |
| `CANCELLED` | `clear`, config reload, or shutdown invalidated a late result | Submit again only if the engine is still ready |
| `DISABLED` | The plugin is shutting down or already disabled | Enable/restart EternalScript before calling the API |

## A script is not discovered

- The extension must be exactly lowercase `.eternal.kts`.
- No path segment may start with `-` unless the source is intentionally disabled.
- Check the configured `scripts` roots in `config.yml`.
- Use `/es load "logical/path.eternal.kts"`, without the physical root prefix.

## An import or class is unresolved

Explicit imports are shared only forward, so the import file must sort before
its consumer. Run `/es config` after adding, removing, enabling, or disabling a
plugin or changing `libs`; this rebuilds the compilation environment on the
next operation.

If two default imports have the same simple name, add the intended explicit
import in an earlier script and use a stable path order.

## The old generation still works after a failure

This is expected for a compile failure. No old lifecycle hook runs until the
candidate suffix has compiled. A later failure triggers candidate cleanup and
in-memory rollback. The performance log records `compiled`, `reusedPrefix`,
`cache`, `compileMs`, `evalMs`, `activateMs`, and `rollback` for diagnosis.

## Command registration fails

A command name or alias conflicts with another script or server command.
Rename it or unload the owner. EternalScript removes every partial candidate
registration before attempting rollback, so repeated reloads should not create
duplicates.

## Startup cache is ignored

Missing or invalid cache data is not fatal. Source changes, classpath changes,
plugin or Kotlin version changes, compiler-option changes, and corruption all
cause a cold compile. Only `scripts-v2` is read. Delete the cache directory only
for troubleshooting; normal invalidation is automatic.

## External plugin cannot resolve `EternalScriptApi`

Confirm all three boundaries:

1. The consuming project has the EternalScript JAR as `compileOnly`.
2. Its `paper-plugin.yml` declares the required server dependency with
   `join-classpath: true`.
3. EternalScript is enabled before `EternalScriptApi.get()` runs.

See [External Plugin Integration](Plugin-Integration) for complete examples.
