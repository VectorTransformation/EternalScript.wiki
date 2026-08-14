# 버전 2 이전

[English](Migration) | [한국어](Migration-ko)

EternalScript 2.0은 clean break다. 구 package, script format, manager,
reflection API를 위한 호환 alias를 제공하지 않는다.

## 스크립트 변경

| 이전 | 버전 2 |
| --- | --- |
| `.kt` 또는 일반 `.kts` 소스 | `.eternal.kts`만 사용 |
| File annotation 또는 wrapper class | annotation 없는 최상위 script |
| `enable` 또는 plugin 방식 lifecycle | `onLoad {}` |
| `disable` 또는 plugin 방식 lifecycle | `onUnload {}` |
| `event<T> {}` | `on<T> {}` |
| export/reflection 함수 | 뒤 스크립트가 사용하는 일반 Kotlin 함수 |
| `scripts/` 또는 앞쪽 `/`가 들어간 경로 | `a/b.eternal.kts` 같은 정규화된 논리 경로 |

Command DSL은 최상위에서 사용한다.

```kotlin
command("hello") {
    aliases("hi")
    permission(null)
    tabCompleter { _, _, _ -> emptyList() }
    executor { sender, _, _ -> sender.sendMessage("Hello") }
}
```

## 외부 플러그인 변경

- import를 `eternalScript.*`에서 `eternalscript.api.*`로 바꾼다.
- 전체 EternalScript 2.0.0 JAR를 `compileOnly`로 사용한다.
- classpath joining을 켠 필수 Paper server dependency를 선언한다.
- Bukkit `ServicesManager` 기반 `get()` 또는 `getOrNull()`로 `EternalScriptApi`를 가져온다.
- manager 직접 접근을 불변 `snapshot()` 또는 비동기 mutation method로 바꾼다.

정확한 Gradle, `paper-plugin.yml`, Java, Kotlin 예제는
[외부 플러그인 연동](Plugin-Integration-ko)을 참고한다.

## 제거된 기능

- Reflection 함수 호출과 `export` DSL
- 공개 manager, reloader, 범용 command builder API
- Script `instance`, `scripts`, `script` 조회 helper
- 생성 Gradle script workspace와 workspace command
- Sync, util, task DSL layer
- Folia 지원
- 버전 1 disk cache 읽기

관리 명령은 `/es` 아래 `compile`, `load`, `unload`, `clear`, `config`, `list`다.

## 이전 절차

1. `plugins/EternalScript/scripts`를 백업하고 구 생성 workspace 파일을 제거한다.
2. 모든 활성 스크립트 확장자를 `.eternal.kts`로 바꾼다.
3. annotation과 wrapper class를 제거하고 최상위 선언으로 옮긴다.
4. lifecycle과 event 이름을 바꾸고 reflection/export 코드를 제거한다.
5. 선언 파일이 사용 파일보다 앞에 오도록 필요하면 파일명 prefix를 붙인다.
6. 외부 플러그인 import와 Paper dependency를 갱신한다.
7. Paper를 시작하고 `/es compile` 뒤 `/es list`를 확인한다.

구 `scripts-v1` cache는 이전에 사용하지 않는다. 버전 2는 전체 generation이
정상 활성화된 뒤 새 `scripts-v2` cache를 만든다.
