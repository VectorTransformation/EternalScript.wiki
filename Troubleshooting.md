# Troubleshooting

[English](Troubleshooting) | [한국어](Troubleshooting-ko)

Start with `/es status`. It reports project state, workspace state, the last
user operation, and one recommended next action.

## Quick reference

| Symptom | Likely cause | Action |
| --- | --- | --- |
| `NO_SOURCES` | No included lowercase `.kt` file | Copy an example or create `scripts/*.kt`; make sure no path segment starts with `-` |
| Import unresolved only in IntelliJ | Stale generated classpath or Gradle model | Run `/es workspace update`, then refresh the Gradle project |
| Import unresolved in `/es check` | API absent from the server runtime snapshot | Enable the providing plugin or configure its runtime JAR through `libs` |
| `/es check` fails | Kotlin compilation error | Fix the reported file, line, and column; check again |
| `/es check` passes but reload fails | Constructor, initialization, or `onEnable` failure | Read lifecycle diagnostics and make setup reversible |
| Workspace reports action required | Managed file conflict or pending update | Run `/es workspace update` and inspect `.eternalscript/conflicts/` |
| Project is busy | Another project operation is still running | Wait for its terminal result and next action |
| Old behavior remains after failed reload | Previous generation was preserved | This is expected; fix the candidate and reload again |
| Script command remains unknown | Project is unloaded or command activation failed | Run `/es status`, `/es list`, and inspect reload diagnostics |

## `NO_SOURCES`

Runtime discovery requires a lowercase `.kt` extension. A source is excluded
when its filename or any parent directory name begins with `-`.

The bundled `scripts/-examples/` directory is intentionally excluded. Copy an
example to `scripts/hello.kt` rather than editing it in place.

An empty source set never unloads the active project. Use `/es unload` when
that is the intended result.

## IntelliJ and server disagree

The generated workspace and runtime use the same managed classpath snapshot,
but IntelliJ may still hold an older Gradle model.

1. Run `/es workspace`.
2. Run `/es workspace update` if advised.
3. Refresh the Gradle project in IntelliJ.
4. Run both `gradlew.bat check` and `/es check`.

If `compileKotlin` succeeds but `checkScripts` or `/es check` fails, an
IDE-only `compileOnly` dependency is probably missing at runtime.

## Compile failure versus activation failure

`/es check` performs compilation only. It does not construct entries, execute
top-level code on first use, or run `onEnable`.

`/es reload` additionally evaluates the candidate, constructs every entry, and
activates lifecycle registrations. A candidate can therefore pass `check` and
still fail during initialization or activation.

Keep constructors and top-level initializers free of external side effects.
Move Paper changes and resource acquisition into `onEnable`, with matching
cleanup in `onDisable`.

## Why the old project is still active

Compilation happens before publication. A failed compile cannot replace the
current generation. During replacement, EternalScript also attempts to restore
the previous generation when candidate activation fails.

Check `/es status` and `/es list` to identify the active generation. Do not
assume a reload request succeeded until its terminal result is shown.

## Workspace conflicts

EternalScript preserves user-modified managed files. When a new template
cannot replace one safely, the candidate is written under:

```text
plugins/EternalScript/.eternalscript/conflicts/<schema>/
```

Compare the candidate with your file and merge deliberately. Do not delete the
manifest merely to hide a conflict.

## Callback or task drain timeout

Reload and unload wait a bounded time for managed callbacks and tracked work.
A callback that blocks indefinitely or a non-cooperative coroutine can prevent
safe replacement.

- Remove blocking I/O from server callbacks.
- Use cancellable suspension points in long-running coroutines.
- Keep task handles tracked.
- Wrap scheduler callbacks with `task { ... }`.
- Confirm `onDisable` returns promptly.

EternalScript rejects or defers replacement rather than closing a generation
that may still be executing.

## Other-plugin failures

An API is available only while its provider plugin is enabled. After installing
or changing a plugin, update the workspace and refresh Gradle. Use only public
API classes.

A class identity conflict names the conflicting class and plugins. Remove the
duplicate/shaded API choice or use the provider's official shared API; do not
work around it with reflection or an arbitrary cast.

## Incident IDs and debug logs

Unexpected internal failures return a short incident ID to the command sender
and write the full exception to the server log. Search the log for that ID.

Set:

```yaml
debug: true
```

then run `/es config reload` when full compiler and lifecycle stack traces are
needed. Return `debug` to `false` after collecting evidence on a production
server.

## Folia ownership errors

Use the scheduler that owns the target region or entity. EternalScript's
global lifecycle execution does not permit arbitrary region access. Treat a
thread-ownership exception as a scheduling bug in the script, not a compile
failure.

## Language problems

Verify that `config.yml` selects an installed catalog and run
`/es config reload`. Bundled values are `en_US`, `ko_KR`, `ja_JP`, and
`zh_CN`. Custom catalogs should use a separate filename.

When reporting a problem, include the exact terminal result, incident ID,
relevant scoped log lines, Paper/Folia version, Java version, and whether the
failure occurred in `check`, initialization, activation, or shutdown.
