# 시작하기

[English](Getting-Started) | [한국어](Getting-Started-ko)

## 설치

1. Java 25로 Paper 26.2를 실행한다.
2. 서버 `plugins` 디렉터리에 `EternalScript-2.0.0.jar`를 넣는다.
3. 서버를 한 번 시작한다.

EternalScript는 다음 런타임 구조를 만든다.

```text
plugins/EternalScript/
├─ scripts/
│  ├─ -example/             # 무시되는 참고 예제
│  └─ hello.eternal.kts     # 활성 starter script
├─ libs/
├─ lang/
├─ cache/
│  └─ scripts-v2/
└─ config.yml
```

생성되는 Gradle workspace는 없다. 스크립트는 Kotlin script 그대로 실행되며
별도의 플러그인 프로젝트가 되지 않는다.

## 경로순 chain 만들기

`scripts/00-state.eternal.kts`를 만든다.

```kotlin
import java.time.Instant

var joinCount = 0
data class JoinSummary(val name: String, val count: Int, val time: Instant)

fun nextJoin(name: String) = JoinSummary(name, ++joinCount, Instant.now())
```

`scripts/10-events.eternal.kts`를 만든다.

```kotlin
// 앞 파일의 명시 import와 선언을 여기서 바로 사용할 수 있다.
val loadedAt: Instant = Instant.now()

on<PlayerJoinEvent> { event ->
    val summary = nextJoin(event.player.name)
    Bukkit.broadcastMessage("${summary.name} joined (#${summary.count})")
}
```

논리 경로의 사전순 정렬이 중요하다. `10-events.eternal.kts`는
`00-state.eternal.kts`를 사용할 수 있지만 반대 방향은 사용할 수 없다.

## 적용하고 확인하기

```text
/es compile
/es list
```

컴파일이 백그라운드에서 계속되면 명령은 접수 메시지를 먼저 보내고, 메인
스레드 적용이 끝나면 최종 결과를 보낸다. 컴파일 중에도 기존 event와
command는 계속 동작한다.

개별 논리 경로를 다룰 때는 다음을 사용한다.

```text
/es load "10-events.eternal.kts"
/es unload "10-events.eternal.kts"
```

논리 경로에는 앞쪽 `/`, 절대 경로, `..`, 역슬래시, 실제 `scripts/` prefix를
포함하지 않는다.

## 다음 단계

- lifecycle, event, command 정의는 [스크립트 API](Script-ko)를 참고한다.
- 추가 script/library root는 [설정](Configuration-ko)을 참고한다.
- 다른 컴파일 플러그인에서는 [외부 플러그인 연동](Plugin-Integration-ko)을 사용한다.
- 버전 1 사용자는 [버전 2 이전](Migration-ko)을 먼저 확인한다.
