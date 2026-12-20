# Foundry Local Spring Boot 教學

在自己的電腦上執行小型語言模型，並從 Java 主控台應用程式呼叫其相容於 OpenAI 的
REST 端點。不需要部署至 Azure、登入 Azure、使用雲端 API 金鑰，
也不會使用雲端推論。 **GPT-5.6 Luna 僅適用於 Azure；請勿
將其設定為 Foundry Local 模型.**

## 版本與先決條件

| 元件 | 版本 |
| --- | --- |
| Java | 21 或更新版本 |
| Maven | 3.6.3 或更新版本 |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (本機 REST 伺服器) | 2.0.1 |
| Node.js (本機 REST 伺服器) | 20 或更新版本 |
| Foundry Local CLI (選用，獨立發行) | 0.10.3 預覽版 |

Spring Boot 會管理 Spring Framework、Jackson、JUnit 和 Maven 外掛程式的版本。
此範例直接使用 OpenAI Java SDK，而非 Spring AI。已移除舊有且未使用的
Spring AI 里程碑版本屬性與存放庫。

建議使用的入門模型是 **Qwen 2.5 0.5B**, CPU 版本
`qwen2.5-0.5b-instruct-generic-cpu:4` (目錄中約為 822 MB).
此模型不需要 GPU 執行提供者。也可以明確選擇其他受支援且已快取的小型模型。
模型與執行階段的安裝需要網路存取；提示詞與推論會在本機進行。
即使停用非必要的遙測，Foundry Local 仍可能輸出最基本的執行階段
診斷資訊。

請在此範例目錄中執行下列命令。

## 建置與測試 Java

```powershell
mvn clean verify
```

HTTP 契約測試會啟動暫時性的迴路本機伺服器，並測試實際的
OpenAI Java SDK。測試涵蓋要求序列化、模型探索、明確的模型選取、
模糊或格式錯誤的模型清單、HTTP 失敗、空白回應、僅限本機的 URL，
以及命令列失敗的傳遞。除了安裝 Maven 相依項目外，不需要模型或網路
存取。即時測試為選擇性執行。

## 啟動本機模型

### 建議方式：固定版本的 SDK 伺服器

沒有原生的 Foundry Local Java SDK。這個小型 Node.js 輔助程式會代管
官方 SDK 的 REST 伺服器；應用程式與聊天要求仍使用 Java。

安裝固定版本的執行階段相依項目：

```powershell
npm ci
```

如果 Windows x64 在 SDK 原生安裝期間無法連線至 NuGet，請使用隨附的
備援方案。它會下載相符的官方 GitHub 執行階段封存檔、驗證發行版本的
SHA-256 摘要，並將其 DLL 暫存於原生附加元件旁邊。它不會
停用 TLS 驗證、不需要提升權限，也不會修改 SDK 原始碼。

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

列出此電腦上已快取的模型：

```powershell
npm run start:foundry -- --list
```

第一次執行時，請明確允許下載小型 CPU 模型：

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

之後再次執行時，省略 `--download` 即可要求使用已快取的模型：

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

輔助程式會優先使用相符的已快取模型、接受別名或確切的變體 ID，
並在未提供 `--download` 時拒絕使用不存在的模型。若需要執行提供者，程式只會註冊
所選模型的執行提供者。已快取的 GPU 變體仍可能需要相容的執行提供者套件
與驅動程式。

如果連接埠 5273 已被占用，請傳入 `--port 0` 以使用可用的連接埠。輔助程式就緒時會印出
`FOUNDRY_LOCAL_BASE_URL`、確切的 `FOUNDRY_LOCAL_MODEL` ID 和其 PID。
在 Java 中使用列印出的端點。執行 Java 時，請保持此終端機開啟；
**Ctrl+C** 會停止 REST 伺服器並釋放模型。

預設快取位於 `~/.foundry/cache/models`。設定 `FOUNDRY_LOCAL_CACHE_DIR` 即可使用
其他既有快取。記錄與輔助程式狀態會寫入此範例的目錄。執行前請先停止輔助程式
`target/foundry-local` 再執行 `mvn clean`.

### 選用：Foundry Local CLI

CLI 與 SDK 各自獨立發行：CLI **0.10.3** 隨附 SDK **1.2.4**;
上述輔助程式使用 SDK **2.0.1**. 安裝最新版 CLI 並不會安裝
最新版語言 SDK。請參閱 [CLI 發行說明](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

在 Windows 上，如果尚未安裝 CLI，請使用每位使用者的安裝命令：

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

或者升級現有安裝：

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x 以新命令取代舊有的 `foundry service` 命令： `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` 需要已下載的模型。請查看 `foundry model --help` 以取得
下載命令。請使用狀態輸出中的實際端點；否則 CLI 會
預設使用自動指派的連接埠。請勿讓 CLI 與 SDK 輔助程式使用同一個連接埠。完成後：
停止 CLI：

```powershell
foundry server stop
```

## 執行 Java 應用程式

在第二個終端機中，設定伺服器列印出的端點與確切模型 ID：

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
端點、實際模型 ID、提示詞與生成的回應，接著關閉 Spring
內容和 HTTP 用戶端。如果推論失敗或缺少回應文字，程式會以失敗狀態結束，
而不是傳回看似成功的預設內容。

### 設定

| 環境變數 | 預設值 | 用途 |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | 迴路本機 HTTP 端點，包含 `/v1` |
| `FOUNDRY_LOCAL_MODEL` | 空白 | 確切的模型 ID；否則選取唯一公布的模型 |
| `FOUNDRY_LOCAL_PROMPT` | 關於本機模型的一句話問題 | 主控台執行器傳送的提示詞 |

相等的 Spring 引數為 `--foundry.local.base-url=...`,
`--foundry.local.model=...`和 `--foundry.local.prompt=...`.
只接受迴路本機 HTTP 端點。遠端/雲端端點、內嵌
認證資料、查詢字串，以及不含 `/v1` 的路徑都會遭到拒絕。

只有在 `/v1/models` 恰好公布一個模型時，模型設定才可以留空。
已公布的模型不一定已載入。如果公布了多個模型，
請設定已載入模型的確切 ID，而不要依賴目錄排序。

要求使用 `temperature=0`、150 個 token 的輸出上限、120 秒逾時，且
不會自動重試。 `max_tokens` 要求欄位是刻意設定的：
Foundry Local REST 契約支援此欄位，但 OpenAI Java 已將此欄位標示為
不建議用於較新的雲端模型。模型身分來自設定或探索結果，
而非模型對自身的宣稱。

## 即時驗證

本機伺服器執行時，請執行所有測試，包括選擇性即時測試。
將端點的連接埠替換為伺服器列印出的值。在 PowerShell 中，請將含點號的
Maven 屬性加上引號：

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

即時測試會呼叫 `Application.main`，提供事實「法國的首都是巴黎」，
並詢問城市名稱，接著驗證實際生成的文字是
`Paris`。它會檢查語意結果，而不只是 HTTP 狀態是否成功。

這是整合檢查，不是準確度基準測試。在驗證期間，這個
0.5B 模型透過 Java 和直接的 `3` REST，對另一個「2 + 2」提示詞都回答了
。若未經獨立驗證，請勿依賴它進行算術或確保事實準確；計算請使用確定性工具。
計算請使用確定性工具。

## 疑難排解

| 症狀 | 檢查項目 |
| --- | --- |
| 連線遭拒 | 等待就緒訊息；使用列印出的連接埠與 `/v1` 路徑。 |
| 公布了多個模型 | 將 `FOUNDRY_LOCAL_MODEL` 設為已載入模型的確切 ID。 |
| 找不到模型 | 使用 `--list`，或明確允許下載，方法是使用 `--download`. |
| GPU 提供者失敗或停滯 | 使用小型 CPU 模型。已快取的 GPU 模型仍需要其提供者。 |
| CLI 仍在執行 `initializing` | 查看 `foundry server logs --lines 80`；停止背景服務並使用 SDK 輔助程式。 |
| NuGet TLS/下載失敗 | 修正網路存取問題，或使用上述經驗證的 Windows x64 備援方案。請勿停用 TLS。 |
| 連接埠已被占用 | 使用 `--port 0` 並使用列印出的端點設定 Java。 |
| 沒有選項或文字空白 | 應用程式會刻意以失敗狀態結束；請檢查模型與執行階段記錄。 |

## 原始碼與參考資料

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java)：單次執行的 Spring Boot 執行器。
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java)：具型別的探索與本機聊天完成。
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java)：HTTP 契約、執行器與即時測試。
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs)：官方 SDK REST 伺服器，支援已快取模型的選取與清理。
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1)：經驗證的 Windows x64 原生執行階段備援方案。
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)，以及 [package.json](../../../../04-PracticalSamples/foundrylocal/package.json)：設定與相依項目。
- [Foundry Local REST 整合](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 發行資訊與移轉說明](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [第 04 章：實作範例](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責聲明**：
此文件已使用 AI 翻譯服務 [Co-op Translator](https://github.com/Azure/co-op-translator) 進行翻譯。雖然我們努力追求準確性，但請注意自動翻譯可能包含錯誤或不準確之處。原始文件的母語版本應視為權威來源。對於關鍵資訊，建議採用專業人工翻譯。我們不對因使用此翻譯所產生的任何誤解或誤譯承擔責任。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->