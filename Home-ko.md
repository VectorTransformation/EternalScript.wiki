# EternalScript

[English](Home) | [한국어](Home-ko)

EternalScript는 Paper와 Folia에서 일반 Kotlin 소스를 실행하고, 서버를
재시작하지 않은 채 활성 Kotlin 프로젝트를 교체하는 플러그인이다.
스크립트에서 이벤트, 명령어, 생명주기, 코루틴, 스케줄러 작업을 등록할
수 있다.

> 현재 대상: EternalScript 2.0.0, Paper/Folia 26.2, Java 25, Kotlin 2.4.10.

## 동작 방식

- `plugins/EternalScript/scripts/**/*.kt` 아래에서 포함된 모든 파일은
  하나의 일반 Kotlin/JVM 프로젝트를 구성한다.
- 한 프로젝트에 여러 개의 구체 `EternalScript` 클래스를 둘 수 있다.
  각 클래스는 독립적으로 관리되는 기능 entry다.
- `/es check`는 활성화하지 않고 컴파일한다. `/es reload`는 전체
  프로젝트를 컴파일하고 활성 generation을 트랜잭션 방식으로 교체한다.
- 컴파일, 초기화 또는 활성화가 실패하면 마지막 정상 generation을
  그대로 유지하거나 복구한다.
- 서버 데이터 폴더에 IntelliJ용 Gradle 작업공간을 생성한다. 편집한
  소스가 별도 복사 과정 없이 서버에서 그대로 실행된다.

Kotlin 선언은 파일을 넘어 서로 참조할 수 있으므로 파일별 reload는
의도적으로 제공하지 않는다. 전체 프로젝트를 한 단위로 검사하고
활성화한다.

## 5분 시작

1. Java 25로 Paper 26.2 또는 호환 Folia 26.2 빌드를 실행한다.
2. EternalScript JAR를 서버 `plugins` 폴더에 넣고 서버를 한 번 시작한다.
3. IntelliJ IDEA에서 `plugins/EternalScript/`를 Gradle 프로젝트로 연다.
4. `scripts/-examples/hello.kt`를 `scripts/hello.kt`로 복사한다.
5. Windows에서는 `gradlew.bat check`, Linux/macOS에서는
   `./gradlew check`를 실행한다.
6. 서버에서 `/es reload`를 실행한 뒤 `/es status`로 확인한다.

첫 스크립트는 다음처럼 간단하게 작성할 수 있다.

```kotlin
package my.server

import eternalScript.api.script.EternalScript
import net.kyori.adventure.text.Component
import org.bukkit.Bukkit

class Hello : EternalScript() {
    override fun onEnable() {
        Bukkit.getServer().broadcast(Component.text("Hello, world!"))
    }
}
```

처음 설치하는 전체 과정은 [시작하기](Getting-Started-ko)를 참고한다.

## 문서

| 페이지 | 내용 |
| --- | --- |
| [시작하기](Getting-Started-ko) | 설치, 첫 스크립트, 일반적인 편집 과정 |
| [스크립트 API](Script-ko) | 프로젝트 모델, 생명주기, 이벤트, 명령어, 관리 작업 |
| [명령어](Command-ko) | 정확한 `/es` 명령어와 결과 처리 방식 |
| [작업공간](Workspace-ko) | IntelliJ/Gradle 파일, 검사, 설정, 의존성 |
| [다른 플러그인 연동](Plugin-Integration-ko) | 활성 플러그인의 API와 서비스 사용 |
| [문제 해결](Troubleshooting-ko) | 일반적인 오류, 복구 방법, 진단 정보 |

## 운영 보장 범위

EternalScript는 스크립트 API를 통해 만든 등록을 직접 소유한다. unload나
교체 시 실행 중인 callback을 drain하고, 추적된 작업을 취소하며, listener와
command를 해제하고, 생명주기 정리를 실행한 뒤 generation 리소스를 닫는다.
안전한 교체를 완료할 수 없으면 활성 프로젝트를 조용히 버리는 대신 새
활성화를 거부한다.

월드 변경, 파일, 네트워크 요청, 데이터베이스 쓰기, 다른 플러그인을 통한
임의 변경처럼 관리 경계 밖에서 발생한 효과는 자동으로 롤백할 수 없다.
초기화와 정리는 여러 번 실행되어도 안전하게 만들고 중요한 상태는 명시적으로
영속화해야 한다.

## 언어

기본 제공 서버 피드백 언어는 `en_US`, `ko_KR`, `ja_JP`, `zh_CN`이다.
`plugins/EternalScript/config.yml`의 `lang`을 변경한 뒤
`/es config reload`를 실행한다.
