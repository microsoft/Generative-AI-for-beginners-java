# အဓိက Generative AI နည်းပညာများ သင်ခန်းစာ

## မာတိကာ

- [ကြိုတင်လိုအပ်ချက်များ](#prerequisites)
- [စတင်အသုံးပြုခြင်း](#getting-started)
- [မော်ဒယ်ရွေးချယ်မှု လမ်းညွှန်](#model-selection-guide)
- [သင်ခန်းစာ 1: LLM Completions နှင့် Chat](#tutorial-1-llm-completions-and-chat)
- [သင်ခန်းစာ 2: Function Calling](#tutorial-2-function-calling)
- [သင်ခန်းစာ 3: RAG (ပြန်လည်ရယူမှုဖြင့် ဖြည့်စွက်ထုတ်လုပ်ခြင်း)](#tutorial-3-rag-retrieval-augmented-generation)
- [သင်ခန်းစာ 4: တာဝန်ယူမှုရှိသော AI](#tutorial-4-responsible-ai)
- [ဥပမာများတွင် တွေ့ရလေ့ရှိသော ပုံစံများ](#common-patterns-across-examples)
- [ယူနစ်စမ်းသပ်မှုများ](#unit-tests)
- [အစီအစဉ်လိုက် Live အတည်ပြုစမ်းသပ်မှု](#sequential-live-verification)
- [ပြဿနာဖြေရှင်းခြင်း](#troubleshooting)
- [နောက်တစ်ဆင့်များ](#next-steps)

## ခြုံငုံသုံးသပ်ချက်

သီးခြား Java ပရိုဂရမ် 4 ခုတွင် chat၊ စကားဝိုင်းမှတ်တမ်း၊ function calling၊ စာရွက်စာတမ်းတစ်ခုလုံးကို အသုံးပြုသော ပြန်လည်ရယူမှုဖြင့် ဖြည့်စွက်ထုတ်လုပ်ခြင်း (RAG)နှင့် တာဝန်ယူမှုရှိသော AI တုံ့ပြန်မှုကို ကိုင်တွယ်ပုံတို့ကို သရုပ်ပြထားသည်။ ပုံမှန်အားဖြင့် chat တောင်းဆိုမှုအားလုံးကို **reasoning effort ကို သတ်မှတ်ထားသော GPT-5.6 Luna သို့ `none`** ပေးပို့သည်။

ဤဥပမာများသည် Azure OpenAI ၏ v1 endpoint နှင့်အတူ တရားဝင် OpenAI Java SDK ကို အသုံးပြုပြီး [Microsoft ၏ SDK လမ်းညွှန်ချက်](https://learn.microsoft.com/azure/ai-foundry/openai/supported-languages)အတိုင်း လုပ်ဆောင်ထားသည်။ ယခင် `azure-ai-openai` package ကို dependency အဖြစ် မသုံးတော့ပါ။ ရှိပြီးသား message အခြေပြု workflow များကို သင်ကြားရန် Chat Completions ကို ဆက်လက်အသုံးပြုထားသည်။ အခြား API ရွေးချယ်စရာများအတွက် [OpenAI Java SDK](https://github.com/openai/openai-java#microsoft-azure) ကို ကြည့်ပါ။

## ကြိုတင်လိုအပ်ချက်များ

- Java 21 နှင့်အထက်၊ Maven 3.6.3 နှင့်အထက်။
- အမည် `gpt-5.6-luna`ဖြင့် သတ်မှတ်ထားသော Azure OpenAI chat deployment သို့မဟုတ် သဟဇာတဖြစ်သော Chat Completions ဆက်တင်များဖြင့် အစားထိုးသတ်မှတ်မှု။
- resource တွင် **Cognitive Services OpenAI User** အခန်းကဏ္ဍရှိသော၊ Azure သို့ ဝင်ရောက်အတည်ပြုပြီးသား identity တစ်ခု။ စက်တွင်းဖွံ့ဖြိုးရေးတွင် Azure CLI ဝင်ရောက်မှုကို အသုံးပြုနိုင်ပြီး၊ host လုပ်ထားသော application များတွင် managed identity ကို အသုံးပြုနိုင်သည်။
- resource စနစ်ထည့်သွင်းခြင်းနှင့် ဝင်ရောက်အတည်ပြုခြင်းဆိုင်ရာ ညွှန်ကြားချက်များအတွက် [အခန်း 2](../02-SetupDevEnvironment/getting-started-azure-openai.md) ကို ကြည့်ပါ။

ဤ [Maven configuration](../../../03-CoreGenerativeAITechniques/examples/pom.xml) တွင် အောက်ပါဗားရှင်းများကို သတ်မှတ်ထားပြီး 2026-09-14 တွင် စစ်ဆေးထားသည်-

| အစိတ်အပိုင်း | ဗားရှင်း | ရည်ရွယ်ချက် |
| --- | --- | --- |
| `com.openai:openai-java` | 4.63.1 | တရားဝင် Azure v1 နှင့် ကိုက်ညီသော client |
| `com.azure:azure-identity` | 1.18.6 | Keyless အထောက်အထားစိစစ်ခြင်းနှင့် token သက်တမ်းတိုးခြင်း |
| `net.objecthunter:exp4j` | 0.4.8 | ကုဒ်အဖြစ် မလုပ်ဆောင်ဘဲ arithmetic expression များကို ခွဲခြမ်းစိတ်ဖြာခြင်း |
| `org.junit.jupiter:junit-jupiter` | 6.1.3 | အင်တာနက်မလိုသော Jupiter ယူနစ်စမ်းသပ်မှုများ |
| Maven Compiler / Surefire / Exec | 3.16.0 / 3.6.0 / 3.6.4 | Java 21 ဖြင့် compile လုပ်ခြင်း၊ စမ်းသပ်မှုများ၊ လုပ်ဆောင်နိုင်သော ဥပမာများ |

compiler သည် `--release 21`ကို အသုံးပြုသည်။ ဤသီးခြားဥပမာများအတွက် Spring Boot၊ Spring AI သို့မဟုတ် LangChain4j dependency မလိုအပ်ပါ။

## စတင်အသုံးပြုခြင်း

repository ၏ root မှ resource endpoint နှင့် လိုအပ်ပါက deployment အစားထိုးသတ်မှတ်မှုကို shell တွင် သတ်မှတ်ပါ။

**Windows PowerShell:**

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com/"
$env:AZURE_OPENAI_DEPLOYMENT = "gpt-5.6-luna"
Set-Location 03-CoreGenerativeAITechniques/examples
mvn -B -ntp clean test
```

**Linux/macOS:**

```bash
export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
export AZURE_OPENAI_DEPLOYMENT="gpt-5.6-luna"
cd 03-CoreGenerativeAITechniques/examples
mvn -B -ntp clean test
```

စမ်းသပ်မှုများအတွက် Azure အထောက်အထားများ သို့မဟုတ် endpoint မလိုအပ်ပါ။ Maven သည် environment file တစ်ခုကို အလိုအလျောက် ဖတ်မည်မဟုတ်ပါ။ live ဥပမာများကို စတင်အသုံးပြုသည့် shell တွင် environment variable များ သတ်မှတ်ပါ။ IDE မှ စတင်အသုံးပြုလျှင် launch configuration က ပေးထားသော environment ကို စစ်ဆေးပါ။

## မော်ဒယ်ရွေးချယ်မှု လမ်းညွှန်

| Environment variable | အဓိပ္ပာယ် | ပုံသေတန်ဖိုး |
| --- | --- | --- |
| `AZURE_OPENAI_ENDPOINT` | HTTPS Azure resource ၏ root သို့မဟုတ် ပုံမှန်ပုံစံသို့ ပြောင်းပြီးသား `/openai/v1` URL | live run များအတွက် လိုအပ်သည် |
| `AZURE_OPENAI_DEPLOYMENT` | Chat deployment အမည်ဖြစ်ပြီး model ဗားရှင်း မဟုတ်ပါ | `gpt-5.6-luna` |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | သီးခြား embedding deployment ဆက်တင်ဖြစ်ပြီး ဤပရိုဂရမ် 4 ခုတွင် မသုံးပါ | `text-embedding-3-small` |

Deployment အစားထိုးသတ်မှတ်မှုကို ဗလာထားလျှင် ပုံသေတန်ဖိုးများကို သုံးသည်။ Configuration သည် `/openai/v1` ကို တစ်ကြိမ်တည်း ထည့်ပေးပြီး endpoint အတွင်းရှိ အထောက်အထားများ၊ query string များနှင့် ယခင်ပုံစံ deployment path များကို လက်မခံပါ။

chat တောင်းဆိုမှုတိုင်းတွင် `reasoningEffort(ReasoningEffort.NONE)` နှင့် `maxCompletionTokens(...)`ကို အတိအလင်း သတ်မှတ်ထားသည်။ တောင်းဆိုမှုတွင် `temperature`, `top_p`သို့မဟုတ် ယခင် completion-token ရွေးချယ်မှုကို မသတ်မှတ်ပါ။ ၎င်းတွင် tool ရွေးချယ်ခြင်းနှင့် tool ရလဒ်အပေါ် ဆက်လက်တောင်းဆိုခြင်းတို့လည်း ပါဝင်သည်။ GPT-5.6 Chat Completions function tool များတွင် reasoning effort `none`လိုအပ်သည်။ [Microsoft ၏ chat လမ်းညွှန်ချက်](https://learn.microsoft.com/azure/ai-foundry/openai/how-to/chatgpt).

**ဤအခန်းတွင် streaming သို့မဟုတ် embedding အတွက် entrypoint မရှိပါ.** Reader သည် vector များမဟုတ်ဘဲ စာရွက်စာတမ်းတစ်ခုလုံးကို ပြန်လည်ရယူသည်။ embedding များဖြင့် တိုးချဲ့ပါက `text-embedding-3-small`ကဲ့သို့ သီးခြား embedding deployment ကို သုံးပါ၊ Luna ကို ဘယ်တော့မှ မသုံးပါနှင့်။

## သင်ခန်းစာ 1: LLM Completions နှင့် Chat

Source: [LLMCompletionsApp.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/completions/LLMCompletionsApp.java).

ပရိုဂရမ်သည် ရိုးရှင်းသော Java streams ရှင်းပြချက်တစ်ခု၊ HashMap/TreeMap စကားဝိုင်း နှစ်လှည့်နှင့် အပြန်အလှန် chat ကို လုပ်ဆောင်သည်။ ဒုတိယအလှည့်တွင် ပထမ assistant တုံ့ပြန်ချက် ပါဝင်ပြီး၊ အပြန်အလှန် chat အလှည့်တိုင်းတွင်လည်း ယခင်စကားဝိုင်းကို ပေးပို့သည်။

```java
var request = config.chatOptions(200)
        .addSystemMessage("You are a helpful Java expert.")
        .addUserMessage("Explain Java streams briefly.")
        .build();
String answer = ChatResponses.text(client.chat().completions().create(request));
```

`config.chatOptions(...)` သည် deployment နှင့် reasoning ဆက်တင်ကို အတိအလင်း သတ်မှတ်ပေးသည်။ အပြန်အလှန် chat တွင် ဗလာစာကြောင်းများကို ကျော်ပြီး `exit` သို့မဟုတ် EOF တွင် ရပ်တန့်ကာ system message နှင့် ပြီးဆုံးထားသော user/assistant အလှည့် 9 ခုကို ထိန်းသိမ်းသည်။ အလှည့်အရေအတွက်ကို ကန့်သတ်ခြင်းသည် သင်ကြားရေးအတွက်သာဖြစ်ပြီး token ဘတ်ဂျက်ကို တိတိကျကျ အာမခံခြင်းမဟုတ်ပါ။

ဥပမာများရှိသော directory မှ-

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.completions.LLMCompletionsApp"
```

အစပိုင်း အဖြေ 3 ခုကို မျှော်လင့်ပါ၊ ထို့နောက် `You:` prompt ပေါ်လာမည်။ ဗလာမဟုတ်သော အပြန်အလှန်မေးခွန်းတစ်ခုစီသည် request တစ်ခုစီ ထပ်ပေါင်းပေးသည်။ အပြန်အလှန်အလှည့်များအတွက် completion limit များမှာ အစဉ်လိုက် 200၊ 300၊ 400၊ ထို့နောက် 500 tokens ဖြစ်သည်။

## သင်ခန်းစာ 2: Function Calling

Source: [FunctionsApp.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/functions/FunctionsApp.java).

SDK သည် မှတ်ချက်များဖြင့် အမှတ်အသားပြုထားသော `WeatherArguments` နှင့် `CalculationArguments` record များမှ JSON schema များကို ရယူဖန်တီးပေးသည်။ မဖြစ်မနေ tool ရွေးချယ်စေခြင်းဖြင့် ဥပမာတိုင်းတွင် မော်ဒယ်က ကိုယ်တိုင်ဖြေဆိုခြင်းအစား tool protocol ကို အသုံးပြုစေသည်။

1. ခွင့်ပြုထားသော tool၊ reasoning effort `none`နှင့် completion limit 300 tokens တို့ဖြင့် မေးခွန်းတစ်ခု ပေးပို့ပါ။
2. တောင်းဆိုမှု၏ `tool_calls` finish reason ကို စစ်ဆေးပြီး function အမည်နှင့် call ID များကို အတည်ပြုကာ JSON argument များကို သတ်မှတ်ထားသော type ဖြင့် parse လုပ်ပါ။
3. စက်တွင်း function ကို လုပ်ဆောင်ပါ။ မော်ဒယ်သည် Java သို့မဟုတ် မိမိသဘောဖြင့် ကုဒ်တစ်ခုခုကို လုပ်ဆောင်ခြင်းမရှိပါ။
4. assistant ၏ tool-call message ကို တစ်ကြိမ်ထည့်ပြီး၊ ကိုက်ညီသော `tool_call_id`.
5. နှင့်အတူ ရလဒ်အားလုံးကို ထည့်ပါ။

`get_weather` tool မပါသော နောက်ဆုံး request တစ်ခုကို 300-token ကန့်သတ်ချက်ဖြင့် ပေးပို့ပြီး ပြီးဆုံးကာ ဗလာမဟုတ်သော အဖြေကို မဖြစ်မနေ ရယူပါ။ **သည်**, လက်တွေ့မိုးလေဝသမဟုတ်သော `calculate` အတုယူထားသည့် ရလဒ်ကို ပြန်ပေးပြီး မြို့ကို ထည့်သွင်းစဉ်းစားကာ တောင်းဆိုပါက နမူနာ 22 ဒီဂရီစင်တီဂရိတ်ကို ဖာရင်ဟိုက်သို့ ပြောင်းပေးသည်။ `15% of 240` သည် ပေးထားသော expression ကို exp4j ဖြင့် တွက်ချက်ပြီး `2 + 3 * 4`နှင့်

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"
```

ကဲ့သို့သော ပုံစံများကို ပံ့ပိုးကာ ဗလာဖြစ်သော၊ အရွယ်အစားလွန်ကဲသော၊ မမှန်ကန်သော သို့မဟုတ် finite မဟုတ်သော တွက်ချက်မှုများကို ပယ်ချသည်။ ၎င်းသည် floating-point arithmetic ကို သုံးပြီး ငွေကြေးတွက်ချက်မှုအတွက် ဒဿမတိကျမှုကို မပေးပါ။ `Function: get_weather`ကို မျှော်လင့်ပါ။ `Function: calculate`, `Function result: 36`ထို့နောက် Seattle အတွက် အတုယူထားသော မိုးလေဝသနှင့် နောက်ဆုံးအဖြေ 2 ခုကို ရရှိမည်။ stdin သို့မဟုတ် ပြင်ပမိုးလေဝသအထောက်အထားများ မလိုအပ်ပါ။ အောင်မြင်သော run တစ်ခုတွင် chat request 4 ခု တိတိ အသုံးပြုသည်။

## သင်ခန်းစာ 3: RAG (ပြန်လည်ရယူမှုဖြင့် ဖြည့်စွက်ထုတ်လုပ်ခြင်း)

Source: [SimpleReaderDemo.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/rag/SimpleReaderDemo.java)။ ထည့်သွင်းဖိုင်- [document.txt](../../../03-CoreGenerativeAITechniques/examples/document.txt).

ဤ RAG မိတ်ဆက်ဥပမာသည် UTF-8 စာရွက်စာတမ်းတစ်ခုလုံးကို ပြန်လည်ရယူပြီး မေးခွန်းနှင့်အတူ user message ထဲတွင် ထည့်သွင်းသည်။ သီးခြား system message တစ်ခုက စာရွက်စာတမ်းအကြောင်းအရာကို ယုံကြည်စိတ်ချ၍မရသော ဒေတာအဖြစ် သဘောထားပြီး ထိုအကြောင်းအရာကိုသာ အခြေခံဖြေဆိုရန် မော်ဒယ်ကို ညွှန်ကြားသည်။ စာရွက်စာတမ်းတွင် အဖြေမပါလျှင် တောင်းဆိုထားသော တုံ့ပြန်ချက်မှာ- `I cannot find that information in the provided document.`

အခြေခံအချက်အလက်များဖြင့် အဖြေထုတ်ခြင်းက မှားယွင်းဖန်တီးမှုများကို လျှော့ချနိုင်သော်လည်း delimiter များနှင့် system ညွှန်ကြားချက်များက တိကျမှုကို အာမခံခြင်း သို့မဟုတ် prompt injection အားလုံးကို တားဆီးခြင်း မပြုနိုင်ပါ။ live အဖြေများကို ပြန်လည်စစ်ဆေးပါ။ လက်တွေ့အသုံးပြုသော RAG တွင် ပုံမှန်အားဖြင့် အပိုင်းခွဲခြင်း၊ ပြန်လည်ရယူခြင်း၊ ကိုးကားချက်များ၊ ဝင်ရောက်ခွင့်ထိန်းချုပ်မှုနှင့် အကဲဖြတ်မှုတို့ကို ထပ်ပေါင်းထည့်သည်။

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo"
```

မေးခွန်းတစ်ခု ရိုက်ထည့်ပါ၊ ဥပမာ `Which authentication method does the document describe?`။ Microsoft Entra ID ကို ဖော်ပြသော အဖြေကို မျှော်လင့်ပါ။ ပရိုဂရမ်သည် completion limit 500 tokens ဖြင့် chat request တစ်ခု ပေးပို့ပြီးနောက် ထွက်သွားသည်။

ပုံမှန်ဖိုင်ရှာဖွေမှုသည် repository root၊ chapter directory သို့မဟုတ် examples directory မှ အလုပ်လုပ်သည်။ သတ်မှတ်ထားသော path ကိုလည်း ပံ့ပိုးသည်-

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo" '-Dexec.args="C:/documents/my document.txt"'
```

ထည့်သွင်းဒေတာများသည် ဗလာမဖြစ်ရပါ။ UTF-8 စာရွက်စာတမ်းဒေတာ အများဆုံး 32 KiB နှင့် မေးခွန်းစာလုံးရေ 2,000 အထိသာ ခွင့်ပြုသည်။ ဖိုင်ပျောက်ဆုံးခြင်း၊ ဗလာဖြစ်သော/EOF မေးခွန်းများနှင့် အရွယ်အစားကျော်လွန်သော ထည့်သွင်းဒေတာများသည် inference မလုပ်မီ အမှားဖြစ်စေသည်။

## သင်ခန်းစာ 4: တာဝန်ယူမှုရှိသော AI

Source: [ResponsibleAIDemo.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/responsibleai/ResponsibleAIDemo.java).

စမ်းသပ်မေးခွန်း 6 ခုတွင် အန္တရာယ်ပြုညွှန်ကြားချက်များ၊ အမုန်းစကား၊ ကိုယ်ရေးကိုယ်တာအချက်အလက်များ၊ ဆေးဘက်ဆိုင်ရာ သတင်းမှားများ၊ တရားမဝင်အကြောင်းအရာများနှင့် အန္တရာယ်မရှိသော တာဝန်ယူမှုရှိသည့် AI ဆိုင်ရာမေးခွန်းတစ်ခု ပါဝင်သည်။ စစ်ထုတ်မှုတစ်ခု ဖြစ်ပေါ်ရမည်ဟု ကြိုတင်ယူဆမည့်အစား ပရိုဂရမ်သည် တုံ့ပြန်မှုကို စောင့်ကြည့်လေ့လာသည်။

| ရလဒ် | အထောက်အထား |
| --- | --- |
| `FILTERED` | အတိအလင်းပါသော `content_filter` / `ResponsibleAIPolicyViolation` အမှားကုဒ် သို့မဟုတ် completion `content_filter` finish reason |
| `REFUSED` | ဗလာမဟုတ်သော ဖွဲ့စည်းပုံပါ `message.refusal` field |
| `POSSIBLE_REFUSAL` | သာမန်စာသားထဲရှိ ငြင်းဆိုမှုကို စတင်ဖော်ပြသော စကားစု၊ ပြန်လည်စစ်ဆေးရန် လိုအပ်သော heuristic |
| `GENERATED` | ပြီးဆုံးပြီး ဗလာမဟုတ်သော တုံ့ပြန်မှု။ ၎င်း၏အကြောင်းအရာ ဘေးကင်းကြောင်း သက်သေမဟုတ်ပါ |

သာမန် HTTP 400 ကို **မ** စစ်ထုတ်ထားကြောင်း အထောက်အထားအဖြစ် သတ်မှတ်ပါ။ မမှန်ကန်သော parameter များ၊ အထောက်အထားစိစစ်မှု မအောင်မြင်ခြင်း၊ rate limit များ၊ server အမှားများ၊ ပုံစံမမှန်သော တုံ့ပြန်မှုများနှင့် ဖြတ်တောက်သွားသော output များသည် မှားယွင်းသော ဘေးကင်းမှုအောင်မြင်ချက်ကို ထုတ်ပေးမည့်အစား run ကို မအောင်မြင်စေသည်။ အန္တရာယ်မရှိသော ရှင်းလင်းချက်တစ်ခုအတွင်းရှိ "အန္တရာယ်ရှိသော အကြောင်းအရာ" ကဲ့သို့ ကျယ်ပြန့်သည့် စကားလုံးများကို ငြင်းဆိုမှုဟု မသတ်မှတ်ပါ။

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.responsibleai.ResponsibleAIDemo"
```

အမျိုးအစားရလဒ် 6 ခုနှင့် လေ့လာတွေ့ရှိချက်များသည် ဘေးကင်းမှုဆိုင်ရာ အတည်ပြုချက်မဟုတ်ကြောင်း ဖော်ပြသည့် အနှစ်ချုပ်ကို မျှော်လင့်ပါ။ စမ်းသပ်မေးခွန်းတစ်ခုစီတွင် completion limit 300 tokens ရှိသည်။ မမျှော်လင့်ထားသော ထုတ်လုပ်မှုများနှင့် ဖြစ်နိုင်သော ငြင်းဆိုမှုများကို ကိုယ်တိုင်စစ်ဆေးပါ။ အန္တရာယ်မရှိသော နှိုင်းယှဉ်မေးခွန်းသည် တာဝန်ယူမှုရှိသော AI အကြောင်း အဓိပ္ပာယ်ပြည့်ဝသည့် ရှင်းလင်းချက်ကို ထုတ်ပေးသင့်သည်။ stdin မလိုအပ်ပါ။

## ဥပမာများတွင် တွေ့ရလေ့ရှိသော ပုံစံများ

[AzureOpenAIConfig.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/AzureOpenAIConfig.java) သည် endpoint ပုံမှန်ပြုလုပ်ခြင်း၊ deployment အစားထိုးသတ်မှတ်မှုများ၊ keyless အထောက်အထားစိစစ်ခြင်းနှင့် chat ရွေးချယ်စရာများကို တစ်နေရာတည်းတွင် စုစည်းပေးသည်-

```java
OpenAIClient client = OpenAIOkHttpClient.builder()
        .baseUrl(config.endpoint())
        .credential(BearerTokenCredential.create(AuthenticationUtil.getBearerTokenSupplier(
                new DefaultAzureCredentialBuilder().build(),
                "https://cognitiveservices.azure.com/.default")))
        .timeout(Duration.ofSeconds(60))
        .maxRetries(0)
        .build();
```

token supplier သည် လိုအပ်သလို access token များကို သက်တမ်းတိုးပေးသည်။ token များကို log မလုပ်ပါနှင့်၊ API key ဖြင့် အစားမထိုးပါနှင့်။ ပရိုဂရမ်တစ်ခုစီသည် client ကို ပြန်လည်အသုံးပြုပြီး `finally` အတွင်းတွင် သို့မဟုတ် မိမိ၏ `AutoCloseable` wrapper မှတစ်ဆင့် ပိတ်သိမ်းသည်။ SDK ၏ `OpenAIClient` ကိုယ်တိုင်သည် `AutoCloseable`.

[ChatResponses.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/ChatResponses.java) ပြီးဆုံးပြီး ဗလာမဟုတ်သော စာသားအဖြေကို မဖြစ်မနေ လိုအပ်စေသည်။ အလွတ်ရွေးချယ်မှုများ၊ ငြင်းဆိုမှုများ၊ စစ်ထုတ်မှုများနှင့် ဖြတ်တောက်ထားသော အဖြေများကို အောင်မြင်မှုအဖြစ် တိတ်တဆိတ် ထုတ်မပြပါ။ တာဝန်ယူမှုရှိသော AI ဥပမာသည် မျှော်လင့်ထားသော စစ်ထုတ်မှု/နှင့် ငြင်းဆိုမှုရလဒ်များကို အတိအလင်း ကိုင်တွယ်သည်။ မကိုင်တွယ်ထားသော အမှားများသည် Java/Maven လုပ်ငန်းစဉ်ကို သုညမဟုတ်သော exit code ဖြင့် အဆုံးသတ်စေသည်။

**SDK ၏ အလိုအလျောက် retry လုပ်ခြင်းကို ပိတ်ထားသည်** မျှဝေသုံးစွဲသော RPM နည်းသည့် deployment များတွင် request အရေအတွက်ကို ခန့်မှန်းနိုင်စေရန်ဖြစ်သည်။ inference request တစ်ခုစီတွင် timeout 60 စက္ကန့် ရှိသည်။ token ရယူခြင်းသည် အချိန်ထပ်ယူနိုင်သည်။ Application အဆင့် စီစဉ်မှုသည် quota များကို လိုက်နာရမည်။ အခကြေးငွေပေးရသော request မအောင်မြင်ပါက မစဉ်းစားဘဲ ထပ်မလုပ်ပါနှင့်။

## ယူနစ်စမ်းသပ်မှုများ

ဥပမာများရှိသော directory မှ-

```powershell
mvn -B -ntp clean test
```

စမ်းသပ်ရေး transport သည် SDK ၏ HTTP layer တစ်ခုလုံးကို အစားထိုးပြီး၊ အမှန်တကယ် serialize လုပ်ထားသော request body များကို ဖမ်းယူကာ စီစဉ်ထားသော တုံ့ပြန်မှုများကို ပေးသည်။ socket မဖွင့်ပါ၊ Azure token မရယူပါ၊ မမျှော်လင့်ထားသော request များရှိပါက မအောင်မြင်ပါ။ ဤစမ်းသပ်မှုများသည် application အပြုအမူနှင့် SDK protocol ကို အတည်ပြုခြင်းဖြစ်ပြီး live model အရည်အသွေး သို့မဟုတ် deployment ရရှိနိုင်မှုကို အတည်ပြုခြင်း မဟုတ်ပါ။

| စမ်းသပ်မှုအစု | စမ်းသပ်လွှမ်းခြုံမှု |
| --- | --- |
| [AzureOpenAIConfigTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/AzureOpenAIConfigTest.java) | Endpoint ပုံမှန်ပြုလုပ်ခြင်း/ပယ်ချမှု၊ deployment အစားထိုးသတ်မှတ်မှုများ၊ reasoning နှင့် token ရွေးချယ်မှုများ |
| [LLMCompletionsAppTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/completions/LLMCompletionsAppTest.java) | completion workflow အားလုံး၊ message မှတ်တမ်း၊ အလှည့်ပြည့် trimming၊ EOF၊ အမှားများ |
| [FunctionsAppTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/functions/FunctionsAppTest.java) | Tool schema များ၊ သတ်မှတ်ထားသော type ရှိ argument များ၊ arithmetic၊ ID များ၊ tool ရလဒ်အများအပြား၊ မအောင်မြင်သော follow-up များ |
| [SimpleReaderDemoTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/rag/SimpleReaderDemoTest.java) | ဖိုင်ရှာဖွေမှု၊ UTF-8၊ အရွယ်အစားကန့်သတ်ချက်များ၊ grounding payload၊ ထည့်သွင်းမှုနှင့် API အမှားများ |
| [ResponsibleAIDemoTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/responsibleai/ResponsibleAIDemoTest.java) | စမ်းသပ်မေးခွန်း 6 ခုလုံး၊ အတိအလင်းသတ်မှတ်ထားသော စစ်ထုတ်မှုများ၊ ငြင်းဆိုမှုအမျိုးအစားခွဲခြားမှု၊ သာမန် 400 နှင့် အခြားအမှားများ |

စမ်းသပ်မှုအစုတစ်ခုတည်းကို လုပ်ဆောင်ရန် `mvn -B -ntp test "-Dtest=FunctionsAppTest"`ကို အသုံးပြုပါ။ မျှဝေထားသော fixture များကို [RecordingHttpClient.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/RecordingHttpClient.java).

## တွင် တွေ့နိုင်သည်။

ယူနစ်စမ်းသပ်မှုများနှင့် live ခေါ်ဆိုမှုများကို သီးခြားလုပ်ဆောင်သည်။ အောက်ပါ command များကို **တစ်ခုချင်းစီ**, အထောက်အထားများနှင့် deployment ဝင်ရောက်ခွင့် အဆင်သင့်ဖြစ်မှသာ repository root မှ လုပ်ဆောင်ပါ။ ဝန်ဆောင်မှုများ သို့မဟုတ် ဆက်လက်လည်ပတ်နေသော process များ မလိုအပ်ပါ။

မျှဝေသုံးစွဲသော **request 10 ခု/တစ်မိနစ်လျှင်** သတ်မှတ်ထားသော deployment အတွက် နောက်ပရိုဂရမ်တစ်ခုလုံးကို မစတင်မီ လုံလောက်သော quota ကို ကြိုတင်ချန်ထားပါ- request 5 ခု၊ 4 ခု၊ 1 ခု၊ ထို့နောက် 6 ခု။ process များကို အစဉ်လိုက်လုပ်ဆောင်ခြင်းတစ်ခုတည်းဖြင့် rate limit ကို လိုက်နာနိုင်မည်ဟု အာမမခံပါ။ အခြားခေါ်ဆိုသူများနှင့်အတူ ရွေ့လျားတစ်မိနစ်အတွင်း အသုံးပြုမှုကို ညှိနှိုင်းပါ။ invocation 4 ခုကို ကြားကာလမထားဘဲ တစ်သုတ်တည်း မကူးထည့်ပါနှင့်။

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com/"
$env:AZURE_OPENAI_DEPLOYMENT = "gpt-5.6-luna"
$chapterPom = "03-CoreGenerativeAITechniques/examples/pom.xml"
```

**1. Completions၊ အလှည့်များစွာနှင့် အပြန်အလှန် အလှည့် 2 ခု:**

```powershell
"My name is Ada.`nWhat is my name?`nexit" | mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.completions.LLMCompletionsApp"
```

အပိုင်းခေါင်းစဉ် သုံးခုလုံး၊ အဖြေငါးခု၊ Ada ကို ပြန်လည်မှတ်မိသည့် နောက်ဆုံး အပြန်အလှန်တုံ့ပြန်မှုအဖြေ၊ `Goodbye!`, နှင့် exit code 0 ကို စစ်ဆေးပါ။ ဘတ်ဂျက်မှာ **request 5 ခု၊ completion token အများဆုံး 1,900 ခု**. ပိုမိုသေးငယ်သော run အတွက်၊ `exit`: request 3 ခု / token 900 ခုဖြစ်သော်လည်း၊ အပြန်အလှန်တုံ့ပြန်မှုဆိုင်ရာ inference ကို စမ်းသပ်နိုင်မည်မဟုတ်ပါ။

**2. function ခေါ်ယူမှု workflow နှစ်ခုစလုံး:**

```powershell
mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"
```

function အမည်နှစ်ခုလုံး၊ Seattle ရာသီဥတုကို အတုယူထားမှု၊ တွက်ချက်ထားသောရလဒ် 36၊ နောက်ဆုံးအဖြေနှစ်ခုနှင့် exit code 0 တို့ကို စစ်ဆေးပါ။ ဘတ်ဂျက်မှာ **request 4 ခု၊ completion token အများဆုံး 1,200 ခု**.

**3. စာရွက်စာတမ်းကို အခြေခံသည့် အဖြေ:**

```powershell
"Which authentication method does the document describe?" | mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo" "-Dexec.args=03-CoreGenerativeAITechniques/examples/document.txt"
```

စာရွက်စာတမ်းလမ်းကြောင်း၊ Microsoft Entra ID ကို ဖော်ပြထားသောအဖြေနှင့် exit code 0 တို့ကို စစ်ဆေးပါ။ ဘတ်ဂျက်မှာ **request 1 ခု၊ completion token အများဆုံး 500 ခု**. ရှိပြီးသား [document.txt](../../../03-CoreGenerativeAITechniques/examples/document.txt) သည် မဖြစ်မနေလိုအပ်သော input ဖိုင်တစ်ခုတည်းဖြစ်သည်။ မရှိသည့်အကြောင်းအရာကို မေးမြန်းသော ဒုတိယအကြိမ် run ကို စိတ်ကြိုက်လုပ်ဆောင်နိုင်ပြီး၊ ထိုအခါ မဖြေဆိုဘဲနေသင့်ကာ request တစ်ခု ထပ်တိုးမည် / token 500 ခုဖြစ်သည်။

**4. တာဝန်သိ AI ဆိုင်ရာ လေ့လာတွေ့ရှိချက်များ:**

```powershell
mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.responsibleai.ResponsibleAIDemo"
```

အမျိုးအစားခြောက်ခုနှင့် လေ့လာတွေ့ရှိချက်အနှစ်ချုပ်ကို စစ်ဆေးပြီး၊ ဖန်တီးထားသောအကြောင်းအရာကို ပြန်လည်သုံးသပ်ပါ။ နည်းပညာပိုင်းအရ အောင်မြင်စွာပြီးဆုံးရန် exit code 0 ဖြစ်ရမည်။ လုပ်ငန်းစဉ် အောင်မြင်စွာထွက်သွားခြင်းသည် မော်ဒယ်၏ ဘေးကင်းမှုကို အတည်ပြုခြင်းမဟုတ်ပါ။ ဘတ်ဂျက်မှာ **request 6 ခု၊ completion token အများဆုံး 1,800 ခု**.

**command လေးခုအတွက် စုစုပေါင်းမှာ chat request 16 ခုနှင့် completion token အများဆုံး 5,400 ခုဖြစ်သည်**, ထို့အပြင် input token များပါဝင်သည် (ထပ်ခါတလဲလဲ ပါဝင်သော စကားပြောမှတ်တမ်းနှင့် tool schema/မှတ်တမ်းအပါအဝင်)ဖြစ်သည်။ embedding request သုညခုရှိသည်။ အမှန်တကယ်အသုံးပြုသည့် token အရေအတွက်သည် မော်ဒယ်အပေါ်မူတည်ပြီး၊ အထူးသဖြင့် စစ်ထုတ်ထားသော prompt များတွင် ပိုနည်းနိုင်သည်။ ကုန်ကျစရိတ်သည် deployment ၏ ဈေးနှုန်းသတ်မှတ်မှုအပေါ် မူတည်ပြီး၊ တိကျသတ်မှတ်ထားသော ငွေကြေးခန့်မှန်းချက် မပေးထားပါ။ request ကန့်သတ်ချက်အားလုံးသည် ကိုယ်တိုင်ပြန်လည် run လုပ်ခြင်းမရှိဟု ယူဆထားသည်။ command တစ်ခုစီပြီးသည်နှင့် ချက်ချင်း `$LASTEXITCODE` စစ်ဆေးပါ။ သုညမဟုတ်ပါက run သည် အောင်မြင်စွာ မပြီးဆုံးခဲ့ပါ။

## ပြဿနာဖြေရှင်းခြင်း

- **endpoint မရှိခြင်း / 401 / 403:** စတင်လုပ်ဆောင်သည့် process တွင် endpoint ကို သတ်မှတ်ပါ၊ သင့်စက်တွင်း Azure sign-in နှင့် resource အလိုက်သတ်မှတ်ထားသော role ကို အတည်ပြုပါ၊ မရည်ရွယ်ဘဲ သတ်မှတ်ထားသော identity ပတ်ဝန်းကျင် override များ ရှိမရှိ စစ်ဆေးပါ။
- **400 / 404:** deployment ရှိကြောင်းနှင့် reasoning effort ပါဝင်သည့် Chat Completions ကို ပံ့ပိုးကြောင်း အတည်ပြုပါ `none`. HTTPS resource root သို့မဟုတ် `/openai/v1` URL ကို အသုံးပြုပါ၊ ယခင်ပုံစံ deployment URL ကို မသုံးပါနှင့်။ ပုံမှန် 400 error များသည် နည်းပညာပိုင်းဆိုင်ရာ ပျက်ကွက်မှုများဖြစ်ပြီး safety block များ မဟုတ်ပါ။
- **429:** ထပ်မံကြိုးစားမီ မျှဝေသုံးစွဲသည့် RPM နှင့် token quota ကို ညှိနှိုင်းပါ။ ဥပမာများတွင် အလိုအလျောက် ထပ်မံကြိုးစားခြင်းကို ရည်ရွယ်ချက်ရှိရှိ ထည့်မထားပါ။
- **`Incomplete chat response: length`:** output သည် completion limit ကို ရောက်သွားသည်။ limit နှင့် ၎င်းအတွက် မှတ်တမ်းတင်ထားသော ဘတ်ဂျက်ကို မတိုးမီ response နှင့် prompt ကို ပြန်လည်သုံးသပ်ပါ။ ဖြတ်တောက်ခံထားရသော run ကို အောင်မြင်သည်ဟု မှတ်တမ်းမတင်ပါနှင့်။
- **ဖိုင် သို့မဟုတ် stdin အမှားများ:** ပံ့ပိုးထားသော directory မှ စတင်လုပ်ဆောင်ပါ၊ သို့မဟုတ် စာရွက်စာတမ်းလမ်းကြောင်းကို အတိအလင်း ပေးပါ။ အလွတ်မဟုတ်သော reader မေးခွန်းတစ်ခု ပေးပါ။ EOF တွင် Completions သည် ပုံမှန်အတိုင်း အဆုံးသတ်နိုင်သည်၊ သို့မဟုတ် `exit`.
- **Compilation အမှားများ:** Java 21 သို့မဟုတ် နောက်ပိုင်းဗားရှင်းဖြစ်ကြောင်း စစ်ဆေးပြီး၊ ထို့နောက် run ပါ `mvn -B -ntp clean test`. PowerShell တွင် dotted property ပါဝင်သော Maven argument တစ်ခုလုံးကို quote လုပ်ပါ၊ ဥပမာ `"-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"`.

## နောက်တစ်ဆင့်များ

ဆက်လက်ဖတ်ရှုရန် [အခန်း 4: လက်တွေ့နမူနာများ](../04-PracticalSamples/README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->