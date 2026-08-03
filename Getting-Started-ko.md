# 시작하기

[English](Getting-Started) | [한국어](Getting-Started-ko)

새 서버에 EternalScript를 설치하고 Kotlin 프로젝트를 검사·활성화하는
전체 과정이다.

## 요구 사항

- Java 25
- Paper 26.2 또는 호환 Folia 26.2 빌드
- EternalScript 2.0.0
- IntelliJ IDEA 권장. 생성된 프로젝트는 다른 편집기로도 수정할 수 있다.

## 1. 설치 후 한 번 시작

EternalScript JAR를 서버 `plugins` 폴더에 넣고 서버를 시작한다. 처음
정상적으로 시작되면 다음 구조가 생성된다.

```text
plugins/EternalScript/
├─ scripts/
│  └─ -examples/
├─ libs/
├─ lang/
├─ cache/
├─ config.yml
├─ build.gradle.kts
├─ settings.gradle.kts
├─ gradlew
├─ gradlew.bat
├─ WORKSPACE.md
├─ workspace.local.gradle.kts
└─ .eternalscript/
```

번들 예제는 `scripts/-examples/`에 있다. 경로 중 하나라도 이름이 `-`으로
시작하면 런타임에서 제외되므로, 사용자가 직접 복사하거나 이름을 바꾸기
전에는 예제가 활성화되지 않는다.

## 2. 생성된 프로젝트 열기

IntelliJ IDEA에서 `plugins/EternalScript/`를 Gradle 프로젝트로 연다.
생성된 Gradle Wrapper와 Java 25 toolchain을 사용한다.

IntelliJ가 Gradle JVM을 묻는다면 Java 25를 선택한다. `scripts` 폴더만
열면 올바른 자동 완성에 필요한 생성 의존성과 source-set 규칙을 읽지
못하므로 프로젝트 루트를 열어야 한다.

## 3. 첫 소스 활성화

다음 파일을 복사한다.

```text
scripts/-examples/hello.kt
```

복사 위치:

```text
scripts/hello.kt
```

직접 새 파일을 만들어도 된다.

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

활성 프로젝트에는 접근 가능한 인자 없는 생성자를 가진 구체
`EternalScript` 하위 클래스가 하나 이상 있어야 한다. 프로젝트에 entry
클래스가 있다면 다른 파일은 공유 선언만 포함해도 된다.

## 4. 활성화 전 검사

`plugins/EternalScript/`에서 다음 명령을 실행한다.

```powershell
.\gradlew.bat check
```

Linux 또는 macOS:

```bash
./gradlew check
```

생성된 `check` 작업은 일반 Kotlin 컴파일과 EternalScript 런타임과 동일한
`checkScripts` 검사를 함께 실행한다. 프로젝트 초기화나 활성화는 하지
않는다.

실행 중인 서버에서도 검사할 수 있다.

```text
/es check
```

## 5. 활성화하고 확인

다음을 실행한다.

```text
/es reload
/es status
/es list
```

`reload`는 전체 소스 snapshot을 컴파일하고 하나의 새 generation으로
활성화한다. `status`는 활성 상태와 권장 다음 행동 하나를 표시한다.
`list`는 활성 `EternalScript` entry의 전체 클래스 이름을 보여준다.

## 일반적인 편집 과정

```text
scripts/*.kt 편집
→ gradlew.bat check 또는 /es check
→ 진단 수정
→ /es reload
→ /es status로 확인
```

별도의 소스 복사나 배포 명령은 없다. 생성된 작업공간이 런타임 `scripts`
폴더를 직접 가리킨다.

## 실패 시 안전 동작

- 소스가 없으면 `NO_SOURCES`를 표시하며 활성 프로젝트를 unload하지 않는다.
- 컴파일이 실패하면 현재 generation이 계속 활성 상태로 남는다.
- 초기화나 활성화가 실패하면 후보를 롤백하고 가능한 경우 이전 generation을
  복구한다.
- 의도적으로 활성 프로젝트를 없애려면 `/es unload`를 사용한다.

다음으로 [스크립트 API](Script-ko), [명령어](Command-ko),
[작업공간](Workspace-ko)을 참고한다.
