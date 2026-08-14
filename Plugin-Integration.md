# External Plugin Integration

[English](Plugin-Integration) | [한국어](Plugin-Integration-ko)

This page is only for a separate Java or Kotlin Paper plugin that calls
`EternalScriptApi`. An `.eternal.kts` script does not add a Gradle dependency,
does not copy the EternalScript JAR into its source directory, and does not
import this external-plugin API.

## Compile dependency

EternalScript is one plugin artifact; there is no separate API module. Put the
release JAR in the consuming plugin project's `libs` directory:

```kotlin
dependencies {
    compileOnly(files("libs/EternalScript-2.0.0.jar"))
    // Keep the consuming project's normal Paper API or paperweight dependency.
}
```

`compileOnly` lets the compiler resolve API classes without shading or copying
EternalScript into the consuming plugin JAR.

## Paper server dependency

Install EternalScript normally on the server and add this to the consuming
plugin's `paper-plugin.yml`:

```yaml
dependencies:
  server:
    EternalScript:
      load: BEFORE
      required: true
      join-classpath: true
```

This loads EternalScript before the consumer and gives the consumer access to
the EternalScript plugin classloader. Do not shade EternalScript classes.

## Obtain the service

```java
EternalScriptApi api = EternalScriptApi.get();
EternalScriptApi optional = EternalScriptApi.getOrNull();
```

`get()` throws `IllegalStateException` when the service is unavailable.
`getOrNull()` returns `null`. API version 1 is available as
`EternalScriptApi.API_VERSION`.

The API is registered through Bukkit's `ServicesManager`. It is unregistered
before engine shutdown, and an already retained reference returns `DISABLED`
for new mutations after shutdown.

## Snapshot

```java
ScriptSnapshot snapshot = api.snapshot();
long revision = snapshot.getRevision();
ScriptEngineState state = snapshot.getState();
List<ScriptInfo> scripts = snapshot.getScripts();
```

`snapshot()` is safe from any thread and returns an immutable view containing
`STARTING`, `READY`, or `DISABLED`, the revision, the current busy operation,
and active scripts sorted by logical path.

## Mutations from Java

```java
CompletionStage<ScriptOperationResult> pending = api.reload();

pending.thenAccept(result -> {
    getLogger().info("status=" + result.getStatus());
    getLogger().info("revision=" + result.getRevision());
    result.getAffectedPaths().forEach(getLogger()::info);
});
```

Methods are `reload`, `recompile`, `load`, `unload`, and `clear`.

- `reload()` rescans disk and returns `NO_CHANGE` when nothing changed.
- `recompile()` forces a complete generation rebuild even when sources match.
- `load(path)` and `unload(path)` require a normalized logical `.eternal.kts` path.
- `clear()` invalidates pending results and unloads all active scripts.

Normal domain outcomes complete through `SUCCESS`, `NO_CHANGE`, `BUSY`,
`NOT_FOUND`, `INVALID_PATH`, `FAILED`, `CANCELLED`, or `DISABLED`. Diagnostics
contain only source, phase, message, line, and column; internal exceptions and
classloaders are not exposed.

## Kotlin suspend helpers

```kotlin
import eternalscript.api.EternalScriptApi
import eternalscript.api.loadAwait

suspend fun loadCombat() {
    val api = EternalScriptApi.getOrNull() ?: return
    val result = api.loadAwait("combat/a.eternal.kts")
    logger.info("${result.status} @ ${result.revision}")
}
```

The available helpers are `reloadAwait`, `recompileAwait`, `loadAwait`,
`unloadAwait`, and `clearAwait`. Cancelling the coroutine stops only that wait;
it does not cancel a shared operation already accepted by the engine.
