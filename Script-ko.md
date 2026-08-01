# 스크립트 API

[English](Script) | [한국어](Script-ko)

## 시작 함수

각 Kotlin 소스 파일에는 생명주기 등록용 entry를 최대 하나 둘 수 있다.

```kotlin
package my.server

import eternalScript.api.script.EternalScriptEntry
import eternalScript.core.script.Script

@EternalScriptEntry
internal fun Script.configureLifecycle() {
    onEnable {
        // 시작 시 실행할 내용을 작성한다.
    }

    onDisable {
        // 종료 시 정리할 내용을 작성한다.
    }
}
```

entry는 최상위에 선언된 `Script` 확장 함수여야 하며, 일반 파라미터가
없고, suspend 함수가 아니며, 반환 타입은 `Unit`이어야 한다. 함수·클래스·
프로퍼티만 선언한 파일에는 entry가 필요하지 않다.

`enable`과 `disable`은 호환성을 위해 남아 있지만 새 스크립트에서는
`onEnable`과 `onDisable`을 사용한다.

## 이벤트

`event<T>`로 Paper 이벤트를 등록한다.

```kotlin
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit
import org.bukkit.event.player.PlayerJoinEvent

@EternalScriptEntry
internal fun Script.configureEvents() {
    event<PlayerJoinEvent> { event ->
        Bukkit.getServer().broadcast(
            Component.text("${event.player.name} joined the server")
        )
    }
}
```

기존의 제네릭 `register<T>` 이름은 호환성을 위해서만 유지된다.

## 명령어

`command(name)`으로 스크립트 명령어를 등록한다.

```kotlin
command("test-command") {
    aliases("t1", "t2")
    permission("eternals.command.test")
    executor { sender, _, _ ->
        sender.sendMessage("Command executed by ${sender.name}")
    }
}
```

기존의 `register(name)` 명령어 형식은 호환성 별칭이다.

## 작업과 코루틴

스크립트가 소유한 작업은 세대가 언로드되거나 교체될 때 취소되도록
추적해야 한다.

```kotlin
onEnable {
    track(
        instance().server.scheduler.runTaskTimer(
            instance(),
            task {
                // 현재 세대가 활성 상태일 때 실행된다.
            },
            1L,
            20L
        )
    )
}
```

스크립트 코루틴에는 `launch { ... }`와 `async { ... }`를 사용한다. 두
함수는 자동으로 추적되며, 재개될 때 해당 세대의 class loader를 복원한다.

## 소스 규칙

- 일반 Kotlin의 package, import, class, object, function, property를
  사용한다.
- 런타임 소스 확장자는 소문자 `.kt`를 사용한다.
- 파일명 또는 상위 디렉터리 이름이 `-`으로 시작하면 제외된다.
- 발견된 모든 소스 파일은 하나의 프로젝트 세대로 컴파일된다.
- `/es reload script <경로>`는 선택된 경로를 사용하지만 실제 활성화는
  전체 프로젝트 세대를 교체한다.
- 일반 Kotlin import를 사용하며 `@file:Import`는 필요하지 않다.

reload는 활성 세대를 트랜잭션 방식으로 교체한다. 관리되는 listener,
command, task, coroutine은 이전 세대와 함께 정리된다. 임의의 파일 시스템,
네트워크, 월드, 다른 플러그인 변경은 자동으로 롤백되지 않는다.
