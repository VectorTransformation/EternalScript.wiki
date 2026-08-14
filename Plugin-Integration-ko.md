# 외부 플러그인 연동

[English](Plugin-Integration) | [한국어](Plugin-Integration-ko)

이 문서는 `EternalScriptApi`를 호출하는 별도 Java/Kotlin Paper 플러그인만
대상으로 한다. `.eternal.kts` 스크립트에는 Gradle 의존성을 추가하거나,
소스 디렉터리에 EternalScript JAR를 복사하거나, 이 외부 플러그인 API를
import할 필요가 없다.

## 컴파일 의존성

EternalScript는 API 모듈이 따로 없는 단일 플러그인 artifact다. 배포 JAR를
사용하는 플러그인 프로젝트의 `libs` 디렉터리에 둔다.

```kotlin
dependencies {
    compileOnly(files("libs/EternalScript-2.0.0.jar"))
    // 사용하는 플러그인 프로젝트의 일반 Paper API 또는 paperweight 의존성도 유지한다.
}
```

`compileOnly`는 EternalScript를 사용하는 플러그인 JAR에 포함하거나 shade하지
않으면서 compiler가 API class를 해석하게 한다.

## Paper 서버 의존성

서버에는 EternalScript를 일반 플러그인으로 설치하고 사용하는 플러그인의
`paper-plugin.yml`에 다음을 추가한다.

```yaml
dependencies:
  server:
    EternalScript:
      load: BEFORE
      required: true
      join-classpath: true
```

EternalScript를 사용하는 플러그인보다 먼저 load하고 그 plugin classloader에
접근할 수 있게 한다. EternalScript class를 shade하지 않는다.

## 서비스 가져오기

```java
EternalScriptApi api = EternalScriptApi.get();
EternalScriptApi optional = EternalScriptApi.getOrNull();
```

서비스가 없으면 `get()`은 `IllegalStateException`을 던지고 `getOrNull()`은
`null`을 반환한다. API 버전 1은 `EternalScriptApi.API_VERSION`으로 확인한다.

API는 Bukkit `ServicesManager`에 등록된다. engine shutdown 전에 서비스를
해제하며, 이미 보관한 참조는 shutdown 뒤 새 mutation에 `DISABLED`를 반환한다.

## Snapshot

```java
ScriptSnapshot snapshot = api.snapshot();
long revision = snapshot.getRevision();
ScriptEngineState state = snapshot.getState();
List<ScriptInfo> scripts = snapshot.getScripts();
```

`snapshot()`은 모든 스레드에서 즉시 사용할 수 있는 불변 view를 반환한다.
`STARTING`, `READY`, `DISABLED` 상태, revision, 현재 busy operation, 논리 경로로
정렬된 활성 script가 들어 있다.

## Java mutation

```java
CompletionStage<ScriptOperationResult> pending = api.reload();

pending.thenAccept(result -> {
    getLogger().info("status=" + result.getStatus());
    getLogger().info("revision=" + result.getRevision());
    result.getAffectedPaths().forEach(getLogger()::info);
});
```

제공 method는 `reload`, `recompile`, `load`, `unload`, `clear`다.

- `reload()`는 disk를 다시 검색하고 변경이 없으면 `NO_CHANGE`를 반환한다.
- `recompile()`은 같은 소스여도 generation 전체를 강제로 다시 만든다.
- `load(path)`와 `unload(path)`는 정규화된 논리 `.eternal.kts` 경로를 요구한다.
- `clear()`는 pending 결과를 무효화하고 활성 스크립트를 모두 unload한다.

일반 domain 결과는 `SUCCESS`, `NO_CHANGE`, `BUSY`, `NOT_FOUND`, `INVALID_PATH`,
`FAILED`, `CANCELLED`, `DISABLED` 중 하나로 완료된다. 진단에는 source, phase,
message, line, column만 있으며 내부 exception이나 classloader는 노출하지 않는다.

## Kotlin suspend helper

```kotlin
import eternalscript.api.EternalScriptApi
import eternalscript.api.loadAwait

suspend fun loadCombat() {
    val api = EternalScriptApi.getOrNull() ?: return
    val result = api.loadAwait("combat/a.eternal.kts")
    logger.info("${result.status} @ ${result.revision}")
}
```

`reloadAwait`, `recompileAwait`, `loadAwait`, `unloadAwait`, `clearAwait`를
제공한다. coroutine 취소는 대기만 중단하며 engine이 이미 접수한 공유 작업은
취소하지 않는다.
