# 작업공간, 설정, 의존성

[English](Workspace) | [한국어](Workspace-ko)

EternalScript는 `plugins/EternalScript/`에 IntelliJ용 Gradle 프로젝트를
직접 생성한다. 생성 source set은 서버가 사용하는 동일한
`scripts/**/*.kt` 파일을 가리킨다.

## 구조

```text
plugins/EternalScript/
├─ scripts/                     # 런타임 Kotlin 소스
│  └─ -examples/                # 제외된 선택형 예제
├─ libs/                        # 기본 추가 라이브러리 폴더
├─ lang/                        # 설치된 언어 catalog
├─ cache/                       # 증분 컴파일러 데이터
├─ config.yml
├─ build.gradle.kts
├─ settings.gradle.kts
├─ gradlew
├─ gradlew.bat
├─ gradle/wrapper/
├─ WORKSPACE.md
├─ workspace.local.gradle.kts   # 사용자 소유 Gradle 설정
└─ .eternalscript/
   ├─ runtime-classpath.txt
   ├─ manifest.json
   └─ conflicts/
```

EternalScript는 작업공간 파일만 작성하며 서버에서 Gradle을 실행하지 않는다.
생성 Wrapper를 직접 실행하거나 IntelliJ에서 프로젝트를 import한다.

## Gradle 검사

Windows:

```powershell
.\gradlew.bat check
```

Linux 또는 macOS:

```bash
./gradlew check
```

각 작업의 목적은 다음과 같다.

| 작업 | 목적 |
| --- | --- |
| `compileKotlin` | 일반 Kotlin/JVM 컴파일과 IDE 진단 |
| `checkScripts` | 평가·활성화 없이 EternalScript 런타임과 동일한 컴파일 검사 |
| `check` | 일반 프로젝트 검사와 `checkScripts`를 모두 실행 |

`checkScripts`의 종료 결과:

| 결과 | 도구 종료 코드 | 의미 |
| --- | ---: | --- |
| `PASSED` | 0 | 런타임과 동일한 컴파일 성공 |
| `FAILED` | 1 | 컴파일 실패 |
| `NO_SOURCES` | 2 | 포함된 소문자 `.kt` 소스 없음 |

검사 도구가 0이 아닌 코드로 끝나면 Gradle은 task 실패로 표시한다. 터미널
결과와 이어지는 `Next:` 줄을 읽고 안내된 행동을 수행한다.

## 런타임 classpath

생성된 런타임 snapshot에는 다음 항목이 포함된다.

- EternalScript와 런타임 라이브러리
- Paper/Folia와 Kotlin API
- 서버에서 현재 활성화된 플러그인의 API classpath
- `libs`로 설정한 폴더의 JAR

같은 snapshot을 `/es check`, `/es reload`, `checkScripts`, 생성 IntelliJ
정보에서 사용한다. 플러그인 enable·disable 이벤트가 발생하면 자동으로
갱신한다.

`/es workspace`가 조치 필요 또는 오류를 표시하면 다음을 실행한다.

```text
/es workspace update
```

변경된 작업공간 또는 classpath 파일이 보고되면 IntelliJ에서 Gradle
프로젝트를 새로고침한다.

## 로컬 Gradle 사용자 설정

서버 전용 repository와 `compileOnly` 의존성은
`workspace.local.gradle.kts`에 추가한다. EternalScript는 이 파일을 한 번만
생성하며 덮어쓰지 않는다.

IDE용 `compileOnly` 의존성만 추가해도 런타임 라이브러리가 설치되는 것은
아니다. 서버에서 활성화된 플러그인이 API를 제공하거나 EternalScript
`libs` 설정의 폴더에 런타임 JAR가 있어야 한다.

## 관리 파일 업데이트

생성 파일 버전과 hash는 `.eternalscript/manifest.json`에 기록된다.

- 수정되지 않은 관리 파일은 자동으로 업그레이드할 수 있다.
- 사용자가 수정한 관리 파일은 보존한다.
- 수정된 파일의 새 후보는 `.eternalscript/conflicts/<schema>/` 아래에 쓴다.
- `scripts`, `config.yml`, `libs`, `cache`,
  `workspace.local.gradle.kts`는 template 조정 과정에서 덮어쓰지 않는다.

업그레이드 후 `/es workspace`를 확인하고 충돌 후보를 직접 판단해 반영한다.

## 설정

생성된 `config.yml`은 다음 항목을 제어한다.

```yaml
lang: en_US
libs:
  - EternalScript/libs
debug: false
metrics: true
```

| 키 | 의미 |
| --- | --- |
| `lang` | 사용자 피드백 언어: `en_US`, `ko_KR`, `ja_JP`, `zh_CN` 또는 사용자 catalog 파일명 |
| `libs` | 추가 compile/runtime JAR가 있는 plugins 폴더 기준 경로 |
| `debug` | compiler와 lifecycle 예외 stack trace 전체를 로그에 포함 |
| `metrics` | 익명 bStats 사용 통계 활성화 |

파일을 수정한 뒤 `/es config reload`를 실행한다.

## 언어 Catalog

언어 JSON 파일은 `plugins/EternalScript/lang/`에 설치된다. 기본 catalog는
schema version을 사용하므로 업그레이드 후 제거된 기본 키가 남지 않는다.
완전한 사용자 번역은 별도 파일명으로 보관하고 `lang`에서 그 파일명을
선택한다.

선택한 catalog에 키가 없으면 영어, 그 다음에는 키 이름으로 대체해 누락된
피드백도 화면에서 확인할 수 있게 한다.

다른 플러그인의 API, 로딩, 비활성화 동작은
[다른 플러그인 연동](Plugin-Integration-ko)을 참고한다.
