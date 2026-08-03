# 다른 플러그인 연동

[English](Plugin-Integration) | [한국어](Plugin-Integration-ko)

Kotlin 프로젝트 소스에서 서버에 현재 활성화된 다른 플러그인의 공개 API를
컴파일하고 호출할 수 있다.

## 사용 가능 조건

서버 플러그인 구성이 바뀌면 EternalScript가 각 활성 플러그인의 API 파일과
실제 class loader를 포함한 새 classpath snapshot을 만든다. 런타임 컴파일,
생성 작업공간 정보, 후보 generation class loader가 같은 snapshot을 사용한다.

따라서 다음 규칙이 적용된다.

- 설치되어 있어도 비활성화된 플러그인은 사용할 수 없다.
- 플러그인을 활성화하거나 비활성화하면 snapshot을 자동으로 갱신한다.
- 작업공간 정보가 바뀐 뒤 IntelliJ에서 Gradle 새로고침이 필요할 수 있다.
- 로컬 Gradle 파일에 Maven 의존성만 추가해도 실행 서버에서 API를 사용할
  수 있게 되는 것은 아니다.

## 공식 API 우선 사용

대상 플러그인의 내부 구현 클래스 대신 문서화된 provider 또는 Bukkit
service를 사용한다.

일반 Bukkit 조회:

```kotlin
val target = Bukkit.getPluginManager()
    .getPlugin("SomePlugin")
    ?.takeIf { it.isEnabled }
    ?: error("SomePlugin must be enabled")
```

타입이 지정된 service 조회:

```kotlin
import com.example.someplugin.api.SomeApi
import eternalScript.api.script.EternalScript
import org.bukkit.Bukkit

class SomePluginBridge : EternalScript() {
    private var api: SomeApi? = null

    override fun onEnable() {
        api = Bukkit.getServicesManager().load(SomeApi::class.java)
            ?: error("SomePlugin API service is unavailable")

        api!!.performOperation()
    }

    override fun onDisable() {
        api = null
    }
}
```

package, API type, service 호출은 대상 플러그인의 공식 문서에 맞게 바꾼다.
Bukkit service 대신 static provider를 제공하는 플러그인도 있으며, 공개 API
클래스가 classpath에 있으면 사용할 수 있다.

## `plugin`이 가리키는 대상

`EternalScript` entry가 상속받는 `plugin` property는 항상 EternalScript
플러그인 인스턴스다. 소유 플러그인을 요구하는 Paper/Folia scheduler와
event API에 전달하기 위한 값이다.

연동 대상 플러그인이 아니므로 대상은 공식 provider, `ServicesManager`,
`PluginManager`를 통해 별도로 가져온다.

## 의존성 추적과 비활성화 안전성

컴파일 후 EternalScript가 생성된 class reference를 검사한다. 프로젝트
bytecode가 다른 플러그인이 소유한 클래스를 참조하면 그 플러그인을
generation 의존성으로 기록한다. 런타임 class와 resource 해석 과정에서도
의존성을 추가할 수 있다.

기록된 의존 플러그인이 비활성화되면 새 callback 진입을 즉시 차단하고,
추적 작업을 취소하며, generation을 drain한 뒤 unload한다. 비활성화된
플러그인의 클래스도 살아 있는 generation class loader에서 더 이상
해석하지 않는다.

대상 고유 타입 없이 Bukkit `Plugin` 타입으로 이름만 조회하면 그 자체로는
타입 기반 의존성이 생기지 않는다. 선택형 이름 조회를 사용할 때는 매번
`isEnabled`를 확인하고, disable 이후 플러그인 인스턴스를 보관하지 말며,
가능하면 안정된 공개 API를 사용한다.

## 클래스 identity 충돌

두 플러그인이 같은 이름의 클래스를 서로 호환되지 않는 class loader로
포함할 수 있다. EternalScript는 어느 identity가 맞는지 임의로 선택하지
않는다. 활성화 전에 클래스와 제공 플러그인을 보고하고 이전 정상
generation을 계속 유지한다.

공식 공유 API artifact를 사용하고 shaded 또는 내부 구현 package import는
피한다.

## IDE 의존성과 런타임 의존성

IntelliJ에 repository 또는 `compileOnly` API artifact가 필요하면
`workspace.local.gradle.kts`를 사용한다.

```kotlin
repositories {
    maven("https://repo.example.com/releases")
}

dependencies {
    compileOnly("com.example:some-plugin-api:1.2.3")
}
```

이 설정은 Gradle만 사용자 지정한다. 런타임에서는 활성 서버 플러그인 또는
`libs`로 설정한 JAR 폴더가 같은 API를 제공해야 한다. `/es workspace update`
후 Gradle을 새로고침하고, `gradlew.bat check`와 `/es check`를 모두 실행해
IDE와 런타임 classpath 차이를 확인한다.

## 연동 확인 목록

1. 대상 플러그인을 설치하고 활성화한다.
2. `/es workspace update`를 실행하고 안내가 있으면 Gradle을 새로고침한다.
3. 공개 API만 import한다.
4. `onEnable`에서 provider 또는 service를 가져오고, 없으면 명확하게 실패시킨다.
5. 외부 등록과 참조는 `onDisable`에서 해제한다.
6. `gradlew.bat check`, `/es check`, `/es reload`를 실행한다.
7. 운영 서버가 아닌 곳에서 대상 플러그인의 disable·enable 동작을 시험한다.

import 해석 실패와 활성화 오류는 [문제 해결](Troubleshooting-ko)을 참고한다.
