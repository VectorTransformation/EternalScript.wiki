# EternalScript

EternalScript는 Paper 서버에서 Kotlin 소스 파일을 실행하는 런타임
스크립트 플러그인이다. 일반 Kotlin 소스를 컴파일하고 생명주기 등록을
활성화하며, 서버를 재시작하지 않고 활성 스크립트 세대를 교체할 수 있다.

[English](Home) | [한국어](Home-ko)

## 요구 사항

- Java 25
- Paper 26.2 또는 호환되는 Folia 26.2 빌드
- 스크립트 편집에는 IntelliJ IDEA 권장

## 설치

1. EternalScript JAR를 서버의 `plugins` 폴더에 넣는다.
2. 서버를 한 번 시작하거나 재시작한다.
3. `plugins/EternalScript/scripts/`와 Gradle 작업공간이 생성된다.
4. IntelliJ IDEA에서 `plugins/EternalScript/`를 연다.

`plugins/EternalScript/scripts/hello.kt`를 만든다.

```kotlin
package my.server

import eternalScript.api.script.EternalScriptEntry
import eternalScript.core.script.Script
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

@EternalScriptEntry
internal fun Script.configureHello() {
    onEnable {
        Bukkit.getServer().broadcast(Component.text("Hello, world!"))
    }
}
```

스크립트를 검사하고 불러온다.

```text
/es check all
/es reload all
```

스크립트 API는 [Script](Script-ko), 명령어는 [Command](Command-ko)에서
확인할 수 있다.

## 언어

서버 전체 언어는 `plugins/EternalScript/config.yml`에서 설정한다.

```yaml
lang: ko_KR
```

기본 제공 언어는 `en_US`, `ko_KR`, `ja_JP`, `zh_CN`이다. 번역 파일은
`plugins/EternalScript/lang/` 아래의 JSON 파일이다. 선택한 언어에 키가
없으면 영어로 대체된다.

## 작업공간

생성된 작업공간은 서버가 실제로 불러오는 `scripts/**/*.kt` 파일을 직접
사용한다. `plugins/EternalScript/`에서 `gradlew.bat check`를 실행해 검사한
뒤 `/es reload all`을 사용한다.

## 위키 페이지

- [영어 홈](Home)
- [영어 스크립트 API](Script)
- [영어 명령어](Command)
- [스크립트 API](Script-ko)
- [명령어](Command-ko)
