# 스크립트 API

[English](Script) | [한국어](Script-ko)

`.eternal.kts` 파일은 EternalScript의 `Script` base configuration으로 자동
평가된다. 최상위 Kotlin 선언과 DSL 호출을 작성하며 file annotation이나
wrapper class를 만들지 않는다.

## 경로순 공유 REPL

활성 소스는 논리 경로로 정렬된다. 성공한 각 snippet은 같은 compiler와
evaluator history를 이어서 사용한다.

```kotlin
// 00-model.eternal.kts
import java.time.Instant

var sequence = 0
data class Notice(val text: String, val number: Int, val time: Instant)
fun notice(text: String) = Notice(text, ++sequence, Instant.now())
```

```kotlin
// 10-use.eternal.kts
val initializedAt: Instant = Instant.now()

onLoad {
    val value = notice("ready")
    Bukkit.broadcastMessage("${value.number}: ${value.text}")
}
```

두 번째 파일은 첫 번째 파일의 명시 `Instant` import, 변수, 클래스, 함수를
사용한다. Paper, 설치된 plugin, 설정한 library와 EternalScript 공개 DSL
class는 compilation environment별 정렬된 공유 default import로 제공된다.

## 생명주기

```kotlin
onLoad {
    Bukkit.broadcastMessage("loaded")
}

onUnload {
    Bukkit.broadcastMessage("unloaded")
}
```

정상 교체에서는 기존 suffix의 `onUnload`를 경로 역순으로 실행한 다음
listener와 command를 제거한다. 후보 command와 listener를 활성화한 뒤 후보
`onLoad`를 경로 정순으로 실행한다.

데이터베이스 subscription이나 다른 플러그인에서 만든 등록처럼
EternalScript가 소유하지 않는 리소스는 `onUnload`에서 해제한다.

## 이벤트

```kotlin
on<PlayerJoinEvent> { event ->
    event.player.sendMessage("Welcome")
}

on<PlayerQuitEvent>(EventPriority.MONITOR) { event ->
    Bukkit.getLogger().info("${event.player.name} left")
}
```

priority 기본값은 `EventPriority.NORMAL`이다. 스크립트를 unload, 교체,
rollback하면 EternalScript가 listener를 해제한다.

## 명령어

```kotlin
command("hello") {
    aliases("hi")
    permission("my.server.hello")
    tabCompleter { _, _, args ->
        val current = args.lastOrNull().orEmpty()
        listOf("world", "server").filter { it.startsWith(current, true) }
    }
    executor { sender, label, args ->
        val target = args.firstOrNull() ?: sender.name
        sender.sendMessage("$label: Hello, $target")
    }
}
```

권한을 요구하지 않으려면 `permission(null)`을 사용한다. 후보 command 이름이나
alias가 다른 후보 또는 기존 서버 command와 충돌하면 활성화에 실패한다.
부분 등록은 rollback 전에 제거된다.

## 교체와 rollback

- 컴파일 실패는 lifecycle을 호출하지 않고 활성 generation을 보존한다.
- compiler history가 정렬되어 있으면 변경된 중간 파일과 그 뒤 suffix만 다시 컴파일한다.
- 평가, command 등록, listener 등록, `onLoad` 실패는 후보를 역순으로 정리한다.
- 그 다음 이전 메모리 artifact를 다시 평가한다. 실시간 rollback에는 disk cache를 사용하지 않는다.
- rollback도 실패하면 성공적으로 유지된 prefix만 활성 상태로 남기고 실패를 보고한다.

reflection 함수 호출, `export` DSL, 공개 manager, task DSL, sync DSL, util DSL은
없다. 일반 Kotlin 함수는 REPL chain의 뒤쪽 스크립트에만 공유된다.
