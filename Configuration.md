# Configuration

[English](Configuration) | [한국어](Configuration-ko)

EternalScript creates `plugins/EternalScript/config.yml` and fills in any
missing key when configuration is reloaded.

```yaml
class-loader: EternalScript
debug: true
libs:
  - EternalScript/libs
scripts:
  - EternalScript/scripts
metrics: true
lang: en_US
```

## Keys

| Key | Meaning |
| --- | --- |
| `class-loader` | Plugin whose classloader is the evaluator base; defaults to EternalScript |
| `debug` | Enables debug-oriented plugin output |
| `libs` | JAR or class-directory roots included in script compilation |
| `scripts` | Roots searched recursively for `.eternal.kts` files |
| `metrics` | Enables bStats metrics |
| `lang` | Message catalog name under `plugins/EternalScript/lang` |

`libs` and `scripts` values are resolved from the server's `plugins`
directory. For example, `EternalScript/scripts` resolves to
`plugins/EternalScript/scripts`.

Every discovered plugin classloader and configured library root contributes to
the compilation classpath. Class names are sorted and deduplicated before the
environment's shared default imports are generated. EternalScript's own
internal classes are excluded; only its public script DSL types are exposed as
default imports.

Run `/es config` after editing the file. The command reloads configuration and
language data, increases the compilation-environment epoch, and discards late
results built against the previous environment. Active scripts remain until a
subsequent operation replaces or clears them.

## Cache

The version 2 cache is stored at:

```text
plugins/EternalScript/cache/scripts-v2
```

Only startup reads this cache. A successful complete generation is published
asynchronously. Source, plugin artifact, Kotlin/Java versions, compiler options,
default imports, or classpath changes produce a different cache key. Missing,
v1, stale, or damaged data is ignored and cold compilation remains functional.
