# EternalScript

[English](Home) | [한국어](Home-ko)

EternalScript 2.0은 Paper용 Kotlin Scripting 런타임이다. `.eternal.kts`로
끝나는 파일들이 경로순 REPL chain 하나를 구성한다. 뒤 파일은 모든 앞
파일에서 선언한 import, 변수, 클래스, 함수를 직접 사용할 수 있다.

## 요구 사항

- Java 25
- Paper 26.2
- EternalScript 2.0.0

Folia는 지원하지 않는다.

## 첫 스크립트

플러그인 JAR를 설치하고 Paper를 한 번 시작한 뒤
`plugins/EternalScript/scripts/hello.eternal.kts`를 편집한다.

```kotlin
onLoad {
    Bukkit.broadcastMessage("Hello from EternalScript")
}

on<PlayerJoinEvent> { event ->
    event.player.sendMessage("Welcome, ${event.player.name}")
}
```

스크립트에는 file annotation, wrapper class, Gradle 프로젝트, API 의존성이
필요 없다. `/es compile`로 변경을 적용하거나 `/es load`로 논리 경로 하나와
그 뒤 suffix만 갱신한다.

## 핵심 동작

- 소문자 `.eternal.kts` 파일만 검색한다.
- 이름이 `-`로 시작하는 파일이나 디렉터리는 무시한다.
- 논리 경로에서는 `plugins/EternalScript/scripts/`를 빼고 `/`를 사용한다.
- 명시 import와 환경 default import가 chain 전체에 공유된다.
- 전체 스크립트 DSL은 `onLoad`, `onUnload`, `on<T>`, `command`다.
- 컴파일 중에도 현재 generation은 계속 동작한다.
- 컴파일 실패는 현재 generation을 보존하고 이후 단계 실패는 rollback을 시도한다.
- 성공한 전체 generation은 `scripts-v2` 시작 cache를 사용한다.

## 다음 문서

- [시작하기](Getting-Started-ko)
- [스크립트 API](Script-ko)
- [명령어](Command-ko)
- [설정](Configuration-ko)
- [외부 플러그인 API](Plugin-Integration-ko)
- [버전 2 이전](Migration-ko)
- [문제 해결](Troubleshooting-ko)
