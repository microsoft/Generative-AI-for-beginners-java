# Foundry Local Spring Boot ਟਿਊਟੋਰਿਅਲ

ਆਪਣੀ ਮਸ਼ੀਨ ਉੱਤੇ ਇੱਕ ਛੋਟਾ ਭਾਸ਼ਾ ਮਾਡਲ ਚਲਾਓ ਅਤੇ ਇਸਦੇ OpenAI-ਅਨੁਕੂਲ
REST ਐਂਡਪੌਇੰਟ ਨੂੰ Java ਕੰਸੋਲ ਐਪਲੀਕੇਸ਼ਨ ਤੋਂ ਕਾਲ ਕਰੋ। Azure ਡਿਪਲੌਇਮੈਂਟ, Azure ਸਾਈਨ-ਇਨ,
ਕਲਾਊਡ API ਕੁੰਜੀ ਜਾਂ ਕਲਾਊਡ ਇਨਫ਼ਰੈਂਸ ਦੀ ਵਰਤੋਂ ਨਹੀਂ ਕੀਤੀ ਜਾਂਦੀ। **GPT-5.6 Luna ਸਿਰਫ਼ Azure ਉੱਤੇ ਉਪਲਬਧ ਹੈ; ਇਸਨੂੰ
Foundry Local ਮਾਡਲ ਵਜੋਂ ਕੌਂਫ਼ਿਗਰ ਨਾ ਕਰੋ.**

## ਵਰਜਨ ਅਤੇ ਪੂਰਵ-ਲੋੜਾਂ

| ਕੰਪੋਨੈਂਟ | ਵਰਜਨ |
| --- | --- |
| Java | 21 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ |
| Maven | 3.6.3 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (ਸਥਾਨਕ REST ਸਰਵਰ) | 2.0.1 |
| Node.js (ਸਥਾਨਕ REST ਸਰਵਰ) | 20 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ |
| Foundry Local CLI (ਵਿਕਲਪਿਕ, ਵੱਖਰੀ ਰਿਲੀਜ਼) | 0.10.3 ਪ੍ਰੀਵਿਊ |

Spring Boot, Spring Framework, Jackson, JUnit ਅਤੇ Maven ਪਲੱਗਇਨ ਦੇ ਵਰਜਨਾਂ ਦਾ ਪ੍ਰਬੰਧ ਕਰਦਾ ਹੈ।
ਇਹ ਉਦਾਹਰਨ ਸਿੱਧੇ OpenAI Java SDK ਦੀ ਵਰਤੋਂ ਕਰਦੀ ਹੈ, Spring AI ਦੀ ਨਹੀਂ। ਪੁਰਾਣੀ, ਨਾ-ਵਰਤੀ ਜਾਂਦੀ
Spring AI ਮਾਈਲਸਟੋਨ ਪ੍ਰਾਪਰਟੀ ਅਤੇ ਰਿਪੋਜ਼ਟਰੀ ਹਟਾ ਦਿੱਤੇ ਗਏ ਹਨ।

ਸਿਫ਼ਾਰਸ਼ ਕੀਤਾ ਸ਼ੁਰੂਆਤੀ ਮਾਡਲ ਹੈ **Qwen 2.5 0.5B**, CPU ਰੂਪ
`qwen2.5-0.5b-instruct-generic-cpu:4` (ਕੈਟਾਲੌਗ ਵਿੱਚ ਲਗਭਗ 822 MB).
ਇਸ ਲਈ GPU ਐਗਜ਼ਿਕਿਊਸ਼ਨ ਪ੍ਰੋਵਾਈਡਰਾਂ ਦੀ ਲੋੜ ਨਹੀਂ ਪੈਂਦੀ। ਹੋਰ ਸਮਰਥਿਤ, ਕੈਸ਼ ਕੀਤੇ ਛੋਟੇ ਮਾਡਲ
ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਚੁਣੇ ਜਾ ਸਕਦੇ ਹਨ। ਮਾਡਲ ਅਤੇ ਰਨਟਾਈਮ ਇੰਸਟਾਲ ਕਰਨ ਲਈ ਨੈੱਟਵਰਕ ਪਹੁੰਚ ਲੋੜੀਂਦੀ ਹੈ;
ਪ੍ਰੌਮਪਟ ਅਤੇ ਇਨਫ਼ਰੈਂਸ ਸਥਾਨਕ ਹੀ ਰਹਿੰਦੇ ਹਨ। ਗੈਰ-ਜ਼ਰੂਰੀ ਟੈਲੀਮੈਟਰੀ ਬੰਦ ਹੋਣ ਦੇ ਬਾਵਜੂਦ Foundry Local ਘੱਟੋ-ਘੱਟ ਰਨਟਾਈਮ
ਡਾਇਗਨੌਸਟਿਕ ਜਾਣਕਾਰੀ ਭੇਜ ਸਕਦਾ ਹੈ।

ਇਸ ਨਮੂਨਾ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਹੇਠ ਲਿਖੀਆਂ ਕਮਾਂਡਾਂ ਚਲਾਓ।

## Java ਬਣਾਓ ਅਤੇ ਟੈਸਟ ਕਰੋ

```powershell
mvn clean verify
```

HTTP ਕਾਂਟ੍ਰੈਕਟ ਟੈਸਟ ਇੱਕ ਅਸਥਾਈ ਲੂਪਬੈਕ ਸਰਵਰ ਚਾਲੂ ਕਰਦੇ ਹਨ ਅਤੇ ਅਸਲ
OpenAI Java SDK ਦੀ ਜਾਂਚ ਕਰਦੇ ਹਨ। ਇਹ ਬੇਨਤੀ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ, ਮਾਡਲ ਖੋਜ, ਸਪਸ਼ਟ ਮਾਡਲ
ਚੋਣ, ਅਸਪਸ਼ਟ ਜਾਂ ਗ਼ਲਤ-ਬਣਤਰ ਵਾਲੀਆਂ ਮਾਡਲ ਸੂਚੀਆਂ, HTTP ਤਰੁੱਟੀਆਂ, ਖਾਲੀ ਜਵਾਬਾਂ,
ਸਿਰਫ਼-ਸਥਾਨਕ URL ਅਤੇ ਕਮਾਂਡ-ਲਾਈਨ ਤਰੁੱਟੀ ਦੇ ਅੱਗੇ ਭੇਜਣ ਦੀ ਜਾਂਚ ਕਰਦੇ ਹਨ। ਇਨ੍ਹਾਂ ਲਈ ਮਾਡਲ ਜਾਂ
Maven ਨਿਰਭਰਤਾਵਾਂ ਇੰਸਟਾਲ ਕਰਨ ਤੋਂ ਇਲਾਵਾ ਨੈੱਟਵਰਕ ਪਹੁੰਚ ਦੀ ਲੋੜ ਨਹੀਂ। ਲਾਈਵ ਟੈਸਟ ਚੋਣਵਾਂ ਹੈ।

## ਸਥਾਨਕ ਮਾਡਲ ਚਲਾਓ

### ਸਿਫ਼ਾਰਸ਼ੀ: ਨਿਰਧਾਰਤ SDK ਸਰਵਰ

Foundry Local ਲਈ ਕੋਈ ਮੂਲ Java SDK ਨਹੀਂ ਹੈ। ਛੋਟਾ Node.js ਹੈਲਪਰ ਅਧਿਕਾਰਤ SDK ਦਾ
REST ਸਰਵਰ ਹੋਸਟ ਕਰਦਾ ਹੈ; ਐਪਲੀਕੇਸ਼ਨ ਅਤੇ ਚੈਟ ਬੇਨਤੀ Java ਵਿੱਚ ਹੀ ਰਹਿੰਦੇ ਹਨ।

ਨਿਰਧਾਰਤ ਰਨਟਾਈਮ ਨਿਰਭਰਤਾਵਾਂ ਇੰਸਟਾਲ ਕਰੋ:

```powershell
npm ci
```

ਜੇ Windows x64, SDK ਦੇ ਮੂਲ ਇੰਸਟਾਲ ਦੌਰਾਨ NuGet ਤੱਕ ਨਹੀਂ ਪਹੁੰਚ ਸਕਦਾ, ਤਾਂ ਦਿੱਤਾ ਗਿਆ
ਵਿਕਲਪ ਵਰਤੋ। ਇਹ ਮੇਲ ਖਾਂਦਾ ਅਧਿਕਾਰਤ GitHub ਰਨਟਾਈਮ ਆਰਕਾਈਵ ਡਾਊਨਲੋਡ ਕਰਦਾ ਹੈ,
ਰਿਲੀਜ਼ ਦੇ SHA-256 ਡਾਈਜੈਸਟ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ ਅਤੇ ਇਸ ਦੀਆਂ DLL ਫ਼ਾਈਲਾਂ ਨੂੰ ਮੂਲ ਐਡਆਨ ਦੇ ਨਾਲ ਰੱਖਦਾ ਹੈ। ਇਹ
TLS ਜਾਂਚ ਨੂੰ ਬੰਦ ਨਹੀਂ ਕਰਦਾ, ਐਡਮਿਨ ਅਧਿਕਾਰ ਨਹੀਂ ਮੰਗਦਾ ਅਤੇ SDK ਸਰੋਤ ਵਿੱਚ ਤਬਦੀਲੀ ਨਹੀਂ ਕਰਦਾ।

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

ਇਸ ਮਸ਼ੀਨ ਉੱਤੇ ਪਹਿਲਾਂ ਹੀ ਕੈਸ਼ ਕੀਤੇ ਮਾਡਲਾਂ ਦੀ ਸੂਚੀ ਵੇਖੋ:

```powershell
npm run start:foundry -- --list
```

ਪਹਿਲੀ ਵਾਰ ਚਲਾਉਂਦੇ ਸਮੇਂ, ਛੋਟੇ CPU ਮਾਡਲ ਨੂੰ ਡਾਊਨਲੋਡ ਕਰਨ ਦੀ ਸਪਸ਼ਟ ਇਜਾਜ਼ਤ ਦਿਓ:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

ਅਗਲੀ ਵਾਰ ਚਲਾਉਂਦੇ ਸਮੇਂ, ਇਸਨੂੰ ਹਟਾ ਦਿਓ `--download` ਤਾਂ ਜੋ ਸਿਰਫ਼ ਕੈਸ਼ ਕੀਤਾ ਮਾਡਲ ਲਾਜ਼ਮੀ ਹੋਵੇ:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

ਹੈਲਪਰ ਪਹਿਲਾਂ ਮੇਲ ਖਾਂਦਾ ਕੈਸ਼ ਕੀਤਾ ਮਾਡਲ ਲੱਭਦਾ ਹੈ, ਉਪਨਾਮ ਜਾਂ ਸਟੀਕ ਰੂਪ ID ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ,
ਅਤੇ ਮਾਡਲ ਨਾ ਮਿਲਣ 'ਤੇ ਇਨਕਾਰ ਕਰਦਾ ਹੈ, ਜਦ ਤੱਕ `--download` ਦਿੱਤਾ ਨਾ ਹੋਵੇ। ਇਹ ਸਿਰਫ਼
ਚੁਣੇ ਮਾਡਲ ਦਾ ਐਗਜ਼ਿਕਿਊਸ਼ਨ ਪ੍ਰੋਵਾਈਡਰ ਰਜਿਸਟਰ ਕਰਦਾ ਹੈ, ਜੇ ਉਸਦੀ ਲੋੜ ਹੋਵੇ। ਕੈਸ਼ ਕੀਤੇ GPU ਰੂਪਾਂ ਲਈ
ਅਜੇ ਵੀ ਅਨੁਕੂਲ ਐਗਜ਼ਿਕਿਊਸ਼ਨ-ਪ੍ਰੋਵਾਈਡਰ ਪੈਕੇਜਾਂ ਅਤੇ ਡਰਾਈਵਰਾਂ ਦੀ ਲੋੜ ਹੋ ਸਕਦੀ ਹੈ।

ਜੇ ਪੋਰਟ 5273 ਪਹਿਲਾਂ ਹੀ ਵਰਤੋਂ ਵਿੱਚ ਹੈ, ਤਾਂ `--port 0` ਕਿਸੇ ਉਪਲਬਧ ਪੋਰਟ ਲਈ ਦਿਓ। ਤਿਆਰ ਹੋਣ 'ਤੇ ਹੈਲਪਰ
`FOUNDRY_LOCAL_BASE_URL`ਪ੍ਰਿੰਟ ਕਰਦਾ ਹੈ, ਸਟੀਕ `FOUNDRY_LOCAL_MODEL` ID ਅਤੇ ਇਸਦਾ PID।
Java ਵਿੱਚ ਪ੍ਰਿੰਟ ਕੀਤਾ ਐਂਡਪੌਇੰਟ ਵਰਤੋ। Java ਚਲਾਉਂਦੇ ਸਮੇਂ ਇਹ ਟਰਮੀਨਲ ਖੁੱਲ੍ਹਾ ਰੱਖੋ;
**Ctrl+C** REST ਸਰਵਰ ਰੋਕਦਾ ਹੈ ਅਤੇ ਮਾਡਲ ਨੂੰ ਮੈਮੋਰੀ ਤੋਂ ਹਟਾਉਂਦਾ ਹੈ।

ਮੂਲ ਕੈਸ਼ ਹੈ `~/.foundry/cache/models`. ਸੈੱਟ ਕਰੋ `FOUNDRY_LOCAL_CACHE_DIR` ਕਿਸੇ
ਹੋਰ ਮੌਜੂਦਾ ਕੈਸ਼ ਲਈ। ਲੌਗ ਅਤੇ ਹੈਲਪਰ ਦੀ ਸਥਿਤੀ ਇਸ ਨਮੂਨੇ ਦੀ
`target/foundry-local` ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਲਿਖੀ ਜਾਂਦੀ ਹੈ। ਚਲਾਉਣ ਤੋਂ ਪਹਿਲਾਂ ਹੈਲਪਰ ਰੋਕੋ `mvn clean`.

### ਵਿਕਲਪਿਕ: Foundry Local CLI

CLI ਅਤੇ SDK ਦੀਆਂ ਰਿਲੀਜ਼ਾਂ ਵੱਖਰੀਆਂ ਹਨ: CLI **0.10.3** SDK ਨੂੰ ਬੰਡਲ ਕਰਦਾ ਹੈ **1.2.4**;
ਉੱਪਰਲਾ ਹੈਲਪਰ SDK ਵਰਤਦਾ ਹੈ **2.0.1**. ਨਵੀਨਤਮ CLI ਇੰਸਟਾਲ ਕਰਨ ਨਾਲ
ਨਵੀਨਤਮ ਭਾਸ਼ਾ SDK ਇੰਸਟਾਲ ਨਹੀਂ ਹੁੰਦਾ। ਵੇਖੋ [CLI ਰਿਲੀਜ਼ ਨੋਟਸ](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Windows ਉੱਤੇ, ਜੇ CLI ਮੌਜੂਦ ਨਾ ਹੋਵੇ ਤਾਂ ਪ੍ਰਤੀ-ਯੂਜ਼ਰ ਇੰਸਟਾਲ ਕਮਾਂਡ ਵਰਤੋ:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

ਜਾਂ ਮੌਜੂਦਾ ਇੰਸਟਾਲੇਸ਼ਨ ਨੂੰ ਅੱਪਗ੍ਰੇਡ ਕਰੋ:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x ਵਿੱਚ ਪੁਰਾਣੀਆਂ `foundry service` ਕਮਾਂਡਾਂ ਦੀ ਥਾਂ ਨਵੀਆਂ ਕਮਾਂਡਾਂ ਹਨ `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` ਲਈ ਪਹਿਲਾਂ ਤੋਂ ਡਾਊਨਲੋਡ ਕੀਤਾ ਮਾਡਲ ਲੋੜੀਂਦਾ ਹੈ। ਜਾਂਚ ਕਰੋ `foundry model --help` ਕਿ
ਡਾਊਨਲੋਡ ਕਮਾਂਡਾਂ ਉਪਲਬਧ ਹਨ। ਸਥਿਤੀ ਆਉਟਪੁੱਟ ਵਿੱਚ ਦਿੱਤਾ ਅਸਲ ਐਂਡਪੌਇੰਟ ਵਰਤੋ; ਨਹੀਂ ਤਾਂ CLI
ਆਪਣੇ ਆਪ ਨਿਰਧਾਰਤ ਕੀਤੀ ਪੋਰਟ ਵਰਤਦਾ ਹੈ। CLI ਅਤੇ SDK ਹੈਲਪਰ ਨੂੰ ਇੱਕੋ ਪੋਰਟ ਉੱਤੇ ਨਾ ਚਲਾਓ।
ਕੰਮ ਮੁਕੰਮਲ ਹੋਣ 'ਤੇ:

```powershell
foundry server stop
```

## Java ਐਪਲੀਕੇਸ਼ਨ ਚਲਾਓ

ਦੂਜੇ ਟਰਮੀਨਲ ਵਿੱਚ, ਆਪਣੇ ਸਰਵਰ ਵੱਲੋਂ ਪ੍ਰਿੰਟ ਕੀਤਾ ਐਂਡਪੌਇੰਟ ਅਤੇ ਸਟੀਕ ਮਾਡਲ ID ਸੈੱਟ ਕਰੋ:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

ਜਾਂ ਪੈਕੇਜ ਕੀਤੀ ਐਪਲੀਕੇਸ਼ਨ ਚਲਾਓ:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

ਇੱਕੋ Java ਐਂਟਰੀਪੌਇੰਟ ਹੈ `com.example.Application`. ਇਹ ਚੁਣਿਆ ਹੋਇਆ
ਐਂਡਪੌਇੰਟ, ਅਸਲ ਮਾਡਲ ID, ਪ੍ਰੌਮਪਟ ਅਤੇ ਤਿਆਰ ਕੀਤਾ ਜਵਾਬ ਪ੍ਰਿੰਟ ਕਰਦਾ ਹੈ, ਫਿਰ ਆਪਣਾ Spring
ਕਾਂਟੈਕਸਟ ਅਤੇ HTTP ਕਲਾਇੰਟ ਬੰਦ ਕਰਦਾ ਹੈ। ਇਨਫ਼ਰੈਂਸ ਅਸਫ਼ਲ ਹੋਣ ਜਾਂ ਜਵਾਬ ਦਾ ਲਿਖਤ ਹਿੱਸਾ ਨਾ ਮਿਲਣ 'ਤੇ
ਸਫ਼ਲਤਾ ਵਰਗਾ ਖਾਲੀ ਜਵਾਬ ਦੇਣ ਦੀ ਥਾਂ ਅਸਫ਼ਲਤਾ ਨਾਲ ਬਾਹਰ ਨਿਕਲਦਾ ਹੈ।

### ਕੌਂਫ਼ਿਗਰੇਸ਼ਨ

| ਵਾਤਾਵਰਣ ਵੈਰੀਏਬਲ | ਮੂਲ ਮੁੱਲ | ਮਕਸਦ |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | ਲੂਪਬੈਕ HTTP ਐਂਡਪੌਇੰਟ, ਜਿਸ ਵਿੱਚ `/v1` |
| `FOUNDRY_LOCAL_MODEL` | ਖਾਲੀ | ਸਟੀਕ ਮਾਡਲ ID; ਨਹੀਂ ਤਾਂ ਇੱਕੋ ਇਸ਼ਤਿਹਾਰ ਕੀਤੇ ਮਾਡਲ ਦੀ ਚੋਣ ਕਰੋ |
| `FOUNDRY_LOCAL_PROMPT` | ਸਥਾਨਕ ਮਾਡਲਾਂ ਬਾਰੇ ਇੱਕ ਵਾਕ ਦਾ ਸਵਾਲ | ਕੰਸੋਲ ਰਨਰ ਵੱਲੋਂ ਭੇਜਿਆ ਪ੍ਰੌਮਪਟ |

ਇਸਦੇ ਬਰਾਬਰ Spring ਆਰਗੂਮੈਂਟ ਹਨ `--foundry.local.base-url=...`,
`--foundry.local.model=...`, ਅਤੇ `--foundry.local.prompt=...`.
ਸਿਰਫ਼ ਲੂਪਬੈਕ HTTP ਐਂਡਪੌਇੰਟ ਸਵੀਕਾਰ ਕੀਤੇ ਜਾਂਦੇ ਹਨ। ਰਿਮੋਟ/ਕਲਾਊਡ ਐਂਡਪੌਇੰਟ, ਅੰਦਰ ਸ਼ਾਮਲ
ਪ੍ਰਮਾਣ-ਪੱਤਰ, ਕਵੇਰੀ ਸਤਰਾਂ ਅਤੇ `/v1` ਤੋਂ ਬਿਨਾਂ ਵਾਲੇ ਪਾਥ ਰੱਦ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

ਖਾਲੀ ਮਾਡਲ ਸੈਟਿੰਗ ਤਾਂ ਹੀ ਕੰਮ ਕਰਦੀ ਹੈ ਜਦੋਂ `/v1/models` ਬਿਲਕੁਲ ਇੱਕ ਮਾਡਲ ਦਾ ਇਸ਼ਤਿਹਾਰ ਕਰਦਾ ਹੋਵੇ।
ਇਸ਼ਤਿਹਾਰ ਕੀਤਾ ਮਾਡਲ ਲਾਜ਼ਮੀ ਨਹੀਂ ਕਿ ਲੋਡ ਵੀ ਹੋਇਆ ਹੋਵੇ। ਜੇ ਕਈ ਮਾਡਲਾਂ ਦਾ ਇਸ਼ਤਿਹਾਰ ਹੋਵੇ,
ਤਾਂ ਕੈਟਾਲੌਗ ਦੇ ਕ੍ਰਮ ਉੱਤੇ ਨਿਰਭਰ ਕਰਨ ਦੀ ਥਾਂ ਲੋਡ ਕੀਤੀ ਮਾਡਲ ਦੀ ਸਟੀਕ ID ਸੈੱਟ ਕਰੋ।

ਬੇਨਤੀਆਂ ਵਿੱਚ `temperature=0`ਅਤੇ 150 ਟੋਕਨਾਂ ਦੀ ਆਉਟਪੁੱਟ ਸੀਮਾ, 120 ਸਕਿੰਟ ਦਾ ਟਾਈਮਆਉਟ ਅਤੇ
ਆਟੋਮੈਟਿਕ ਮੁੜ-ਕੋਸ਼ਿਸ਼ਾਂ ਤੋਂ ਬਿਨਾਂ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ। `max_tokens` ਬੇਨਤੀ ਫ਼ੀਲਡ ਜਾਣ-ਬੁੱਝ ਕੇ ਵਰਤੀ ਗਈ ਹੈ:
ਇਹ Foundry Local REST ਕਾਂਟ੍ਰੈਕਟ ਵਿੱਚ ਸਮਰਥਿਤ ਹੈ, ਭਾਵੇਂ OpenAI Java ਨਵੇਂ ਕਲਾਊਡ ਮਾਡਲਾਂ ਲਈ
ਇਸ ਫ਼ੀਲਡ ਨੂੰ ਪੁਰਾਣਾ ਕਰਾਰ ਦਿੰਦਾ ਹੈ। ਮਾਡਲ ਦੀ ਪਛਾਣ ਕੌਂਫ਼ਿਗਰੇਸ਼ਨ ਜਾਂ ਖੋਜ ਤੋਂ ਮਿਲਦੀ ਹੈ,
ਮਾਡਲ ਦੇ ਆਪਣੇ ਬਾਰੇ ਕੀਤੇ ਦਾਅਵਿਆਂ ਤੋਂ ਨਹੀਂ।

## ਲਾਈਵ ਜਾਂਚ

ਸਥਾਨਕ ਸਰਵਰ ਚੱਲਦਾ ਹੋਣ 'ਤੇ, ਚੋਣਵੇਂ ਲਾਈਵ ਟੈਸਟ ਸਮੇਤ ਸਾਰੇ ਟੈਸਟ ਚਲਾਓ।
ਐਂਡਪੌਇੰਟ ਦੀ ਪੋਰਟ ਨੂੰ ਆਪਣੇ ਸਰਵਰ ਵੱਲੋਂ ਪ੍ਰਿੰਟ ਕੀਤੇ ਮੁੱਲ ਨਾਲ ਬਦਲੋ। PowerShell ਵਿੱਚ
Maven ਪ੍ਰਾਪਰਟੀਆਂ ਨੂੰ ਹਵਾਲਾ-ਚਿੰਨ੍ਹਾਂ ਵਿੱਚ ਲਿਖੋ:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

ਲਾਈਵ ਟੈਸਟ ਚਲਾਉਂਦਾ ਹੈ `Application.main`ਅਤੇ ਤੱਥ ਦਿੰਦਾ ਹੈ: "ਫ਼ਰਾਂਸ ਦੀ ਰਾਜਧਾਨੀ
ਪੈਰਿਸ ਹੈ," ਫਿਰ ਸ਼ਹਿਰ ਬਾਰੇ ਪੁੱਛਦਾ ਹੈ ਅਤੇ ਜਾਂਚਦਾ ਹੈ ਕਿ ਅਸਲ ਵਿੱਚ ਤਿਆਰ ਕੀਤਾ ਲਿਖਤ
`Paris`ਹੈ। ਇਹ ਸਿਰਫ਼ ਸਫ਼ਲ HTTP ਸਥਿਤੀ ਨਹੀਂ, ਸਗੋਂ ਅਰਥਪੂਰਨ ਨਤੀਜੇ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ।

ਇਹ ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਜਾਂਚ ਹੈ, ਸ਼ੁੱਧਤਾ ਦਾ ਬੈਂਚਮਾਰਕ ਨਹੀਂ। ਜਾਂਚ ਦੌਰਾਨ, ਇਸ
0.5B ਮਾਡਲ ਨੇ ਵੱਖਰੇ "2 + 2" ਪ੍ਰੌਮਪਟ ਦਾ ਜਵਾਬ `3` Java ਅਤੇ ਸਿੱਧੇ
REST ਰਾਹੀਂ ਦਿੱਤਾ। ਸੁਤੰਤਰ ਜਾਂਚ ਤੋਂ ਬਿਨਾਂ ਇਸ ਉੱਤੇ ਹਿਸਾਬ ਜਾਂ ਤੱਥਾਂ ਦੀ ਸ਼ੁੱਧਤਾ ਲਈ ਭਰੋਸਾ ਨਾ ਕਰੋ;
ਗਣਨਾਵਾਂ ਲਈ ਨਿਰਧਾਰਤ ਨਤੀਜੇ ਦੇਣ ਵਾਲੇ ਟੂਲ ਵਰਤੋ।

## ਸਮੱਸਿਆ-ਨਿਵਾਰਣ

| ਲੱਛਣ | ਜਾਂਚ |
| --- | --- |
| ਕਨੈਕਸ਼ਨ ਰੱਦ ਕੀਤਾ ਗਿਆ | ਤਿਆਰ ਹੋਣ ਦਾ ਸੁਨੇਹਾ ਆਉਣ ਤੱਕ ਉਡੀਕੋ; ਪ੍ਰਿੰਟ ਕੀਤੀ ਪੋਰਟ ਅਤੇ `/v1` ਪਾਥ ਵਰਤੋ। |
| ਕਈ ਮਾਡਲਾਂ ਦਾ ਇਸ਼ਤਿਹਾਰ | ਸੈੱਟ ਕਰੋ `FOUNDRY_LOCAL_MODEL` ਲੋਡ ਕੀਤੇ ਮਾਡਲ ਦੀ ਸਟੀਕ ID ਲਈ। |
| ਮਾਡਲ ਨਹੀਂ ਮਿਲਿਆ | ਵਰਤੋ `--list`, ਜਾਂ ਇਸ ਨਾਲ ਡਾਊਨਲੋਡ ਦੀ ਸਪਸ਼ਟ ਇਜਾਜ਼ਤ ਦਿਓ `--download`. |
| GPU ਪ੍ਰੋਵਾਈਡਰ ਅਸਫ਼ਲ ਹੁੰਦਾ ਹੈ ਜਾਂ ਅਟਕ ਜਾਂਦਾ ਹੈ | ਛੋਟਾ CPU ਮਾਡਲ ਵਰਤੋ। ਕੈਸ਼ ਕੀਤੇ GPU ਮਾਡਲ ਲਈ ਵੀ ਇਸਦਾ ਪ੍ਰੋਵਾਈਡਰ ਲੋੜੀਂਦਾ ਹੈ। |
| CLI ਚੱਲਦਾ ਰਹਿੰਦਾ ਹੈ `initializing` | ਵੇਖੋ `foundry server logs --lines 80`; ਡੈਮਨ ਰੋਕੋ ਅਤੇ SDK ਹੈਲਪਰ ਵਰਤੋ। |
| NuGet TLS/ਡਾਊਨਲੋਡ ਅਸਫ਼ਲਤਾ | ਨੈੱਟਵਰਕ ਪਹੁੰਚ ਠੀਕ ਕਰੋ ਜਾਂ ਉੱਪਰ ਦਿੱਤਾ ਪ੍ਰਮਾਣਿਤ Windows x64 ਵਿਕਲਪ ਵਰਤੋ। TLS ਬੰਦ ਨਾ ਕਰੋ। |
| ਪੋਰਟ ਵਰਤੋਂ ਵਿੱਚ ਹੈ | ਵਰਤੋ `--port 0` ਅਤੇ Java ਨੂੰ ਪ੍ਰਿੰਟ ਕੀਤੇ ਐਂਡਪੌਇੰਟ ਨਾਲ ਕੌਂਫ਼ਿਗਰ ਕਰੋ। |
| ਕੋਈ ਚੋਣਾਂ ਨਹੀਂ ਜਾਂ ਖਾਲੀ ਲਿਖਤ | ਐਪ ਜਾਣ-ਬੁੱਝ ਕੇ ਅਸਫ਼ਲ ਹੁੰਦੀ ਹੈ; ਮਾਡਲ ਅਤੇ ਰਨਟਾਈਮ ਲੌਗ ਵੇਖੋ। |

## ਸਰੋਤ ਅਤੇ ਹਵਾਲੇ

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): ਇੱਕ ਵਾਰ ਚੱਲਣ ਵਾਲਾ Spring Boot ਰਨਰ।
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): ਟਾਈਪ ਕੀਤੀ ਖੋਜ ਅਤੇ ਸਥਾਨਕ ਚੈਟ ਕੰਪਲੀਸ਼ਨ।
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP ਕਾਂਟ੍ਰੈਕਟ, ਰਨਰ ਅਤੇ ਲਾਈਵ ਟੈਸਟ।
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): ਕੈਸ਼ ਕੀਤੇ ਮਾਡਲ ਦੀ ਚੋਣ ਅਤੇ ਸਫ਼ਾਈ ਵਾਲਾ ਅਧਿਕਾਰਤ SDK REST ਸਰਵਰ।
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): ਪ੍ਰਮਾਣਿਤ Windows x64 ਮੂਲ-ਰਨਟਾਈਮ ਵਿਕਲਪ।
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), ਅਤੇ [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): ਕੌਂਫ਼ਿਗਰੇਸ਼ਨ ਅਤੇ ਨਿਰਭਰਤਾਵਾਂ।
- [Foundry Local REST ਇੰਟੀਗ੍ਰੇਸ਼ਨ](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 ਰਿਲੀਜ਼ ਅਤੇ ਮਾਈਗ੍ਰੇਸ਼ਨ ਨੋਟਸ](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [ਅਧਿਆਇ 04: ਵਿਹਾਰਕ ਨਮੂਨੇ](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->