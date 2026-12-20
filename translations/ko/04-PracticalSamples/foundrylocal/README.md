# Foundry Local Spring Boot 튜토리얼

소형 언어 모델을 자신의 컴퓨터에서 실행하고 OpenAI와 호환되는
REST 엔드포인트를 Java 콘솔 애플리케이션에서 호출합니다. Azure 배포, Azure 로그인,
클라우드 API 키 또는 클라우드 추론은 사용하지 않습니다. **GPT-5.6 Luna는 Azure 전용이므로
Foundry Local 모델로 구성하지 마세요.**

## 버전 및 사전 요구 사항

| 구성 요소 | 버전 |
| --- | --- |
| Java | 21 이상 |
| Maven | 3.6.3 이상 |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (로컬 REST 서버) | 2.0.1 |
| Node.js (로컬 REST 서버) | 20 이상 |
| Foundry Local CLI (선택 사항, 별도 릴리스) | 0.10.3 프리뷰 |

Spring Boot는 Spring Framework, Jackson, JUnit 및 Maven 플러그인 버전을 관리합니다.
이 예제에서는 Spring AI가 아니라 OpenAI Java SDK를 직접 사용합니다. 사용되지 않는 이전
Spring AI 마일스톤 속성과 저장소는 제거되었습니다.

권장 시작 모델은 **Qwen 2.5 0.5B**, CPU 변형
`qwen2.5-0.5b-instruct-generic-cpu:4` (카탈로그에서 약 822 MB).
GPU 실행 공급자가 필요하지 않습니다. 지원되는 다른 소형 캐시 모델도
명시적으로 선택할 수 있습니다. 모델 및 런타임을 설치하려면 네트워크 연결이 필요하지만,
프롬프트와 추론은 로컬에서 이루어집니다. 필수적이지 않은 원격 분석을 사용 중지해도 Foundry Local은
최소한의 런타임 진단 정보를 출력할 수 있습니다.

이 샘플 디렉터리에서 다음 명령을 실행하세요.

## Java 빌드 및 테스트

```powershell
mvn clean verify
```

HTTP 계약 테스트는 임시 루프백 서버를 시작하고 실제
OpenAI Java SDK를 실행합니다. 요청 직렬화, 모델 검색, 명시적 모델
선택, 모호하거나 잘못된 모델 목록, HTTP 오류, 빈 응답,
로컬 전용 URL, 명령줄 오류 전파를 테스트합니다. 모델은 필요하지 않으며,
Maven 종속성 설치 외에는 네트워크 연결도 필요하지 않습니다. 실시간 테스트는 선택적으로 실행할 수 있습니다.

## 로컬 모델 시작

### 권장: 고정된 SDK 서버

네이티브 Foundry Local Java SDK는 없습니다. 작은 Node.js 헬퍼가
공식 SDK의 REST 서버를 호스팅하며, 애플리케이션과 채팅 요청은 Java로 처리됩니다.

고정된 런타임 종속성을 설치합니다:

```powershell
npm ci
```

Windows x64에서 SDK의 네이티브 설치 중 NuGet에 연결할 수 없다면 제공된
대체 방법을 사용하세요. 이 방법은 일치하는 공식 GitHub 런타임 아카이브를 다운로드하고,
릴리스의 SHA-256 다이제스트를 확인한 다음 네이티브 애드온 옆에 DLL을 배치합니다. 이 방법은
TLS 검증을 사용 중지하거나, 관리자 권한을 요구하거나, SDK 소스를 수정하지 않습니다.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

이 컴퓨터에 이미 캐시된 모델을 나열합니다:

```powershell
npm run start:foundry -- --list
```

처음 실행할 때 소형 CPU 모델 다운로드를 명시적으로 허용합니다:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

이후 실행에서는 `--download` 를 생략하여 캐시된 모델을 필수로 지정합니다:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

헬퍼는 일치하는 캐시 모델을 우선 사용하고, 별칭이나 정확한 변형 ID를 허용하며,
가 지정되지 않으면 모델이 없는 경우 실행을 거부합니다. 헬퍼는 `--download` 필요한 경우 선택한 모델의 실행 공급자만 등록합니다.
캐시된 GPU 변형에는 호환되는 실행 공급자 패키지와 드라이버가
여전히 필요할 수 있습니다.

포트 5273이 사용 중이면 사용 가능한 포트를 지정하는 `--port 0` 를 전달하세요. 준비되면 헬퍼가
`FOUNDRY_LOCAL_BASE_URL`, 정확한 `FOUNDRY_LOCAL_MODEL` ID 및 PID를 출력합니다.
출력된 엔드포인트를 Java에서 사용하세요. Java를 실행하는 동안 이 터미널을 열어 두세요.
**Ctrl+C** 를 누르면 REST 서버가 중지되고 모델이 해제됩니다.

기본 캐시 경로는 `~/.foundry/cache/models`입니다. 다음을 설정하면 `FOUNDRY_LOCAL_CACHE_DIR` 기존의 다른 캐시 경로를
사용할 수 있습니다. 로그와 헬퍼 상태는 이 샘플의 디렉터리에 기록됩니다.
`target/foundry-local` 를 실행하기 전에 헬퍼를 중지하세요. `mvn clean`.

### 선택 사항: Foundry Local CLI

CLI와 SDK는 서로 독립적으로 릴리스됩니다. CLI **0.10.3** 에는 SDK가 포함되어 있으며, **1.2.4**;
위의 헬퍼는 SDK **2.0.1**. 를 사용합니다. 최신 CLI를 설치해도 최신 언어 SDK가 설치되지는 않습니다.
자세한 내용은 [CLI 릴리스 정보를 참조하세요](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Windows에서 CLI가 없으면 사용자별 설치 명령을 사용하세요:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

또는 기존 설치를 업그레이드하세요:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x에서는 기존 `foundry service` 명령이 새 명령으로 대체됩니다: `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` 는 이미 다운로드된 모델이 필요합니다. 다운로드 `foundry model --help` 명령은
다운로드 명령을 확인하세요. 상태 출력에 표시된 실제 엔드포인트를 사용하세요. CLI는 별도로 지정하지 않으면
자동 할당 포트를 사용합니다. CLI와 SDK 헬퍼를 동일한 포트에서 시작하지 마세요.
완료되면:

```powershell
foundry server stop
```

## Java 애플리케이션 실행

두 번째 터미널에서 엔드포인트와 서버가 출력한 정확한 모델 ID를 설정하세요:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

또는 패키징된 애플리케이션을 실행하세요:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

단일 Java 진입점은 `com.example.Application`입니다. 이 프로그램은 선택된 엔드포인트, 실제 모델 ID, 프롬프트 및 생성된 응답을 출력한 다음 Spring
컨텍스트와 HTTP 클라이언트를 종료합니다. 추론에 실패하거나 응답 텍스트가 없으면
성공한 것처럼 보이는 대체 응답 대신
오류 종료 상태를 반환합니다.

### 구성

| 환경 변수 | 기본값 | 용도 |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | 다음을 포함한 루프백 HTTP 엔드포인트: `/v1` |
| `FOUNDRY_LOCAL_MODEL` | 비어 있음 | 정확한 모델 ID. 그렇지 않으면 광고된 모델이 하나뿐일 때 해당 모델을 선택합니다. |
| `FOUNDRY_LOCAL_PROMPT` | 로컬 모델에 관한 한 문장 질문 | 콘솔 실행기가 보내는 프롬프트 |

이에 해당하는 Spring 인수는 `--foundry.local.base-url=...`,
`--foundry.local.model=...`및 `--foundry.local.prompt=...`.
루프백 HTTP 엔드포인트만 허용됩니다. 원격/클라우드 엔드포인트, 포함된
자격 증명, 쿼리 문자열 및 `/v1` 가 없는 경로는 거부됩니다.

모델 설정을 비워 두려면 `/v1/models` 정확히 하나의 모델만 광고해야 합니다.
광고된 모델이 반드시 로드된 모델인 것은 아닙니다. 여러 모델이 광고되면
카탈로그 순서에 의존하지 말고 로드된 모델의 정확한 ID를 설정하세요.

요청은 `temperature=0`을 사용하며 출력 한도는 150토큰, 시간 제한은 120초이고
자동 재시도는 없습니다. `max_tokens` 요청 필드를 사용하는 것은 의도된 동작입니다. 이 필드는
Foundry Local REST 계약에서 지원되지만, OpenAI Java에서는 최신 클라우드 모델에 대해
해당 필드를 더 이상 사용하지 않도록 권장합니다. 모델 ID는 모델 자체의 주장에 따라 정해지는 것이 아니라
구성이나 검색 결과에서 가져옵니다.

## 실시간 검증

로컬 서버가 실행 중인 상태에서 선택적 실시간 테스트를 포함해 모든 테스트를 실행하세요.
엔드포인트의 포트를 서버가 출력한 값으로 바꾸세요. PowerShell에서는 점이 포함된
Maven 속성을 따옴표로 묶으세요:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

실시간 테스트는 `Application.main`를 호출하고 "프랑스의 수도는
파리입니다"라는 사실을 제공한 뒤 도시를 묻고, 실제로 생성된 텍스트가
`Paris`인지 확인합니다. HTTP 상태 코드의 성공 여부만 확인하는 것이 아니라 의미상 결과를 검사합니다.

이는 통합 검사이지 정확도 벤치마크가 아닙니다. 검증 과정에서 이
0.5B 모델은 별도의 "2 + 2" 질문에 `3` 라고 답했으며, Java와 직접적인
REST 요청 모두에서 같은 결과를 반환했습니다. 독립적인 검증 없이 산술이나 사실의 정확성을
신뢰하지 마세요. 계산에는 결정론적 도구를 사용하세요.

## 문제 해결

| 증상 | 확인 사항 |
| --- | --- |
| 연결 거부 | 준비 완료 메시지가 표시될 때까지 기다린 다음 출력된 포트와 `/v1` 경로를 사용하세요. |
| 여러 모델이 광고됨 | 를 설정해 `FOUNDRY_LOCAL_MODEL` 로드된 모델의 정확한 ID를 지정하세요. |
| 모델을 찾을 수 없음 | 를 사용하거나 `--list`를 사용하여 다운로드를 명시적으로 허용하세요. `--download`. |
| GPU 공급자가 실패하거나 멈춤 | 소형 CPU 모델을 사용하세요. 캐시된 GPU 모델에도 해당 공급자가 필요합니다. |
| CLI가 계속 실행 중임 `initializing` | 를 읽고 `foundry server logs --lines 80`데몬을 중지한 다음 SDK 헬퍼를 사용하세요. |
| NuGet TLS/다운로드 실패 | 네트워크 액세스를 해결하거나 위의 검증된 Windows x64 대체 방법을 사용하세요. TLS를 사용 중지하지 마세요. |
| 포트 사용 중 | 를 사용하고 `--port 0` 출력된 엔드포인트로 Java를 구성하세요. |
| 선택 항목이 없거나 텍스트가 비어 있음 | 앱은 의도적으로 실패 처리합니다. 모델 및 런타임 로그를 확인하세요. |

## 소스 및 참고 자료

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): 한 번 실행하는 Spring Boot 실행기.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): 형식이 지정된 검색 및 로컬 채팅 완성 기능.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP 계약, 실행기 및 실시간 테스트.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): 캐시 모델 선택 및 정리를 지원하는 공식 SDK REST 서버.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): 검증된 Windows x64 네이티브 런타임 대체 방법.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), 및 [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): 구성 및 종속성.
- [Foundry Local REST 통합](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 릴리스 및 마이그레이션 정보](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [4장: 실용적인 샘플](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**면책 조항**:
이 문서는 AI 번역 서비스 [Co-op Translator](https://github.com/Azure/co-op-translator)를 사용하여 번역되었습니다. 정확성을 기하기 위해 노력하고 있으나, 자동 번역은 오류나 부정확한 부분이 있을 수 있음을 유의하시기 바랍니다. 원본 문서의 원어본이 권위 있는 자료로 간주되어야 합니다. 중요한 정보의 경우, 전문가의 인간 번역을 권장합니다. 이 번역 사용으로 인해 발생하는 오해나 잘못된 해석에 대해 당사는 책임을 지지 않습니다.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->