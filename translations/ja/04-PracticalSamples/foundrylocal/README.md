# Foundry Local Spring Boot チュートリアル

小型言語モデルを自分のマシン上で実行し、OpenAI互換の
RESTエンドポイントをJavaコンソールアプリケーションから呼び出します。Azureへのデプロイ、Azureへのサインイン、
クラウドAPIキー、クラウドでの推論は必要ありません。 **GPT-5.6 LunaはAzure専用です。
Foundry Localモデルとして構成しないでください.**

## バージョンと前提条件

| コンポーネント | バージョン |
| --- | --- |
| Java | 21以降 |
| Maven | 3.6.3以降 |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (ローカルRESTサーバー) | 2.0.1 |
| Node.js (ローカルRESTサーバー) | 20以降 |
| Foundry Local CLI (任意、別リリース) | 0.10.3 プレビュー |

Spring BootはSpring Framework、Jackson、JUnit、Mavenプラグインのバージョンを管理します。
この例ではSpring AIではなく、OpenAI Java SDKを直接使用します。以前使用されていた
未使用のSpring AIマイルストーンプロパティとリポジトリは削除されています。

推奨されるスターターモデルは **Qwen 2.5 0.5B**, CPU版
`qwen2.5-0.5b-instruct-generic-cpu:4` (カタログ上で約822 MB).
GPU実行プロバイダーが不要です。サポート対象で、キャッシュ済みの他の小型モデルも
明示的に選択できます。モデルとランタイムのインストールにはネットワークアクセスが必要ですが、
プロンプトと推論はローカルに留まります。不要なテレメトリを無効にしていても、Foundry Localは
最小限のランタイム診断情報を出力する場合があります。

このサンプルのディレクトリから次のコマンドを実行してください。

## Javaのビルドとテスト

```powershell
mvn clean verify
```

HTTPコントラクトテストでは、一時的なループバックサーバーを起動し、実際の
OpenAI Java SDKを使用します。リクエストのシリアライズ、モデルの検出、モデルの明示的な
選択、曖昧または不正なモデル一覧、HTTPエラー、空の応答、ローカル限定URL、
コマンドラインでのエラー伝播を検証します。モデルは不要で、
Maven依存関係のインストール以外にネットワークアクセスも必要ありません。ライブテストはオプトインです。

## ローカルモデルを起動する

### 推奨：バージョンを固定したSDKサーバー

Foundry LocalのネイティブJava SDKはありません。小さなNode.jsヘルパーが
公式SDKのRESTサーバーをホストします。アプリケーションとチャットリクエストはJavaのままです。

バージョンを固定したランタイム依存関係をインストールします。

```powershell
npm ci
```

Windows x64でSDKのネイティブインストール時にNuGetへ接続できない場合は、付属の
フォールバックを使用してください。対応する公式GitHubランタイムアーカイブをダウンロードし、
リリースのSHA-256ダイジェストを検証して、ネイティブアドオンの隣にDLLを配置します。
TLS検証を無効にしたり、昇格した権限を要求したり、SDKソースを変更したりすることはありません。

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

このマシンにすでにキャッシュされているモデルを一覧表示します。

```powershell
npm run start:foundry -- --list
```

初回実行時は、小型CPUモデルのダウンロードを明示的に許可してください。

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

次回以降の実行では、 `--download` を省略して、キャッシュ済みのモデルを必須にします。

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

ヘルパーは一致するキャッシュ済みモデルを優先し、エイリアスまたは正確なバリアントIDを受け付けます。
また、`--download` が指定されていない場合、モデルが見つからなければ処理を拒否し、登録するのは
選択したモデルの実行プロバイダーのみを登録します。キャッシュ済みのGPUバリアントには、
互換性のある実行プロバイダーパッケージとドライバーが必要な場合があります。

ポート5273が使用中の場合は、 `--port 0` 利用可能なポートを指定してください。ヘルパーは準備が整うと
`FOUNDRY_LOCAL_BASE_URL`、正確な `FOUNDRY_LOCAL_MODEL` IDとPIDを出力します。
出力されたエンドポイントをJavaで使用します。Javaの実行中はこのターミナルを開いたままにしてください。
**Ctrl+C** を押すとRESTサーバーが停止し、モデルが解放されます。

デフォルトのキャッシュは `~/.foundry/cache/models`です。 `FOUNDRY_LOCAL_CACHE_DIR` を設定すると、
別の既存キャッシュを使用できます。ログとヘルパーの状態は、このサンプルの
`target/foundry-local` ディレクトリに書き込まれます。実行前にヘルパーを停止してください。 `mvn clean`.

### 任意：Foundry Local CLI

CLIとSDKは別々のリリースです。CLI **0.10.3** にはSDKがバンドルされています。 **1.2.4**;
上記のヘルパーはSDK **2.0.1**. を使用します。最新のCLIをインストールしても、
最新の言語SDKはインストールされません。 [CLIのリリースノートを参照してください](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

WindowsでCLIが見つからない場合は、ユーザーごとのインストールコマンドを使用してください。

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

または、既存のインストールをアップグレードします。

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.xでは、以前の `foundry service` コマンドが置き換えられています。 `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` にはダウンロード済みのモデルが必要です。 `foundry model --help` ダウンロードコマンドについては
ダウンロード コマンドのみです。ステータス出力に表示される実際のエンドポイントを使用してください。そうしないと、CLI は
ポートが自動的に割り当てられます。CLIとSDKヘルパーを同じポートで起動しないでください。
終了したら、次を実行します。

```powershell
foundry server stop
```

## Javaアプリケーションを実行する

別のターミナルで、サーバーが出力したエンドポイントと正確なモデルIDを設定します。

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

または、パッケージ化されたアプリケーションを実行します。

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Javaのエントリーポイントは `com.example.Application`だけです。選択されたエンドポイント、実際のモデルID、プロンプト、生成された応答を出力し、その後Spring
コンテキストとHTTPクライアントを閉じます。推論に失敗した場合や応答テキストがない場合は、
成功したように見せかけたプレースホルダーを返すのではなく、
失敗終了します。

### 構成

| 環境変数 | デフォルト | 用途 |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | ループバックHTTPエンドポイント（以下を含む） `/v1` |
| `FOUNDRY_LOCAL_MODEL` | 空 | 正確なモデルID。指定がない場合は、公開されているモデルが1つだけならそれを選択 |
| `FOUNDRY_LOCAL_PROMPT` | ローカルモデルに関する一文の質問 | コンソールランナーが送信するプロンプト |

同等のSpring引数は `--foundry.local.base-url=...`,
`--foundry.local.model=...`と `--foundry.local.prompt=...`.
ループバックHTTPエンドポイントのみが許可されます。リモートの/クラウドエンドポイント、埋め込み
認証情報、クエリ文字列、および `/v1` を含まないパスは拒否されます。

モデル設定が空でも機能するのは、 `/v1/models` がモデルを1つだけ公開している場合に限ります。
モデルが公開されていても、必ずしも読み込み済みとは限りません。複数のモデルが公開されている場合は、
カタログの順序に頼らず、読み込み済みの正確なIDを設定してください。

リクエストでは `temperature=0`、出力上限150トークン、タイムアウト120秒を使用し、
自動再試行は行いません。 `max_tokens` リクエストフィールドを意図的に使用しています。
Foundry Local RESTコントラクトでサポートされていますが、OpenAI Javaでは
新しいクラウドモデル向けにこのフィールドが非推奨になっています。モデルの識別情報は、
モデル自身の主張ではなく、構成または検出によって決まります。

## ライブ検証

ローカルサーバーを起動した状態で、オプトインのライブテストを含むすべてのテストを実行します。
エンドポイントのポートをサーバーが出力した値に置き換えてください。PowerShellでは、ドットを含む
Mavenプロパティを引用符で囲みます。

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

ライブテストでは `Application.main`を呼び出し、「フランスの首都はパリです」という情報を与え、
都市名を尋ねて、実際に生成されたテキストが
`Paris`であることを検証します。HTTPステータスが成功したかどうかだけでなく、意味上の結果を確認します。

これは精度ベンチマークではなく、統合チェックです。検証時には、この
0.5Bモデルは別の「2 + 2」というプロンプトに対し、 `3` Javaと直接のREST呼び出しの両方で
REST。独立した検証なしに、算術や事実の正確性について信頼しないでください。
計算には決定論的なツールを使用してください。

## トラブルシューティング

| 症状 | 確認事項 |
| --- | --- |
| 接続が拒否される | 準備完了メッセージを待ち、出力されたポートと `/v1` パスを使用してください。 |
| 複数のモデルが公開されている | を `FOUNDRY_LOCAL_MODEL` 読み込み済みモデルの正確なIDに設定してください。 |
| モデルが見つからない | を使用するか、 `--list`でダウンロードを明示的に許可してください。 `--download`. |
| GPUプロバイダーが失敗する、または停止する | 小型CPUモデルを使用してください。キャッシュ済みのGPUモデルにも、そのプロバイダーが必要です。 |
| CLIが引き続き `initializing` | のままになる `foundry server logs --lines 80`を確認してください。デーモンを停止し、SDKヘルパーを使用してください。 |
| NuGetのTLS/ダウンロードエラー | ネットワークアクセスを修正するか、上記の検証済みWindows x64フォールバックを使用してください。TLSを無効にしないでください。 |
| ポートが使用中 | を使用し、Javaに出力されたエンドポイントを設定してください。 `--port 0` を使用し、Javaに出力されたエンドポイントを設定してください。 |
| 選択肢がない、またはテキストが空 | アプリは意図的に失敗します。モデルとランタイムのログを確認してください。 |

## ソースと参考資料

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java)：一度だけ実行するSpring Bootランナー。
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java)：型付きモデル検出とローカルチャット補完。
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java)：HTTPコントラクト、ランナー、ライブテスト。
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs)：キャッシュ済みモデルの選択とクリーンアップに対応した公式SDK RESTサーバー。
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1)：検証済みのWindows x64ネイティブランタイム用フォールバック。
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)、および [package.json](../../../../04-PracticalSamples/foundrylocal/package.json)：構成と依存関係。
- [Foundry Local REST統合](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1リリースと移行ノート](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [第04章：実践サンプル](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->