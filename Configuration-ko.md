# 설정

[English](Configuration) | [한국어](Configuration-ko)

EternalScript는 `plugins/EternalScript/config.yml`을 만들고 설정을 다시 읽을
때 빠진 key를 채운다.

```yaml
class-loader: EternalScript
debug: true
libs:
  - EternalScript/libs
scripts:
  - EternalScript/scripts
metrics: true
lang: en_US
```

## Key

| Key | 의미 |
| --- | --- |
| `class-loader` | evaluator base로 사용할 플러그인 classloader. 기본값은 EternalScript |
| `debug` | debug 중심 플러그인 출력을 활성화 |
| `libs` | script compilation에 포함할 JAR 또는 class directory root |
| `scripts` | `.eternal.kts` 파일을 재귀 검색할 root |
| `metrics` | bStats metrics 활성화 |
| `lang` | `plugins/EternalScript/lang` 아래 message catalog 이름 |

`libs`와 `scripts` 값은 서버 `plugins` 디렉터리를 기준으로 해석한다. 예를
들어 `EternalScript/scripts`는 `plugins/EternalScript/scripts`가 된다.

검색된 각 plugin classloader와 설정한 library root가 compilation classpath에
포함된다. class 이름을 정렬하고 중복 제거한 뒤 환경 공유 default import를
만든다. EternalScript 자체 내부 class는 제외하고 공개 script DSL type만
default import로 노출한다.

파일을 수정한 뒤 `/es config`를 실행한다. 이 명령은 설정과 언어 데이터를
다시 읽고 compilation-environment epoch를 증가시키며 이전 환경에서 만들어진
늦은 결과를 버린다. 활성 스크립트는 다음 교체 또는 clear까지 유지된다.

## Cache

버전 2 cache 위치는 다음과 같다.

```text
plugins/EternalScript/cache/scripts-v2
```

이 cache는 시작할 때만 읽는다. 성공한 전체 generation은 비동기로 게시한다.
소스, plugin artifact, Kotlin/Java 버전, compiler option, default import 또는
classpath가 바뀌면 다른 cache key를 사용한다. cache가 없거나 v1, 오래된 값,
손상된 값이어도 무시하고 cold compilation으로 정상 동작한다.
