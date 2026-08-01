# 명령어

[English](Command) | [한국어](Command-ko)

명령어 이름은 `/eternalscript`이며 짧은 별칭은 `/es`이다. 현재 명령어는
OP 권한이 필요하다.

| 명령어 | 설명 |
| --- | --- |
| `/es` 또는 `/es status` | 현재 스크립트 상태, 로드 수, 사용 가능한 소스 수를 표시한다. |
| `/es reload all` | 전체 Kotlin 프로젝트를 컴파일하고 활성화한다. |
| `/es reload script <경로>` | 선택한 소스 경로로 reload한다. 실제 활성화는 전체 프로젝트 세대를 교체한다. |
| `/es unload all` | 활성 프로젝트 세대를 언로드한다. |
| `/es unload script <경로>` | 활성 프로젝트에서 선택한 스크립트를 제거한다. |
| `/es list` | 로드된 스크립트 목록을 표시한다. |
| `/es check all` | 모든 스크립트를 활성화하지 않고 컴파일 검사한다. |
| `/es check script <경로>` | 선택한 소스 경로를 기준으로 프로젝트를 검사한다. |
| `/es workspace status` | 생성된 작업공간, classpath, 충돌, Gradle 동기화 상태를 표시한다. |
| `/es workspace update` | 관리되는 작업공간 파일과 의존성 정보를 갱신한다. |
| `/es config reload` | `config.yml`을 다시 불러온다. |
| `/es cache clear` | 컴파일된 스크립트 캐시를 비운다. |

생성된 Gradle 작업공간은 `plugins/EternalScript/`에 있다. 그 폴더에서
`gradlew.bat check`를 실행해 IDE/컴파일 검사를 하고, 서버에서는
`/es check all` 또는 `/es reload all`을 사용한다.
