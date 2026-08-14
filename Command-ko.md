# 명령어

[English](Command) | [한국어](Command-ko)

기본 명령어는 `/eternalscript`이며 `/es`를 alias로 사용한다. 현재 command
tree는 OP 권한을 요구한다.

## 명령어 목록

| 명령어 | 동작 |
| --- | --- |
| `/es compile` | compiler/evaluator generation 전체를 강제로 다시 생성 |
| `/es load "path.eternal.kts"` | 논리 경로 하나를 load 또는 교체하고 dependent suffix를 다시 생성 |
| `/es unload "path.eternal.kts"` | 논리 경로 하나를 제거하고 dependent suffix를 다시 생성 |
| `/es clear` | 모든 스크립트를 즉시 unload하고 늦은 결과를 무효화 |
| `/es config` | `config.yml`과 언어 파일을 다시 읽고 compilation environment를 무효화 |
| `/es list` | 정렬된 활성 논리 경로를 표시 |

`call`, `check`, `status`, `workspace`, cache 관리 하위 명령은 없다.

## 논리 경로

경로는 설정한 script root를 기준으로 한다.

```text
plugins/EternalScript/scripts/combat/a.eternal.kts
                           -> combat/a.eternal.kts
```

경로는 `/`를 사용하고 `.eternal.kts`로 끝나며 정규화되어 있어야 한다.
절대 경로, drive prefix, `.` 또는 `..` segment, 역슬래시, 다른 확장자는
거부한다.

## 백그라운드 작업

컴파일이 백그라운드에서 계속되면 `compile`, `load`, `unload`는 접수 직후
반환한다. 메인 스레드가 결과를 처리하면 최종 성공, 변경 없음, 실패 또는
취소 메시지를 보낸다. 컴파일 중에도 현재 generation은 계속 동작한다.

일반 mutation은 한 번에 하나만 접수한다. 추가 요청에는 busy 메시지를
보낸다. `clear`는 즉시 실행하면서 pending 또는 늦은 compiler 결과를
무효화한다. `config`도 compilation environment를 무효화한다.

## 일반 사용 흐름

전체 강제 컴파일:

```text
/es compile
/es list
```

변경 경로 하나와 suffix 적용:

```text
/es load "combat/a.eternal.kts"
```

활성 경로 하나 제거:

```text
/es unload "combat/a.eternal.kts"
```

서버 콘솔에서는 앞의 `/` 없이 같은 명령을 사용한다.
