# 스크립트 API

[English](Script) | [한국어](Script-ko)

## 하나의 Kotlin 프로젝트

`plugins/EternalScript/scripts/` 아래에서 포함된 소문자 `.kt` 파일은 모두
하나의 일반 Kotlin/JVM 모듈로 컴파일된다. Kotlin의 package, import,
visibility, overload, class, object, function, property 규칙이 그대로
적용된다.

같은 package의 파일은 서로의 선언을 직접 사용할 수 있다. package가
다르면 일반 import를 사용하며 스크립트 전용 import annotation은 필요 없다.

```kotlin
// state.kt
package my.server

var joinCount = 0

fun nextJoinCount(): Int = ++joinCount
```

```kotlin
// players.kt
package my.server

import eternalScript.api.script.EternalScript
import org.bukkit.event.player.PlayerJoinEvent

class PlayerEvents : EternalScript() {
    override fun onEnable() {
        event<PlayerJoinEvent> { event ->
            event.player.sendMessage("Join #${nextJoinCount()}")
        }
    }
}
```

## Entry 클래스

접근 가능한 인자 없는 생성자를 가진 구체 `EternalScript` 하위 클래스는
각각 하나의 관리 entry가 된다. annotation은 필요 없다. 한 파일에 여러
클래스를 선언하는 것을 포함해 프로젝트에 여러 entry를 둘 수 있다.

```kotlin
package my.server

import eternalScript.api.script.EternalScript

class PlayerFeatures : EternalScript()

class WorldFeatures : EternalScript()
```

entry는 전체 클래스 이름 순서대로 생성·활성화되고 역순으로 비활성화된다.
`/es list`에서 활성 entry 이름을 확인할 수 있다.

추상 클래스와 선언만 있는 파일은 공유 코드로 사용할 수 있지만 entry는
아니다. 활성화하려면 구체 entry가 하나 이상 필요하다.

## 생명주기

`onEnable`과 `onDisable`을 override한다.

```kotlin
package my.server

import eternalScript.api.script.EternalScript
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

class Lifecycle : EternalScript() {
    override fun onEnable() {
        Bukkit.getServer().broadcast(Component.text("Feature enabled"))
    }

    override fun onDisable() {
        Bukkit.getServer().broadcast(Component.text("Feature disabled"))
    }
}
```

EternalScript가 관리할 listener, command, task, coroutine은 초기화 또는
`onEnable`에서 만든다. 이미 활성화된 callback에서 새 등록을 만들면 reload
소유권을 결정적으로 유지할 수 없으므로 거부된다.

다른 플러그인을 통해 만든 등록이나 데이터베이스 subscription처럼
EternalScript가 소유할 수 없는 외부 리소스는 `onDisable`에서 정리한다.
관리 listener, command, 추적 작업은 자동으로 정리된다.

## 이벤트

`onEnable` 안에서 `event<T>`를 사용한다.

```kotlin
import org.bukkit.event.EventPriority
import org.bukkit.event.player.PlayerJoinEvent

override fun onEnable() {
    event<PlayerJoinEvent>(EventPriority.NORMAL) { event ->
        event.player.sendMessage("Welcome, ${event.player.name}")
    }
}
```

callback은 해당 generation이 활성 상태일 때만 진입한다. generation을
unload·교체·롤백하면 등록도 제거된다.

## 명령어

`onEnable` 안에서 `command(name)`을 사용한다.

```kotlin
override fun onEnable() {
    command("hello") {
        aliases("hi")
        permission("my.server.hello")
        tabCompleter { _, _, _ -> emptyList() }
        executor { sender, _, args ->
            val target = args.firstOrNull() ?: sender.name
            sender.sendMessage("Hello, $target")
        }
    }
}
```

권한 제한이 필요 없으면 `permission(null)`을 사용한다. 후보 generation
내에서 command 이름과 alias가 충돌하면 안 된다. generation을 unload하면
스크립트 command도 사라진다.

## 코루틴

entry가 소유하는 `launch`와 `async`를 사용한다.

```kotlin
override fun onEnable() {
    launch {
        // Generation이 소유하는 코루틴 작업
    }
}
```

작업은 시작 전에 추적되고, 정리할 때 취소되며, 재개될 때마다 generation
context class loader를 복원한다. 스크립트 클래스를 캡처하는 장기 작업을
관계없는 global scope에서 실행하지 않는다.

## 스케줄러 작업

`plugin`은 Paper/Folia scheduler API에 전달할 EternalScript 플러그인
인스턴스다. callback을 `task { ... }`로 감싸고 반환된 handle을 추적한다.

```kotlin
override fun onEnable() {
    track(
        plugin.server.scheduler.runTaskTimer(
            plugin,
            task {
                // 이 generation이 활성 상태일 때만 실행된다.
            },
            1L,
            20L
        )
    )
}
```

`track(...)`은 coroutine `Job`, Bukkit `BukkitTask`, Paper/Folia
`ScheduledTask` handle을 받는다. tracking은 취소를 소유하고,
`task { ... }`는 callback 진입을 보호하면서 올바른 class-loader context를
제공한다.

Folia에서는 대상 region이나 entity를 소유한 scheduler를 선택해야 한다.
생명주기 hook이 global scheduler에서 실행된다고 해서 global thread에서
임의의 월드 접근이 안전해지는 것은 아니다.

## Reload와 롤백

`/es reload`는 게시 전에 전체 후보를 만든다. 교체 시 현재 generation을
freeze하고, callback을 drain하고, 추적 작업을 취소한 뒤 기존 entry를
비활성화하고 후보를 활성화·게시한다. 후보 활성화가 실패하면 이미 활성화된
후보 entry를 역순으로 비활성화하고, 안전한 경우 이전 generation을 복구한다.

EternalScript는 관리 경계 안의 리소스만 롤백할 수 있다. 월드 변경, 파일
쓰기, 네트워크 호출, 데이터베이스 작업, 다른 플러그인의 임의 효과에는
애플리케이션 수준의 보상 처리가 필요하다.

## Reload 이후 상태

성공적인 reload는 새 JVM 클래스와 새 entry 인스턴스를 만든다. 일반
최상위 mutable property도 다시 초기화된다. reload 이후에도 유지해야 하는
데이터는 데이터베이스, 파일 또는 명시적인 영속 저장소에 기록한다.

최상위 initializer에서 외부 부작용을 만들지 않는다. JVM file-facade의
초기화 순서는 최초 사용 시점에 따라 달라지며 생명주기 보장이 아니다.

## 소스 검색 규칙

- 확장자는 소문자 `.kt`여야 한다.
- 파일명 또는 상위 경로 이름 중 하나라도 `-`으로 시작하면 제외된다.
- 제외된 파일은 공유 프로젝트 코드로도 사용할 수 없다.
- 포함된 소스가 없으면 `NO_SOURCES`를 표시한다.
- check, reload, unload는 선택 파일이 아니라 항상 전체 프로젝트에 적용된다.

설치된 플러그인의 API를 사용하려면 [다른 플러그인 연동](Plugin-Integration-ko)을
참고한다.
