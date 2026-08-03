# Workspace, Configuration, and Dependencies

[English](Workspace) | [한국어](Workspace-ko)

EternalScript generates an IntelliJ-ready Gradle project directly in
`plugins/EternalScript/`. The generated source set points at the same
`scripts/**/*.kt` files used by the server.

## Layout

```text
plugins/EternalScript/
├─ scripts/                     # Runtime Kotlin sources
│  └─ -examples/                # Ignored, opt-in examples
├─ libs/                        # Default additional library directory
├─ lang/                        # Installed locale catalogs
├─ cache/                       # Incremental compiler data
├─ config.yml
├─ build.gradle.kts
├─ settings.gradle.kts
├─ gradlew
├─ gradlew.bat
├─ gradle/wrapper/
├─ WORKSPACE.md
├─ workspace.local.gradle.kts   # User-owned Gradle additions
└─ .eternalscript/
   ├─ runtime-classpath.txt
   ├─ manifest.json
   └─ conflicts/
```

EternalScript writes workspace files but never launches Gradle on the server.
Run the generated Wrapper yourself or let IntelliJ import the project.

## Gradle checks

Windows:

```powershell
.\gradlew.bat check
```

Linux or macOS:

```bash
./gradlew check
```

The tasks have different purposes:

| Task | Purpose |
| --- | --- |
| `compileKotlin` | Normal Kotlin/JVM compilation and IDE diagnostics |
| `checkScripts` | EternalScript runtime-equivalent compilation without evaluation or activation |
| `check` | Runs both normal project checks and `checkScripts` |

`checkScripts` terminal outcomes are:

| Outcome | Tool exit code | Meaning |
| --- | ---: | --- |
| `PASSED` | 0 | Runtime-equivalent compilation succeeded |
| `FAILED` | 1 | Compilation failed |
| `NO_SOURCES` | 2 | No included lowercase `.kt` source exists |

Gradle reports a failed task for a non-zero checker exit. Read the terminal
outcome and the following `Next:` line for the intended action.

## Runtime classpath

The generated runtime snapshot contains:

- EternalScript and its runtime libraries
- Paper/Folia and Kotlin APIs
- API classpaths of plugins currently enabled on the server
- JARs from directories configured by `libs`

The same snapshot is used by `/es check`, `/es reload`, `checkScripts`, and the
generated IntelliJ metadata. Plugin enable and disable events automatically
refresh the snapshot.

If `/es workspace` reports action required or an error, run:

```text
/es workspace update
```

Refresh the Gradle project in IntelliJ whenever changed workspace or classpath
files are reported.

## Local Gradle customization

Use `workspace.local.gradle.kts` for server-specific repositories and
`compileOnly` dependencies. EternalScript creates this file once and never
overwrites it.

An IDE-only `compileOnly` dependency does not install a runtime library. The
server must still provide the API through an enabled plugin or a directory in
the EternalScript `libs` configuration.

## Managed-file updates

Generated-file versions and hashes are recorded in
`.eternalscript/manifest.json`.

- An unchanged managed file may be upgraded automatically.
- A user-modified managed file is preserved.
- A replacement candidate for a modified file is written under
  `.eternalscript/conflicts/<schema>/`.
- `scripts`, `config.yml`, `libs`, `cache`, and
  `workspace.local.gradle.kts` are never overwritten by template
  reconciliation.

Inspect `/es workspace` after upgrades and resolve conflict candidates
deliberately.

## Configuration

The generated `config.yml` controls:

```yaml
lang: en_US
libs:
  - EternalScript/libs
debug: false
metrics: true
```

| Key | Meaning |
| --- | --- |
| `lang` | User-facing locale: `en_US`, `ko_KR`, `ja_JP`, `zh_CN`, or a custom catalog filename |
| `libs` | Plugin-directory-relative folders containing additional compile/runtime JARs |
| `debug` | Include full compiler and lifecycle exception stack traces in logs |
| `metrics` | Enable anonymous bStats usage metrics |

After editing the file, run `/es config reload`.

## Language catalogs

Locale JSON files are installed under `plugins/EternalScript/lang/`. Bundled
catalogs use a schema version so removed built-in keys do not remain after an
upgrade. Keep a fully custom translation under a distinct filename and select
that filename through `lang`.

If a selected catalog lacks a key, EternalScript falls back to English and
finally to the key name so missing feedback remains visible.

For another plugin's API, loading, and disable behavior, see
[Plugin Integration](Plugin-Integration).
