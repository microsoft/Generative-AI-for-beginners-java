# Foundry Local Spring Boot 教學

在自己的電腦上執行小型語言模型，並從 Java 主控台應用程式呼叫其相容 OpenAI 的
REST 端點。無需部署至 Azure、登入 Azure、使用雲端 API 金鑰，亦不會使用雲端推論。
不會使用雲端推論。 **GPT-5.6 Luna 僅適用於 Azure；請勿
將其設定為 Foundry Local 模型.**

## 版本及先決條件

| 元件 | 版本 |
| --- | --- |
| Java | 21 或更新版本 |
| Maven | 3.6.3 或更新版本 |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (本機 REST 伺服器) | 2.0.1 |
| Node.js (本機 REST 伺服器) | 20 或更新版本 |
| Foundry Local CLI (可選，獨立版本) | 0.10.3 預覽版 |

Spring Boot 會管理 Spring Framework、Jackson、JUnit 及 Maven 外掛程式的版本。
此範例直接使用 OpenAI Java SDK，而非 Spring AI。舊有且未使用的
Spring AI 里程碑版本屬性及存放庫已移除。

建議使用的入門模型是 **Qwen 2.5 0.5B**, CPU 版本
`qwen2.5-0.5b-instruct-generic-cpu:4` (在目錄中約佔 822 MB).
這樣便無需 GPU 執行提供者。你亦可明確選擇其他受支援且已快取的小型模型。
安裝模型及執行階段需要網絡連線；提示和推論則會在本機進行。即使停用非必要遙測，
Foundry Local 仍可能會輸出精簡的執行階段診斷資訊。
Foundry Local 仍可能會輸出精簡的執行階段診斷資訊。

請在此範例目錄中執行以下命令。

## 建置及測試 Java

```powershell
mvn clean verify
```

HTTP 合約測試會啟動暫時性的 loopback 伺服器，並使用實際的
OpenAI Java SDK 進行測試。測試涵蓋請求序列化、模型探索、明確選擇模型、
含糊或格式錯誤的模型清單、HTTP 錯誤、空白回應、僅限本機的 URL，以及命令列錯誤傳遞。
除了安裝 Maven 相依項目外，測試不需要模型或網絡連線。即時測試須選擇執行。
即時測試須選擇執行。

## 啟動本機模型

### 建議：固定版本的 SDK 伺服器

Foundry Local 沒有原生 Java SDK。這個小型 Node.js 輔助程式會代管
官方 SDK 的 REST 伺服器；應用程式及聊天請求則仍以 Java 執行。

安裝固定版本的執行階段相依項目：

```powershell
npm ci
```

如果 Windows x64 在 SDK 原生安裝期間無法連線至 NuGet，請使用提供的
後備方案。它會下載相符的官方 GitHub 執行階段封存檔、驗證該
版本的 SHA-256 摘要，並將其 DLL 放到原生附加元件旁。它不會
停用 TLS 驗證、不需要提升權限，也不會修改 SDK 原始碼。

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

列出此電腦上已快取的模型：

```powershell
npm run start:foundry -- --list
```

首次執行時，請明確允許下載小型 CPU 模型：

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

之後再次執行時，省略 `--download` 即可要求使用已快取的模型：

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

輔助程式會優先使用相符的已快取模型，接受別名或確切的變體 ID，
並在未提供 `--download` 時拒絕使用不存在的模型。只有在需要執行提供者時，才會註冊
所選模型的執行提供者。已快取的 GPU 變體仍可能需要相容的執行提供者套件及驅動程式。
已快取的 GPU 變體仍可能需要相容的執行提供者套件及驅動程式。

如果連接埠 5273 已被佔用，請傳入 `--port 0` 以使用可用的連接埠。輔助程式就緒時會印出
`FOUNDRY_LOCAL_BASE_URL`、確切的 `FOUNDRY_LOCAL_MODEL` ID 及其 PID。
請在 Java 中使用列印出的端點。執行 Java 時，請保持此終端機開啟；
**Ctrl+C** 會停止 REST 伺服器並釋放模型。

預設快取位於 `~/.foundry/cache/models`。設定 `FOUNDRY_LOCAL_CACHE_DIR` 即可使用
其他現有快取。記錄及輔助程式狀態會寫入此範例的目錄。執行
`target/foundry-local` 前，請先停止輔助程式 `mvn clean`.

### 可選：Foundry Local CLI

CLI 和 SDK 的版本各自獨立：CLI **0.10.3** 隨附 SDK **1.2.4**;
上文的輔助程式使用 SDK **2.0.1**. 安裝最新 CLI 並不會安裝
最新的語言 SDK。請參閱 [CLI 版本說明](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

在 Windows 上，如果 CLI 不存在，請使用每位使用者的安裝命令：

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

或者升級現有安裝：

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x 以新命令取代舊有的 `foundry service` 命令 `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` 需要已有下載的模型。請查看 `foundry model --help` 下載命令。請使用狀態輸出中實際的端點；否則 CLI
預設會使用自動指派的連接埠。請勿在同一連接埠上同時啟動 CLI 和 SDK 輔助程式。完成後：
預設會使用自動指派的連接埠。請勿在同一連接埠上同時啟動 CLI 和 SDK 輔助程式。完成後：
完成後：

```powershell
foundry server stop
```

## 執行 Java 應用程式

在第二個終端機中，設定伺服器列印的端點及確切模型 ID：

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

或者執行已封裝的應用程式：

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

唯一的 Java 進入點是 `com.example.Application`。它會列印所選的
端點、實際模型 ID、提示及生成的回應，然後關閉 Spring
內容及 HTTP 用戶端。推論失敗或缺少回應文字時，會以失敗狀態結束，
而不會提供看似成功的佔位內容。

### 設定

| 環境變數 | 預設值 | 用途 |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Loopback HTTP 端點，包括 `/v1` |
| `FOUNDRY_LOCAL_MODEL` | 空白 | 確切模型 ID；否則選取唯一公布的模型 |
| `FOUNDRY_LOCAL_PROMPT` | 一個關於本機模型的單句問題 | 主控台執行程式傳送的提示 |

對應的 Spring 參數為 `--foundry.local.base-url=...`,
`--foundry.local.model=...`，以及 `--foundry.local.prompt=...`.
只接受 loopback HTTP 端點。遠端/雲端端點、內嵌
認證資料、查詢字串，以及不含 `/v1` 的路徑都會被拒絕。

只有在 `/v1/models` 恰好公布一個模型時，空白模型設定才會生效。
模型已公布，不代表它已載入。如果公布了多個模型，
請設定已載入模型的確切 ID，而不要依賴目錄排序。

請求使用 `temperature=0`、150 個 token 的輸出上限、120 秒逾時，且
不會自動重試。 `max_tokens` 這個請求欄位是刻意使用的：
Foundry Local REST 合約支援此欄位，雖然 OpenAI Java 已將其標示為
不建議用於較新的雲端模型。模型識別資訊來自設定或探索結果，
而非模型對自身的描述。

## 即時驗證

本機伺服器執行期間，請執行所有測試，包括選擇性執行的即時測試。
將端點的連接埠換成伺服器列印的數值。在 PowerShell 中，請為帶點號的
Maven 屬性加上引號：

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

即時測試會呼叫 `Application.main`，提供事實「法國的首都是巴黎」，並要求回答城市名稱，然後斷言實際生成的文字
是
`Paris`。它會檢查語意結果，而不只是 HTTP 狀態是否成功。

這是整合檢查，並非準確度基準測試。在驗證期間，此
0.5B 模型在另一個「2 + 2」提示中，透過 Java 及直接 REST `3` 都回答了
。未經獨立驗證前，請勿依賴它進行算術或事實判斷；計算請使用確定性工具。
計算請使用確定性工具。

## 疑難排解

| 症狀 | 檢查項目 |
| --- | --- |
| 連線遭拒 | 等待就緒訊息；使用列印出的連接埠及 `/v1` 路徑。 |
| 公布了多個模型 | 將 `FOUNDRY_LOCAL_MODEL` 設定為已載入模型的確切 ID。 |
| 找不到模型 | 使用 `--list`，或明確允許透過 `--download`. |
| GPU 提供者失敗或停滯 | 使用小型 CPU 模型。已快取的 GPU 模型仍需要其提供者。 |
| CLI 仍在執行 `initializing` | 查看 `foundry server logs --lines 80`；停止背景常駐程式並使用 SDK 輔助程式。 |
| NuGet TLS/下載失敗 | 修正網絡存取問題，或使用上文經驗證的 Windows x64 後備方案。請勿停用 TLS。 |
| 連接埠已被佔用 | 使用 `--port 0` ，並以列印出的端點設定 Java。 |
| 沒有選項或文字為空白 | 應用程式會刻意以失敗結束；請檢查模型及執行階段記錄。 |

## 原始碼及參考資料

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java)：一次性 Spring Boot 執行程式。
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java)：具型別的探索及本機聊天完成請求。
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java)：HTTP 合約、執行程式及即時測試。
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs)：使用已快取模型選擇及清理功能的官方 SDK REST 伺服器。
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1)：經驗證的 Windows x64 原生執行階段後備方案。
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)，以及 [package.json](../../../../04-PracticalSamples/foundrylocal/package.json)：設定及相依項目。
- [Foundry Local REST 整合](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 版本及遷移說明](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [第 04 章：實用範例](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
本文件由 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 翻譯而成。雖然我們致力於確保準確性，但請注意，機器自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應被視為權威來源。對於重要資訊，建議進行專業人工翻譯。我們不對因使用本翻譯而產生的任何誤解或誤釋承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->