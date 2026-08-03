# 명령어

[English](Command) | [한국어](Command-ko)

기본 명령어는 `/eternalscript`이며 `/es`를 별칭으로 사용한다. 현재 관리
명령 트리는 OP 권한을 요구한다.

## 명령어 목록

| 명령어 | 결과 |
| --- | --- |
| `/es` | `/es status`와 동일 |
| `/es status` | 프로젝트 상태, 활성/디스크 소스 수, entry 수, 마지막 사용자 작업, 작업공간 상태, 다음 행동 하나를 표시 |
| `/es check` | 초기화·활성화 없이 전체 소스 snapshot을 컴파일 |
| `/es reload` | 전체 프로젝트를 컴파일하고 트랜잭션 방식으로 활성화 |
| `/es unload` | 전체 활성 프로젝트를 정지하고 제거 |
| `/es list` | 활성 `EternalScript` entry의 전체 클래스 이름을 표시 |
| `/es workspace` | 생성 작업공간 상태, 충돌, classpath 정보, IDE 새로고침 안내를 표시 |
| `/es workspace update` | 관리 작업공간 파일을 조정하고 런타임 의존성 정보를 갱신 |
| `/es config reload` | `config.yml`과 언어 catalog를 다시 읽고 작업공간 정보도 갱신 |
| `/es cache clear` | 컴파일된 프로젝트 cache를 삭제 |

이 명령어에는 `all`, `script`, 소스 경로 인자가 없다. 포함된 모든 `.kt`
파일이 하나의 Kotlin 프로젝트이므로 파일별 작업은 제공하지 않는다.

## 권장 사용 흐름

일반적인 편집과 활성화:

```text
/es check
/es reload
/es status
```

스크립트 동작을 의도적으로 모두 중지:

```text
/es unload
/es status
```

플러그인을 설치·제거·활성화·비활성화한 뒤 IntelliJ 갱신:

```text
/es workspace
/es workspace update
```

update가 변경된 파일을 보고하면 IntelliJ에서 Gradle 프로젝트를 새로고침한다.

## 피드백 동작

수락된 사용자 작업은 다음 순서로 표시된다.

1. 시작 메시지
2. 0개 이상의 진단 상세
3. 종료 결과 하나
4. 권장 다음 행동 하나

응답은 명령을 실행한 player, console, RCON 연결, command block 또는 다른
sender에게 직접 전달된다. 일반적인 명령 응답을 서버 로그에 중복 출력하지
않는다.

player에게는 매우 많은 진단 중 일부만 간결하게 보여준다. 잘린 경우 전체
상세는 서버 로그에 기록된다.

프로젝트를 변경하는 작업은 한 번에 하나만 실행된다. 다른 작업이 진행
중이면 동시에 실행하지 않고 프로젝트가 사용 중이라고 알린다.

## 결과 의미

### Check

- `PASSED`: 컴파일 성공. 생명주기 코드는 실행하지 않음.
- `FAILED`: 컴파일 실패. 진단을 수정한 뒤 다시 검사.
- `NO_SOURCES`: 포함된 소문자 `.kt` 소스가 없음.

### Reload

- 성공: 후보 generation이 활성화됨.
- 교체 전 실패: 현재 generation을 그대로 유지.
- 활성화 중 실패: 후보를 롤백하고 안전한 경우 이전 generation을 복구.

### Unload

`/es unload`만 활성 프로젝트를 의도적으로 제거한다. 모든 소스를
삭제하거나 제외한 뒤 `/es reload`를 실행해도 자동 unload하지 않는다.

## 서버 콘솔

서버 콘솔에서는 앞의 `/` 없이 같은 명령을 실행한다.

```text
es status
es check
es reload
```

Gradle 검사와 종료 코드는 [작업공간](Workspace-ko)을 참고한다.
