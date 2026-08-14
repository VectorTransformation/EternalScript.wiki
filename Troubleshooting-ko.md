# 문제 해결

[English](Troubleshooting) | [한국어](Troubleshooting-ko)

## 일반 결과

| 증상 또는 상태 | 의미 | 조치 |
| --- | --- | --- |
| `NO_CHANGE` | disk와 활성 source chain이 같음 | 조치 불필요. 강제 재생성이 필요할 때만 `/es compile` 사용 |
| `BUSY` | 다른 mutation을 컴파일 또는 적용 중 | 종료 메시지가 올 때까지 대기 |
| `NOT_FOUND` | 요청한 논리 소스가 없음 | `/es list`와 disk 경로 확인 |
| `INVALID_PATH` | 절대 경로, traversal, 역슬래시 또는 잘못된 확장자 | `combat/a.eternal.kts` 같은 정규화 경로 사용 |
| compile 단계 `FAILED` | Kotlin 진단이 후보를 거부 | 보고된 source, line, column을 수정. 기존 generation은 계속 동작 |
| evaluate/activate 단계 `FAILED` | 최상위 코드, 등록 또는 `onLoad` 실패 | 진단을 수정하고 log의 rollback 상태 확인 |
| `CANCELLED` | `clear`, config reload 또는 shutdown이 늦은 결과를 무효화 | engine이 ready일 때만 다시 접수 |
| `DISABLED` | 플러그인이 종료 중이거나 이미 비활성 | API 호출 전에 EternalScript 활성화 또는 재시작 |

## 스크립트가 검색되지 않음

- 확장자는 정확히 소문자 `.eternal.kts`여야 한다.
- 의도적으로 비활성화한 경우가 아니라면 어느 path segment도 `-`로 시작하면 안 된다.
- `config.yml`의 `scripts` root를 확인한다.
- 실제 root prefix를 빼고 `/es load "logical/path.eternal.kts"`를 사용한다.

## Import 또는 class를 찾지 못함

명시 import는 뒤쪽으로만 공유되므로 import 파일이 사용 파일보다 먼저
정렬되어야 한다. plugin을 추가·제거·활성화·비활성화하거나 `libs`를 바꾼 뒤
`/es config`를 실행한다. 다음 작업에서 compilation environment를 다시 만든다.

default import 두 개의 simple name이 같다면 앞 스크립트에 원하는 명시
import를 넣고 안정적인 경로 순서를 사용한다.

## 실패 뒤에도 기존 generation이 동작함

컴파일 실패에서는 정상 동작이다. 후보 suffix 컴파일이 끝나기 전에는 기존
lifecycle hook을 호출하지 않는다. 이후 단계 실패는 후보를 정리하고 메모리
rollback을 실행한다. 성능 log에는 `compiled`, `reusedPrefix`, `cache`,
`compileMs`, `evalMs`, `activateMs`, `rollback`이 기록된다.

## Command 등록 실패

command 이름 또는 alias가 다른 script나 서버 command와 충돌한다. 이름을
바꾸거나 기존 owner를 unload한다. EternalScript는 rollback 전에 모든 부분
후보 등록을 제거하므로 반복 reload로 중복이 생기면 안 된다.

## 시작 cache를 사용하지 않음

cache가 없거나 유효하지 않아도 오류가 아니다. source, classpath, plugin 또는
Kotlin 버전, compiler option 변경과 손상은 cold compile로 전환한다.
`scripts-v2`만 읽는다. cache directory 직접 삭제는 문제 해결 때만 사용하며
일반 무효화는 자동이다.

## 외부 플러그인에서 `EternalScriptApi`를 찾지 못함

세 경계를 모두 확인한다.

1. 사용하는 프로젝트가 EternalScript JAR를 `compileOnly`로 가지고 있다.
2. `paper-plugin.yml`에 `join-classpath: true`인 필수 server dependency가 있다.
3. `EternalScriptApi.get()`을 호출하기 전에 EternalScript가 활성화되어 있다.

전체 예제는 [외부 플러그인 연동](Plugin-Integration-ko)을 참고한다.
