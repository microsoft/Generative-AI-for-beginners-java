# Foundry Local Spring Boot သင်ခန်းစာ

သင့်ကိုယ်ပိုင်စက်ပေါ်တွင် language model အသေးစားတစ်ခုကို လုပ်ဆောင်ပြီး OpenAI နှင့် ကိုက်ညီသော
REST endpoint ကို Java console application မှ ခေါ်ဆိုပါ။ Azure ဖြန့်ချိခြင်း၊ Azure အကောင့်ဝင်ခြင်း၊
cloud API key သို့မဟုတ် cloud inference ကို အသုံးမပြုပါ။ **GPT-5.6 Luna ကို Azure တွင်သာ ရရှိနိုင်သည်။ ၎င်းကို
Foundry Local model အဖြစ် configure မလုပ်ပါနှင့်.**

## ဗားရှင်းများနှင့် ကြိုတင်လိုအပ်ချက်များ

| အစိတ်အပိုင်း | ဗားရှင်း |
| --- | --- |
| Java | 21 နှင့်အထက် |
| Maven | 3.6.3 နှင့်အထက် |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (local REST server) | 2.0.1 |
| Node.js (local REST server) | 20 နှင့်အထက် |
| Foundry Local CLI (သီးခြားထုတ်ဝေမှု၊ ရွေးချယ်နိုင်သည်) | 0.10.3 အကြိုကြည့်ရှုဗားရှင်း |

Spring Boot သည် Spring Framework၊ Jackson၊ JUnit နှင့် Maven plugin ဗားရှင်းများကို စီမံပေးသည်။
ဤဥပမာတွင် Spring AI မဟုတ်ဘဲ OpenAI Java SDK ကို တိုက်ရိုက်အသုံးပြုထားသည်။ ယခင်က အသုံးမပြုတော့သော
Spring AI milestone property နှင့် repository ကို ဖယ်ရှားထားသည်။

အကြံပြုထားသော စတင်အသုံးပြုမည့် model မှာ **Qwen 2.5 0.5B**, CPU ဗားရှင်း
`qwen2.5-0.5b-instruct-generic-cpu:4` (catalog တွင် ခန့်မှန်းခြေ 822 MB).
GPU execution provider များ လိုအပ်မှုကို ရှောင်ရှားနိုင်သည်။ ပံ့ပိုးပေးထားပြီး cache ထဲတွင်ရှိသော အခြား model အသေးစားများကို
လည်း အတိအလင်း ရွေးချယ်နိုင်သည်။ Model နှင့် runtime တပ်ဆင်ရန် network access လိုအပ်သော်လည်း၊
prompt များနှင့် inference ကို local တွင်သာ လုပ်ဆောင်သည်။ မရှိမဖြစ်မဟုတ်သော telemetry ကို ပိတ်ထားသည့်တိုင် Foundry Local သည်
runtime ဆိုင်ရာ အနည်းဆုံး diagnostic အချက်အလက်များကို ထုတ်ပေးနိုင်သေးသည်။

ဤနမူနာ directory မှ အောက်ပါ command များကို လုပ်ဆောင်ပါ။

## Java ကို build နှင့် test လုပ်ခြင်း

```powershell
mvn clean verify
```

HTTP contract test များသည် ယာယီ loopback server တစ်ခုကို စတင်ပြီး အမှန်တကယ်
OpenAI Java SDK ကို စမ်းသပ်သည်။ ၎င်းတို့က request serialization၊ model ရှာဖွေခြင်း၊ model ကို အတိအလင်း
ရွေးချယ်ခြင်း၊ မရှင်းလင်းသော သို့မဟုတ် ပုံစံမမှန်သော model စာရင်းများ၊ HTTP အမှားများ၊ ဗလာတုံ့ပြန်မှုများ၊
local-only URL များနှင့် command-line အမှားများကို ဆက်လက်ဖော်ပြခြင်းတို့ကို စမ်းသပ်သည်။ Model သို့မဟုတ်
Maven dependency များ တပ်ဆင်ခြင်းမှအပ network access မလိုအပ်ပါ။ live test ကို ရွေးချယ်ဖွင့်နိုင်သည်။

## local model ကို စတင်အသုံးပြုခြင်း

### အကြံပြုထားသည်- သတ်မှတ်ထားသော SDK server

မူရင်း Foundry Local Java SDK မရှိပါ။ Node.js helper အသေးစားသည်
တရားဝင် SDK ၏ REST server ကို လက်ခံပေးသည်။ Application နှင့် chat request ကိုမူ Java ဖြင့် လုပ်ဆောင်သည်။

သတ်မှတ်ထားသော runtime dependency များကို တပ်ဆင်ပါ-

```powershell
npm ci
```

Windows x64 သည် SDK ၏ native install အတွင်း NuGet ကို မချိတ်ဆက်နိုင်ပါက ပေးထားသော
အစားထိုးနည်းကို အသုံးပြုပါ။ ၎င်းသည် ကိုက်ညီသော တရားဝင် GitHub runtime archive ကို ဒေါင်းလုဒ်လုပ်ပြီး၊
release ၏ SHA-256 digest ကို စစ်ဆေးကာ DLL များကို native addon ဘေးတွင် ထားပေးသည်။ ၎င်းသည်
TLS validation ကို မပိတ်ပါ၊ အထူးခွင့်ပြုချက်လည်း မလိုအပ်သလို SDK source ကိုလည်း မပြင်ဆင်ပါ။

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

ဤစက်တွင် cache ထဲရှိပြီးသား model များကို စာရင်းပြပါ-

```powershell
npm run start:foundry -- --list
```

ပထမအကြိမ် လုပ်ဆောင်ရာတွင် CPU model အသေးစားကို ဒေါင်းလုဒ်လုပ်ရန် အတိအလင်း ခွင့်ပြုပါ-

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

နောက်တစ်ကြိမ် လုပ်ဆောင်ရာတွင် `--download` cache ထဲရှိ model ကိုသာ အသုံးပြုရန် ၎င်းကို ချန်လှပ်ပါ-

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

helper သည် ကိုက်ညီသော cache ထဲရှိ model ကို ဦးစားပေးပြီး alias သို့မဟုတ် variant ID အတိအကျကို လက်ခံကာ၊
မရှိသော model ကို `--download` မပေးထားပါက ငြင်းပယ်သည်။ လိုအပ်သည့်အခါ ရွေးချယ်ထားသော model ၏
execution provider ကိုသာ မှတ်ပုံတင်သည်။ Cache ထဲရှိ GPU variant များတွင် ကိုက်ညီသော execution-provider package များနှင့်
driver များ လိုအပ်နိုင်သေးသည်။

port 5273 ကို အခြားလုပ်ငန်းစဉ်က အသုံးပြုနေပါက၊ `--port 0` ရရှိနိုင်သော port တစ်ခုကို သတ်မှတ်ပေးပါ။ အသင့်ဖြစ်သောအခါ helper သည်
`FOUNDRY_LOCAL_BASE_URL`အတိအကျဖြစ်သော `FOUNDRY_LOCAL_MODEL` ID နှင့် ၎င်း၏ PID ကို ထုတ်ပြသည်။
Java တွင် ထုတ်ပြထားသော endpoint ကို အသုံးပြုပါ။ Java ကို လုပ်ဆောင်နေစဉ် ဤ terminal ကို ဖွင့်ထားပါ။
**Ctrl+C** သည် REST server ကို ရပ်ပြီး model ကို လွှတ်ပေးသည်။

မူရင်း cache မှာ `~/.foundry/cache/models`ဖြစ်သည်။ `FOUNDRY_LOCAL_CACHE_DIR` ကို သတ်မှတ်၍
အခြားရှိပြီးသား cache တစ်ခုကို အသုံးပြုပါ။ Log များနှင့် helper state ကို ဤနမူနာ၏
`target/foundry-local` directory အောက်တွင် ရေးသားသည်။ လုပ်ဆောင်ခြင်းမပြုမီ helper ကို ရပ်ပါ `mvn clean`.

### ရွေးချယ်နိုင်သည်- Foundry Local CLI

CLI နှင့် SDK တို့၏ release များသည် သီးခြားစီဖြစ်သည်- CLI **0.10.3** တွင် SDK **1.2.4**;
ပါဝင်သည်။ အထက်ပါ helper သည် SDK **2.0.1**. ကို အသုံးပြုသည်။ နောက်ဆုံးထွက် CLI ကို တပ်ဆင်ခြင်းဖြင့်
နောက်ဆုံးထွက် language SDK ကို တပ်ဆင်ပေးမည်မဟုတ်ပါ။ ကြည့်ရန် [CLI release မှတ်တမ်းများ](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Windows တွင် CLI မရှိပါက အသုံးပြုသူတစ်ဦးချင်းအတွက် တပ်ဆင်သည့် command ကို အသုံးပြုပါ-

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

သို့မဟုတ် ရှိပြီးသား တပ်ဆင်မှုကို အဆင့်မြှင့်ပါ-

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x တွင် ယခင် `foundry service` command များအစား command အသစ်များကို အသုံးပြုသည်။ `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` သည် ဒေါင်းလုဒ်လုပ်ပြီးသား model တစ်ခု လိုအပ်သည်။ စစ်ဆေးရန် `foundry model --help` ဒေါင်းလုဒ် command များအတွက်
status output တွင် ဖော်ပြထားသော အမှန်တကယ် endpoint ကို အသုံးပြုပါ။ မဟုတ်ပါက CLI သည်
အလိုအလျောက် သတ်မှတ်ပေးထားသော port ကို မူရင်းအဖြစ် အသုံးပြုသည်။ CLI နှင့် SDK helper ကို port တစ်ခုတည်းတွင်
မစတင်ပါနှင့်။ ပြီးဆုံးသည့်အခါ-

```powershell
foundry server stop
```

## Java application ကို လုပ်ဆောင်ခြင်း

ဒုတိယ terminal တစ်ခုတွင် endpoint နှင့် သင့် server က ထုတ်ပြထားသော model ID အတိအကျကို သတ်မှတ်ပါ-

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

သို့မဟုတ် package လုပ်ထားသော application ကို လုပ်ဆောင်ပါ-

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

တစ်ခုတည်းသော Java entrypoint မှာ `com.example.Application`ဖြစ်သည်။ ၎င်းသည် ရွေးချယ်ထားသော
endpoint၊ အမှန်တကယ် model ID၊ prompt နှင့် ထုတ်ပေးသောတုံ့ပြန်ချက်ကို ပြီးနောက် Spring context နှင့် HTTP client ကို
ပိတ်ပေးသည်။ Inference မအောင်မြင်ခြင်း သို့မဟုတ် တုံ့ပြန်မှုစာသား မရှိခြင်းသည်
အောင်မြင်သယောင်ပြသည့် placeholder အစား failure exit ကို ဖြစ်စေသည်။

### Configuration

| ပတ်ဝန်းကျင် variable | မူရင်းတန်ဖိုး | ရည်ရွယ်ချက် |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Loopback HTTP endpoint၊ အပါအဝင် `/v1` |
| `FOUNDRY_LOCAL_MODEL` | ဗလာ | Model ID အတိအကျ၊ မဟုတ်ပါက ကြော်ငြာထားသော model တစ်ခုတည်းကို ရွေးချယ်မည် |
| `FOUNDRY_LOCAL_PROMPT` | local model များအကြောင်း မေးခွန်းတစ်ကြောင်း | console runner က ပို့သော prompt |

အလားတူ Spring argument များမှာ `--foundry.local.base-url=...`,
`--foundry.local.model=...`နှင့် `--foundry.local.prompt=...`.
Loopback HTTP endpoint များကိုသာ လက်ခံသည်။ အဝေးရှိ/cloud endpoint များ၊ ထည့်သွင်းထားသော
အထောက်အထားများ၊ query string များနှင့် `/v1` မပါသော path များကို ပယ်ချသည်။

Model setting ဗလာဖြင့် အလုပ်လုပ်နိုင်ရန် `/v1/models` က model တစ်ခုတည်းကိုသာ ကြော်ငြာထားရမည်။
ကြော်ငြာထားသော model သည် အမှန်တကယ် load လုပ်ထားသည်ဟု မဆိုလိုပါ။ Model အများအပြားကို ကြော်ငြာထားပါက၊
catalog အစီအစဉ်ကို အားကိုးမည့်အစား load လုပ်ထားသော ID အတိအကျကို သတ်မှတ်ပါ။

Request များတွင် `temperature=0`၊ output အများဆုံး 150 token၊ timeout 120 စက္ကန့်နှင့်
အလိုအလျောက် retry များ မပါဝင်ပါ။ `max_tokens` request field ကို ရည်ရွယ်ချက်ရှိရှိ အသုံးပြုထားခြင်းဖြစ်သည်။ ၎င်းကို
Foundry Local REST contract က ပံ့ပိုးသော်လည်း OpenAI Java သည် cloud model အသစ်များအတွက်
ထို field ကို မသုံးရန် သတ်မှတ်ထားသည်။ Model ၏ အထောက်အထားကို configuration သို့မဟုတ် ရှာဖွေမှုမှ ရယူပြီး၊
model ကိုယ်တိုင်၏ ပြောဆိုချက်များမှ ရယူခြင်းမဟုတ်ပါ။

## တိုက်ရိုက်စမ်းသပ်အတည်ပြုခြင်း

local server လုပ်ဆောင်နေချိန်တွင် ရွေးချယ်ဖွင့်နိုင်သော live test အပါအဝင် test အားလုံးကို လုပ်ဆောင်ပါ။
Endpoint ၏ port ကို သင့် server က ထုတ်ပြသောတန်ဖိုးဖြင့် အစားထိုးပါ။ PowerShell တွင် dot ပါသော
Maven property များကို ကိုးကားအမှတ်အသားဖြင့် ရေးပါ-

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

live test သည် `Application.main`ကို ခေါ်ပြီး “မြို့တော်သည်
France ဖြစ်ပြီး Paris ဖြစ်သည်” ဟူသော အချက်ကို ပေးကာ မြို့ကို မေးပြီး အမှန်တကယ် ထုတ်ပေးသောစာသားသည်
`Paris`ဖြစ်ကြောင်း အတည်ပြုသည်။ ၎င်းသည် HTTP status အောင်မြင်ရုံသာမက အဓိပ္ပာယ်ဆိုင်ရာ ရလဒ်ကို စစ်ဆေးသည်။

ဤသည် integration စစ်ဆေးမှုဖြစ်ပြီး တိကျမှန်ကန်မှုကို စံနှုန်းတိုင်းတာခြင်း မဟုတ်ပါ။ စမ်းသပ်စဉ်တွင် ဤ
0.5B model သည် သီးခြား "2 + 2" prompt ကို `3` ဟု Java နှင့် တိုက်ရိုက်
REST နှစ်မျိုးစလုံးမှတစ်ဆင့် ဖြေဆိုခဲ့သည်။ သီးခြားစစ်ဆေးအတည်ပြုခြင်းမရှိဘဲ ဂဏန်းတွက်ချက်မှု သို့မဟုတ် အချက်အလက်တိကျမှုအတွက် ၎င်းကို အားမကိုးပါနှင့်။
တွက်ချက်မှုများအတွက် သတ်မှတ်ရလဒ်ပေးသော tool များကို အသုံးပြုပါ။

## ပြဿနာဖြေရှင်းခြင်း

| တွေ့ရှိရသော လက္ခဏာ | စစ်ဆေးရန် |
| --- | --- |
| ချိတ်ဆက်မှုကို ငြင်းပယ်သည် | အသင့်ဖြစ်ကြောင်းစာကို စောင့်ပါ။ ဖော်ပြထားသော port နှင့် `/v1` path ကို အသုံးပြုပါ။ |
| Model အများအပြားကို ကြော်ငြာထားသည် | ကို သတ်မှတ်၍ `FOUNDRY_LOCAL_MODEL` load လုပ်ထားသော model ၏ ID အတိအကျကို အသုံးပြုပါ။ |
| Model မရှိပါ | ကို အသုံးပြုပါ `--list`သို့မဟုတ် `--download`. |
| ဖြင့် ဒေါင်းလုဒ်လုပ်ခွင့်ကို အတိအလင်းပြုပါ။ | GPU provider အလုပ်မလုပ် သို့မဟုတ် ရပ်တန့်နေသည် |
| CPU model အသေးစားကို အသုံးပြုပါ။ Cache ထဲရှိ GPU model တွင်လည်း ၎င်း၏ provider လိုအပ်နေသေးသည်။ `initializing` | CLI သည် ဆက်လက်လည်ပတ်နေသည် `foundry server logs --lines 80`ကို ဖတ်ပါ။ Daemon ကို ရပ်ပြီး SDK helper ကို အသုံးပြုပါ။ |
| NuGet TLS/ဒေါင်းလုဒ် မအောင်မြင်ပါ | ကွန်ရက်ချိတ်ဆက်မှုကို ပြင်ဆင်ပါ သို့မဟုတ် အထက်ပါ စစ်ဆေးအတည်ပြုပြီးသော Windows x64 အစားထိုးနည်းကို အသုံးပြုပါ။ TLS ကို မပိတ်ပါနှင့်။ |
| Port ကို အခြားလုပ်ငန်းစဉ်က အသုံးပြုနေသည် | ကို အသုံးပြုပြီး `--port 0` Java ကို ဖော်ပြထားသော endpoint ဖြင့် configure လုပ်ပါ။ |
| ရွေးချယ်စရာမရှိခြင်း သို့မဟုတ် စာသားဗလာဖြစ်ခြင်း | App သည် ရည်ရွယ်ချက်ရှိရှိ အလုပ်မအောင်မြင်စေသည်။ Model နှင့် runtime log များကို စစ်ဆေးပါ။ |

## Source နှင့် ကိုးကားချက်များ

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): တစ်ကြိမ်သာ လုပ်ဆောင်သော Spring Boot runner။
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): သတ်မှတ်အမျိုးအစားပါသော ရှာဖွေမှုနှင့် local chat completion များ။
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP contract၊ runner နှင့် live test များ။
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): cache ထဲရှိ model ကို ရွေးချယ်ခြင်းနှင့် cleanup ပါဝင်သော တရားဝင် SDK REST server။
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): စစ်ဆေးအတည်ပြုထားသော Windows x64 native-runtime အစားထိုးနည်း။
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), နှင့် [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): configuration နှင့် dependency များ။
- [Foundry Local REST ပေါင်းစည်းမှု](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 release နှင့် migration မှတ်စုများ](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [အခန်း 04: လက်တွေ့နမူနာများ](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->