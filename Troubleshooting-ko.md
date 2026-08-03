# 문제 해결

[English](Troubleshooting) | [한국어](Troubleshooting-ko)

먼저 `/es status`를 실행한다. 프로젝트 상태, 작업공간 상태, 마지막 사용자
작업, 권장 다음 행동 하나를 확인할 수 있다.

## 빠른 확인표

| 증상 | 가능한 원인 | 조치 |
| --- | --- | --- |
| `NO_SOURCES` | 포함된 소문자 `.kt` 파일이 없음 | 예제를 복사하거나 `scripts/*.kt`를 만들고 경로 이름이 `-`으로 시작하지 않는지 확인 |
| IntelliJ에서만 import 해석 실패 | 생성 classpath 또는 Gradle model이 오래됨 | `/es workspace update` 후 Gradle 프로젝트 새로고침 |
| `/es check`에서도 import 해석 실패 | 서버 런타임 snapshot에 API가 없음 | 제공 플러그인을 활성화하거나 런타임 JAR를 `libs`로 설정 |
| `/es check` 실패 | Kotlin 컴파일 오류 | 보고된 파일·줄·열을 수정한 뒤 다시 검사 |
| `/es check` 성공 후 reload 실패 | 생성자, 초기화 또는 `onEnable` 실패 | lifecycle 진단을 읽고 setup을 복구 가능하게 수정 |
| 작업공간이 조치 필요 표시 | 관리 파일 충돌 또는 갱신 대기 | `/es workspace update` 후 `.eternalscript/conflicts/` 확인 |
| 프로젝트가 사용 중 | 다른 프로젝트 작업 실행 중 | 종료 결과와 다음 행동이 나올 때까지 대기 |
| reload 실패 후 기존 동작 유지 | 이전 generation 보존 | 정상 동작이며 후보를 수정한 뒤 다시 reload |
| 스크립트 명령어가 없음 | 프로젝트 unload 또는 command 활성화 실패 | `/es status`, `/es list`, reload 진단 확인 |

## `NO_SOURCES`

런타임 검색은 소문자 `.kt` 확장자를 요구한다. 파일명 또는 상위 폴더 이름
중 하나라도 `-`으로 시작하면 해당 소스를 제외한다.

번들 `scripts/-examples/` 폴더는 의도적으로 제외되어 있다. 예제 원본을
그 자리에서 수정하지 말고 `scripts/hello.kt`로 복사한다.

소스가 없어도 활성 프로젝트를 unload하지 않는다. 의도한 결과라면
`/es unload`를 사용한다.

## IntelliJ와 서버 결과가 다름

생성 작업공간과 런타임은 같은 관리 classpath snapshot을 사용하지만
IntelliJ가 이전 Gradle model을 계속 보관할 수 있다.

1. `/es workspace`를 실행한다.
2. 안내가 있으면 `/es workspace update`를 실행한다.
3. IntelliJ에서 Gradle 프로젝트를 새로고침한다.
4. `gradlew.bat check`와 `/es check`를 모두 실행한다.

`compileKotlin`은 성공하지만 `checkScripts` 또는 `/es check`가 실패하면
IDE 전용 `compileOnly` 의존성이 런타임에 없는 경우가 많다.

## 컴파일 실패와 활성화 실패 구분

`/es check`는 컴파일만 수행한다. entry를 생성하거나, 최초 사용에 따른
최상위 코드를 실행하거나, `onEnable`을 호출하지 않는다.

`/es reload`는 후보 평가, 모든 entry 생성, 생명주기 등록 활성화까지
수행한다. 따라서 `check`를 통과한 후보도 초기화나 활성화 중 실패할 수 있다.

생성자와 최상위 initializer에서는 외부 부작용을 만들지 않는다. Paper
변경과 리소스 획득은 `onEnable`로 옮기고 대응하는 정리를 `onDisable`에 둔다.

## 이전 프로젝트가 계속 활성 상태인 이유

컴파일은 게시 전에 수행되므로 컴파일에 실패한 후보가 현재 generation을
교체할 수 없다. 후보 활성화에 실패한 경우에도 EternalScript가 이전
generation 복구를 시도한다.

`/es status`와 `/es list`로 실제 활성 generation을 확인한다. 종료 결과를
보기 전에는 reload 요청이 성공했다고 판단하지 않는다.

## 작업공간 충돌

EternalScript는 사용자가 수정한 관리 파일을 보존한다. 새 template로
안전하게 교체할 수 없으면 후보를 다음 위치에 작성한다.

```text
plugins/EternalScript/.eternalscript/conflicts/<schema>/
```

후보와 현재 파일을 비교해 필요한 내용을 직접 병합한다. 충돌을 숨기기 위해
manifest를 삭제하지 않는다.

## Callback 또는 task drain 시간 초과

reload와 unload는 관리 callback과 추적 작업이 끝나기를 제한된 시간 동안
기다린다. 무한히 block하는 callback이나 취소에 협조하지 않는 coroutine은
안전한 교체를 막을 수 있다.

- 서버 callback에서 blocking I/O를 제거한다.
- 장기 coroutine에는 취소 가능한 suspension point를 사용한다.
- task handle을 빠짐없이 추적한다.
- scheduler callback을 `task { ... }`로 감싼다.
- `onDisable`이 빠르게 반환되는지 확인한다.

아직 실행 중일 수 있는 generation을 강제로 닫는 대신 교체를 거부하거나
정리를 연기한다.

## 다른 플러그인 오류

API는 제공 플러그인이 활성화된 동안에만 사용할 수 있다. 플러그인을 설치
또는 변경한 뒤 작업공간을 갱신하고 Gradle을 새로고침한다. 공개 API
클래스만 사용한다.

클래스 identity 충돌에는 충돌 클래스와 플러그인 이름이 표시된다. 중복되거나
shade된 API 선택을 제거하고 제공자의 공식 공유 API를 사용한다. reflection이나
임의 cast로 우회하지 않는다.

## Incident ID와 debug 로그

예상하지 못한 내부 실패가 발생하면 명령 sender에게 짧은 incident ID를
보내고 전체 예외를 서버 로그에 기록한다. 로그에서 그 ID를 검색한다.

전체 compiler·lifecycle stack trace가 필요하면 다음을 설정한다.

```yaml
debug: true
```

그 후 `/es config reload`를 실행한다. 운영 서버에서 증거를 수집한 뒤에는
`debug`를 다시 `false`로 되돌린다.

## Folia 소유권 오류

대상 region 또는 entity를 소유한 scheduler를 사용한다. EternalScript
생명주기가 global에서 실행된다고 해서 임의의 region 접근이 허용되는 것은
아니다. thread ownership 예외는 컴파일 실패가 아니라 스크립트 scheduling
오류로 다룬다.

## 언어 문제

`config.yml`이 설치된 catalog를 선택하는지 확인하고 `/es config reload`를
실행한다. 기본 값은 `en_US`, `ko_KR`, `ja_JP`, `zh_CN`이다. 사용자 catalog는
별도 파일명을 사용한다.

문제를 보고할 때는 정확한 종료 결과, incident ID, 관련 범위의 로그,
Paper/Folia 버전, Java 버전, 실패 단계가 check·초기화·활성화·종료 중 어디인지
포함한다.
