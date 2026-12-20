# စတင်လေ့လာသူများအတွက် MCP Calculator သင်ခန်းစာ

## မာတိကာ

- [သင်လေ့လာရမည့်အရာများ](#what-you-will-learn)
- [လိုအပ်ချက်များ](#prerequisites)
- [Dependency ဗားရှင်းများ](#dependency-versions)
- [ပရောဂျက်ဖွဲ့စည်းပုံကို နားလည်ခြင်း](#understanding-the-project-structure)
- [အဓိကအစိတ်အပိုင်းများကို ရှင်းလင်းချက်](#core-components-explained)
  - [1. ပင်မအက်ပ်พลီကေးရှင်း](#1-main-application)
  - [2. Calculator ဝန်ဆောင်မှု](#2-calculator-service)
  - [3. တိုက်ရိုက် MCP client](#3-direct-mcp-client)
  - [4. AI အသုံးပြုထားသော client](#4-ai-powered-client)
- [ဥပမာများကို လုပ်ဆောင်ခြင်း](#running-the-examples)
- [အော့ဖ်လိုင်းစမ်းသပ်မှုများ](#offline-tests)
- [အရာအားလုံး အတူတကွ အလုပ်လုပ်ပုံ](#how-it-all-works-together)
- [နောက်တစ်ဆင့်များ](#next-steps)

## သင်လေ့လာရမည့်အရာများ

ဤသင်ခန်းစာတွင် Model Context Protocol ကို အသုံးပြု၍ calculator ဝန်ဆောင်မှုတစ်ခု တည်ဆောက်ပုံကို ရှင်းပြထားသည် (MCP)။ သင်နားလည်ရမည့်အချက်များမှာ-

- AI က tool အဖြစ် အသုံးပြုနိုင်သည့် ဝန်ဆောင်မှုတစ်ခု ဖန်တီးနည်း
- MCP ဝန်ဆောင်မှုများနှင့် တိုက်ရိုက်ဆက်သွယ်မှု တည်ဆောက်နည်း
- AI မော်ဒယ်များက အသုံးပြုမည့် tool များကို အလိုအလျောက် ရွေးချယ်နိုင်ပုံ
- တိုက်ရိုက် protocol ခေါ်ဆိုမှုများနှင့် AI အကူအညီဖြင့် အပြန်အလှန်လုပ်ဆောင်မှုများ၏ ကွာခြားချက်

## လိုအပ်ချက်များ

မစတင်မီ အောက်ပါတို့ကို ပြင်ဆင်ထားပါ-
- Java 21 သို့မဟုတ် ထို့ထက်မြင့်သောဗားရှင်းကို ထည့်သွင်းထားရန်
- dependency စီမံခန့်ခွဲရန် Maven
- Java နှင့် Spring Boot အခြေခံနားလည်မှု

AI client များအတွက်သာ Azure OpenAI deployment နှင့် အထောက်အထားအတည်ပြုပြီးသော `DefaultAzureCredential`,
လိုအပ်သည်။ ဥပမာ၊ စက်တွင်းရှိ Azure CLI သို့ ဝင်ရောက်ထားခြင်း သို့မဟုတ် Azure ရှိ managed identity ဖြစ်သည်။ ထို identity အတွက်
resource ပေါ်တွင် Cognitive Services OpenAI User အခန်းကဏ္ဍ လိုအပ်သည်။ ကြည့်ရန် [အခန်း 2](../../02-SetupDevEnvironment/getting-started-azure-openai.md).
ဆာဗာ၊ တိုက်ရိုက် SDK client နှင့် အလိုအလျောက်စမ်းသပ်မှုအားလုံးအတွက် Azure အကောင့် သို့မဟုတ် မော်ဒယ်အသုံးပြုခွင့် မလိုအပ်ပါ။

## Dependency ဗားရှင်းများ

2026-09-14 တွင် အတည်ပြုထားသော release dependency များ-

| Dependency | ဗားရှင်း |
| --- | --- |
| Spring Boot | 4.1.1 |
| Spring AI | 2.0.1 |
| MCP Java SDK (Spring AI က စီမံပေးသော) | 2.0.0 |
| LangChain4j / core | 1.20.0 |
| LangChain4j MCP | 1.20.0-beta30 |
| LangChain4j တရားဝင် OpenAI adapter | 1.20.0-beta30 |
| OpenAI Java SDK | 4.63.1 |
| Azure Identity | 1.18.6 |
| JUnit Jupiter (Boot က စီမံပေးသော) | 6.0.3 |

MCP နှင့် တရားဝင် OpenAI adapter များသည် Maven Central တွင် ထုတ်ဝေထားသော beta release များဖြစ်ပြီး snapshot များ မဟုတ်ပါ။
၎င်းတို့၏ဗားရှင်းများသည် LangChain4j core ဗားရှင်းနှင့် ကွဲပြားသည်။ snapshot သို့မဟုတ် milestone repository များ မလိုအပ်ပါ။
client သီးသန့် dependency များကို test scope အဖြစ် သတ်မှတ်ထားသည်၊ အကြောင်းမှာ လုပ်ဆောင်နိုင်သော ဥပမာများသည် အောက်တွင် ရှိသောကြောင့်ဖြစ်သည် `src/test/java`.

## ပရောဂျက်ဖွဲ့စည်းပုံကို နားလည်ခြင်း

calculator ပရောဂျက်တွင် အရေးကြီးသောဖိုင်များစွာ ပါဝင်သည်-

```
calculator/
├── src/main/java/com/microsoft/mcp/sample/server/
│   ├── McpServerApplication.java          # Main Spring Boot app
│   └── service/CalculatorService.java     # Calculator operations
└── src/test/java/com/microsoft/mcp/sample/client/
    ├── SDKClient.java                     # Direct MCP communication
    ├── LangChain4jClient.java            # AI-powered client
    └── Bot.java                          # Chat interface and interactive entrypoint
```

## အဓိကအစိတ်အပိုင်းများကို ရှင်းလင်းချက်

### 1. ပင်မအက်ပ်พลီကေးရှင်း

**ဖိုင်:** `McpServerApplication.java`

ဤသည်မှာ ကျွန်ုပ်တို့၏ calculator ဝန်ဆောင်မှု၏ စတင်ဝင်ပေါက်ဖြစ်သည်။ အထူးထည့်သွင်းချက်တစ်ခုပါဝင်သော ပုံမှန် Spring Boot အက်ပ်พลီကေးရှင်းဖြစ်သည်-

```java
@SpringBootApplication
public class McpServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(McpServerApplication.class, args);
    }
    
    @Bean
    public ToolCallbackProvider calculatorTools(CalculatorService calculator) {
        return MethodToolCallbackProvider.builder().toolObjects(calculator).build();
    }
}
```

**ဤအရာက လုပ်ဆောင်ပေးသည်:**
- port 8080 တွင် Spring Boot web server ကို စတင်သည်
- ဖန်တီးပေးသည် `ToolCallbackProvider` ကျွန်ုပ်တို့၏ calculator method များကို MCP tool များအဖြစ် အသုံးပြုနိုင်စေသည်
- ဤ `@Bean` annotation သည် အခြားအစိတ်အပိုင်းများ အသုံးပြုနိုင်ရန် Spring က ၎င်းကို component အဖြစ် စီမံခန့်ခွဲစေသည်

### 2. Calculator ဝန်ဆောင်မှု

**ဖိုင်:** `CalculatorService.java`

သင်္ချာတွက်ချက်မှုအားလုံးကို ဤနေရာတွင် လုပ်ဆောင်သည်။ method တစ်ခုစီကို အောက်ပါအရာဖြင့် အမှတ်အသားပြုထားသည် `@Tool` MCP မှတစ်ဆင့် အသုံးပြုနိုင်စေရန်-

```java
@Service
public class CalculatorService {

    @Tool(description = "Add two numbers together")
    public String add(double a, double b) {
        double result = a + b;
        return formatResult(a, "+", b, result);
    }

    @Tool(description = "Subtract the second number from the first number")
    public String subtract(double a, double b) {
        double result = a - b;
        return formatResult(a, "-", b, result);
    }
    
    // More calculator operations...
    
    private String formatResult(double a, String operator, double b, double result) {
        return String.format(java.util.Locale.ROOT, "%.2f %s %.2f = %.2f", a, operator, b, result);
    }
}
```

**အဓိကလုပ်ဆောင်ချက်များ:**

1. **`@Tool` Annotation**: ဤနည်းဖြင့် ဤ method ကို ပြင်ပ client များက ခေါ်ဆိုနိုင်ကြောင်း MCP ကို အသိပေးသည်
2. **ရှင်းလင်းသော ဖော်ပြချက်များ**: AI မော်ဒယ်များက မည်သည့်အချိန်တွင် အသုံးပြုရမည်ကို နားလည်စေရန် tool တစ်ခုစီတွင် ဖော်ပြချက်တစ်ခု ပါရှိသည်
3. **တစ်သမတ်တည်းရှိသော ပြန်ပေးသည့်ပုံစံ**: လုပ်ဆောင်ချက်အားလုံးသည် "5.00 + 3.00 = 8.00" ကဲ့သို့ လူဖတ်ရလွယ်သော စာကြောင်းများကို ပြန်ပေးသည်
4. **အမှားကိုင်တွယ်မှု**: သုညဖြင့်စားခြင်းနှင့် အနုတ်ကိန်း၏ နှစ်ထပ်ကိန်းရင်းကို တွက်ခြင်းတို့အတွက် အမှားစာများ ပြန်ပေးသည်

**ရရှိနိုင်သော လုပ်ဆောင်ချက်များ:**
- `add(a, b)` - ကိန်းဂဏန်းနှစ်ခုကို ပေါင်းသည်
- `subtract(a, b)` - ပထမကိန်းမှ ဒုတိယကိန်းကို နုတ်သည်
- `multiply(a, b)` - ကိန်းဂဏန်းနှစ်ခုကို မြှောက်သည်
- `divide(a, b)` - ပထမကိန်းကို ဒုတိယကိန်းဖြင့် စားသည် (သုညစစ်ဆေးမှုပါဝင်သည်)
- `power(base, exponent)` - အခြေကိန်းကို ထပ်ကိန်းတင်သည်
- `squareRoot(number)` - နှစ်ထပ်ကိန်းရင်းကို တွက်သည် (အနုတ်ကိန်းစစ်ဆေးမှုပါဝင်သည်)
- `modulus(a, b)` - စားခြင်း၏ အကြွင်းကို ပြန်ပေးသည်
- `absolute(number)` - ပကတိတန်ဖိုးကို ပြန်ပေးသည်
- `help()` - လုပ်ဆောင်ချက်အားလုံးအကြောင်း အချက်အလက်ကို ပြန်ပေးသည်

### 3. တိုက်ရိုက် MCP client

ကြည့်ရန် [SDKClient.java](../../../../04-PracticalSamples/calculator/src/test/java/com/microsoft/mcp/sample/client/SDKClient.java).

ဤ client သည် အသုံးပြုသည် `HttpClientStreamableHttpTransport` တွင် `/mcp`၊ ချိတ်ဆက်မှုကို စတင်ဖွင့်လှစ်ပြီး၊
ဆာဗာကို ping လုပ်ကာ tool စာရင်းစာမျက်နှာများကို ဆက်လက်ရယူသည်။ မျှော်မှန်းထားသော tool ကိုးခုလုံး
ရှိကြောင်း စစ်ဆေးပြီး ၎င်းတို့တစ်ခုစီကို ခေါ်ဆိုသည်၊ `modulus` နှင့် `help`တို့အပါအဝင် AI မော်ဒယ်မသုံးဘဲ လုပ်ဆောင်သည်။

လက်ရှိ request builder သည် အောက်ပါအတိုင်းဖြစ်သည်-

```java
var request = CallToolRequest.builder("add")
    .arguments(Map.of("a", 5.0, "b", 3.0))
    .build();
var result = client.callTool(request);
```

protocol အမှားများဖြစ်ပါက အောင်မြင်ခဲ့သကဲ့သို့ မှားယွင်းစွာ ပြသမည့်အစား client ကို ရပ်တန့်စေသည်။ MCP client ကို
tool ရှာဖွေမှု သို့မဟုတ် tool ခေါ်ဆိုမှု မအောင်မြင်သည့်အခါများအပါအဝင် try-with-resources ဖြင့် ပိတ်သည်။

### 4. AI အသုံးပြုထားသော client

ကြည့်ရန် [LangChain4jClient.java](../../../../04-PracticalSamples/calculator/src/test/java/com/microsoft/mcp/sample/client/LangChain4jClient.java)
နှင့် [Bot.java](../../../../04-PracticalSamples/calculator/src/test/java/com/microsoft/mcp/sample/client/Bot.java).

`OpenAiOfficialChatModel` လက်ရှိ LangChain4j ကို အကောင်အထည်ဖော်ထားသည် `ChatModel` API။
`StreamableHttpMcpTransport` ၎င်းကို SDK client နှင့် တူညီသော `/mcp` endpoint သို့ ချိတ်ဆက်ပေးသည်။
`AiServices` tool များကို ရှာဖွေတွေ့ရှိပြီး tool ခေါ်ဆိုမှု/ရလဒ်များပါဝင်သော စကားဝိုင်းကို စီမံခန့်ခွဲသည်။

မူလ deployment သည် **GPT-5.6 Luna**, ဖြစ်ပြီး reasoning ကို အတိအလင်း ပိတ်ထားသည်-

```java
var parameters = OpenAiOfficialChatRequestParameters.builder()
    .modelName("gpt-5.6-luna")
    .reasoningEffort("none")
    .maxCompletionTokens(1024)
    .parallelToolCalls(false)
    .build();
```

ဤမူလသတ်မှတ်ချက်များသည် tool လုပ်ဆောင်ပြီးနောက် ဆက်လက်လုပ်ဆောင်သည့် တောင်းဆိုမှုများအပါအဝင် completion အားလုံးနှင့် သက်ဆိုင်သည်။
client သည် ပြန်လည်အသုံးပြု၍ရသော `BearerTokenCredential` ကို အသုံးပြုပြီး ၎င်းကို `DefaultAzureCredential`
နှင့် `https://ai.azure.com/.default` ဖြင့် အတည်ပြုသည်။ API key အဖြစ် တစ်ကြိမ်သုံး token ကို ပေးပို့ခြင်း မဟုတ်ပါ။
resource URL များနှင့် အဆုံးတွင် `/openai/v1` ပါပြီးသား URL များကို နှစ်မျိုးလုံး လက်ခံသည်။

bot သည် အကန့်အသတ်ရှိသော စကားဝိုင်းမှတ်တမ်းကို ထိန်းသိမ်းထားပြီး `Tool executed: ...` ကို အမှန်တကယ်
MCP ရလဒ်ဖြင့် ပြသကာ tool များကို ကျော်သွားသော တုံ့ပြန်မှုဖြစ်ပါက ရပ်တန့်စေသည်။ Tool loop များကို အပြန်အလှန်ခေါ်ဆိုမှု လေးကြိမ်အထိ ကန့်သတ်ထားသည်။
အထောက်အထားအတည်ပြုခြင်း၊ မော်ဒယ်၊ MCP နှင့် tool အမှားများကို ဆက်လက်တင်ပြပြီး မော်ဒယ်ကို အလိုအလျောက် ပြန်လည်ကြိုးစားခြင်းကို ပိတ်ထားသည်။
MCP transport/client နှင့် တရားဝင် OpenAI client နှစ်ခုလုံးကို အောင်မြင်သည်ဖြစ်စေ မအောင်မြင်သည်ဖြစ်စေ ပိတ်သည်။

## ဥပမာများကို လုပ်ဆောင်ခြင်း

### အဆင့် 1: Calculator ဆာဗာကို စတင်ပါ

ဆာဗာအတွက် Azure configuration မလိုအပ်ပါ။ အောက်ပါ command များကို ဤနမူနာ၏ လမ်းညွှန်ထဲမှ လုပ်ဆောင်ပါ။
ဥပမာတွင် port **18081** ကို အသုံးပြုထားပြီး အခြားနမူနာတစ်ခုနှင့် ပဋိပက္ခမဖြစ်စေရန် ဖြစ်သည်။ မူလတန်ဖိုးမှာ 8080 အတိုင်းပင် ဖြစ်သည်။

```powershell
cd 04-PracticalSamples/calculator
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.port=18081"
```

MCP endpoint သည် `http://localhost:18081/mcp`ဖြစ်သည်။ Health နှင့် ရှာဖွေတွေ့ရှိမှုဆိုင်ရာ အချက်အလက်များကို
`http://localhost:18081/health` နှင့် `http://localhost:18081/info`.
တို့တွင် ရှိသည်။ Streamable HTTP သည် ယခင် SSE သီးသန့် transport ကို အစားထိုးသည်။ `/sse` နှင့် `/v1/tools` တို့သည် endpoint များ မဟုတ်ပါ။

### အဆင့် 2: တိုက်ရိုက် client ဖြင့် စမ်းသပ်ပါ

အခြား PowerShell terminal တစ်ခုတွင်-

```powershell
cd 04-PracticalSamples/calculator
$env:MCP_SERVER_URL = "http://localhost:18081"
mvn test-compile exec:java "-Dexec.mainClass=com.microsoft.mcp.sample.client.SDKClient" "-Dexec.classpathScope=test"
```

ထည့်သွင်းစရာ မလိုပါ။ tool ကိုးခုလုံးကို စမ်းသပ်မည်ဖြစ်သည်။ မျှော်မှန်းထားသော သင်္ချာရလဒ်များမှာ
8, 6, 42, 5, 256, 4, 2 နှင့် 5.5 ဖြစ်ပြီး ၎င်းနောက်တွင် အကူအညီစာသားကို ပြသမည်။

### အဆင့် 3: AI client ဖြင့် စမ်းသပ်ပါ

လိုအပ်ချက်များတွင် ဖော်ပြထားသည့်အတိုင်း အထောက်အထားအတည်ပြုပြီးနောက် တူညီသော terminal တွင် AI client ကို စီစဉ်သတ်မှတ်ပါ-

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com/"
$env:AZURE_OPENAI_DEPLOYMENT = "gpt-5.6-luna"
mvn test-compile exec:java "-Dexec.mainClass=com.microsoft.mcp.sample.client.LangChain4jClient" "-Dexec.classpathScope=test" "-Dexec.args=--prompt 'Calculate the sum of 24.5 and 17.3 using the calculator service'"
```

မျှော်မှန်းရမည့်အရာမှာ `Tool executed: add` စာကြောင်းတစ်ကြောင်းဖြစ်ပြီး ၎င်းနောက်တွင် `41.80`နှင့် မော်ဒယ်၏အဖြေ ပါဝင်မည်။
တစ်ကြိမ် prompt မုဒ်သည် ထည့်သွင်းမှုကို စောင့်မနေဘဲ ထွက်သည်။ မူလ prompt လေးခုပါ demo ကို လုပ်ဆောင်ရန်-

```powershell
mvn test-compile exec:java "-Dexec.mainClass=com.microsoft.mcp.sample.client.LangChain4jClient" "-Dexec.classpathScope=test" "-Dexec.args=--demo"
```

demo သည် `add`, `squareRoot`, `help`ကို ခေါ်ဆိုပြီး ထို့နောက် ဆက်စပ်ထားသော `power` ထို့နောက် `divide` လုပ်ဆောင်ချက်ကို ခေါ်ဆိုသည်။
မျှော်မှန်းထားသော ကိန်းဂဏန်းအဖြေများမှာ 41.8, 12 နှင့် 64 ဖြစ်သည်။ အကြောင်းပြချက်များ မထည့်ဘဲ လုပ်ဆောင်ပါကလည်း ဤ demo ကို လုပ်ဆောင်မည်။

### အဆင့် 4: အပြန်အလှန်အသုံးပြုနိုင်သော Bot ကို လုပ်ဆောင်ပါ

```powershell
mvn test-compile exec:java "-Dexec.mainClass=com.microsoft.mcp.sample.client.Bot" "-Dexec.classpathScope=test"
```

ထည့်ပါ `Multiply 6 by 7 using the calculator service`၊ ထို့နောက် `exit` သို့မဟုတ် `quit`.
အမှန်တကယ် `multiply` ရလဒ်ဖြစ်သည့် 42 ကို မျှော်လင့်ပါ။ ဗလာစာကြောင်းများကို လျစ်လျူရှုမည်ဖြစ်ပြီး EOF ဖြစ်ပါကလည်း စက်ဝိုင်းအဆုံးသတ်မည်။
ဤ entrypoint ကို အပြန်အလှန်လုပ်ဆောင်မှုမပါဘဲ အမြန်စမ်းသပ်ရန်-

```powershell
mvn test-compile exec:java "-Dexec.mainClass=com.microsoft.mcp.sample.client.Bot" "-Dexec.classpathScope=test" "-Dexec.args=--prompt 'Multiply 6 by 7 using the calculator service'"
```

AI entrypoint နှစ်ခုစလုံးသည် `--prompt "question"`, `--demo`နှင့် `--interactive`.
တို့ကို လက်ခံသည်။ မမှန်ကန်သော ရွေးချယ်စရာများရှိပါက ချိတ်ဆက်မှုမဖွင့်မီ အမှားပြမည်။ Maven ၏ argument တစ်ခုစီကို `-D...` PowerShell အတွက် quotation marks အပြည့်ဖြင့် ထည့်ပါ
။ Bash တွင် `export NAME=value` အစား အသုံးပြုပါ `$env:NAME = "value"`.

**Quota ကန့်သတ်ချက်:** AI နမူနာများကို တစ်ခုစီ အစဉ်လိုက် လုပ်ဆောင်ပါ။ ပုံမှန် prompt တစ်ခုအတွက် မော်ဒယ်တောင်းဆိုမှု နှစ်ကြိမ် လိုအပ်တတ်သည်။
demo အပြည့်အစုံအတွက် ပုံမှန်အားဖြင့် tool ရလဒ်နောက်ဆက်တွဲများအပါအဝင် ကိုးကြိမ် လိုအပ်သည်။ တစ်မိနစ်လျှင် တောင်းဆိုမှု 10 ကြိမ် ကန့်သတ်ထားသော
deployment ကို မျှဝေသုံးစွဲပါက နောက်တစ်ကြိမ် AI ကို မလုပ်ဆောင်မီ quota သတ်မှတ်ချိန်ကာလ ပြန်လည်စတင်သည်အထိ စောင့်ပါ။ 429 အမှားဖြစ်ပါက
အလိုအလျောက် ပြန်လည်ကြိုးစားခြင်းမရှိဘဲ အမှားကို ထင်ရှားစွာ ပြသမည်။ ဝန်ဆောင်မှု၏ retry-after လမ်းညွှန်ချက်ကို လိုက်နာပါ။ အမှန်တကယ်တောင်းဆိုမှုအရေအတွက်သည် မော်ဒယ်ပေါ် မူတည်သည်။
အော့ဖ်လိုင်းစမ်းသပ်မှုများသည် quota မသုံးစွဲသကဲ့သို့ Luna ကို တိုက်ရိုက်အသုံးပြုနိုင်ခြင်း သို့မဟုတ် အဖြေ၏အရည်အသွေးကိုလည်း အတည်မပြုပါ။

### Configuration နှင့် ပိတ်သိမ်းခြင်း

| ဆက်တင် | မူလ / အပြုအမူ |
| --- | --- |
| `MCP_SERVER_URL` | `http://localhost:8080`; base URL ဖြစ်ပြီး `/mcp` |
| `-Dmcp.server.url=...` | client အားလုံးအတွက် အစားထိုးသတ်မှတ်နိုင်သည် `MCP_SERVER_URL` အားလုံးအတွက် |
| `AZURE_OPENAI_ENDPOINT` | AI client များအတွက်သာ လိုအပ်သည်။ resource URL သို့မဟုတ် `/openai/v1` URL |
| `AZURE_OPENAI_DEPLOYMENT` | `gpt-5.6-luna`; Azure deployment အမည် |
| `AZURE_OPENAI_MAX_COMPLETION_TOKENS` | `1024`; အပေါင်းကိန်းပြည့် |
| Reasoning အားထုတ်မှု | အမြဲတမ်း `none`tool loop နောက်ဆက်တွဲများအပါအဝင် |

အစားထိုးသတ်မှတ်ထားသော deployment သည် `reasoning_effort=none` နှင့် `max_completion_tokens`.
client များသည် `.env` ဖိုင်ကို အလိုအလျောက် ဖတ်မည်မဟုတ်ပါ။ စမ်းသပ်ပြီးနောက် ဆာဗာကို `Ctrl+C` ဖြင့် ရပ်ပါ။
client များသည် `System.exit` သို့မဟုတ် ပိတ်သိမ်းမည့်အချိန် စောင့်ဆိုင်းခြင်းမရှိဘဲ ပုံမှန်ပြန်ထွက်သည်။

## အော့ဖ်လိုင်းစမ်းသပ်မှုများ

```powershell
mvn -B -ntp clean verify
```

Azure နှင့်ပတ်သက်၍ စမ်းသပ်မှုအားလုံးကို အော့ဖ်လိုင်းတွင် လုပ်ဆောင်သည်။ protocol suite သည် Spring ဆာဗာနှင့်
OpenAI နှင့် ကိုက်ညီသော stub တစ်ခုကို ကျပန်း loopback port များတွင် စတင်ကာ ပြီးလျှင် ပိတ်သည်။ Maven သည် dependency များကို
ဒေါင်းလုဒ်လုပ်ရန် လိုအပ်နိုင်သေးသည်။ အထောက်အထားများ၊ တိုက်ရိုက် deployment သို့မဟုတ် ကြိုတင်ရှိပြီးသား MCP ဆာဗာကို မသုံးပါ။

- Calculator unit test များတွင် သင်္ချာလုပ်ဆောင်ချက်အားလုံး၊ ဒဿမရလဒ်များ၊ အကူအညီနှင့် domain အမှားများကို စစ်ဆေးသည်။
- MCP test များတွင် စတင်ချိတ်ဆက်ခြင်း၊ ရှာဖွေတွေ့ရှိခြင်း၊ tool ကိုးခုလုံးကို ခေါ်ဆိုခြင်း၊ tool အမှားများနှင့် health/အချက်အလက်များကို စစ်ဆေးသည်။
- AI protocol test များသည် demo အပြည့်အစုံနှင့် အပြန်အလှန်အသုံးပြုသော Bot ကို တကယ့် calculator နှင့် တွဲဖက်လုပ်ဆောင်ပြီး
  tool ရလဒ်များကို နောက်တစ်ကြိမ် completion သို့ ပေးပို့ကြောင်း အတည်ပြုကာ HTTP body တစ်ခုစီတွင် Luna၊
  `reasoning_effort: "none"`နှင့် `max_completion_tokens` တို့ ပါဝင်ပြီး ယခင်အသုံးပြုခဲ့သော `max_tokens`.
- Configuration/input စမ်းသပ်မှုများတွင် deployment နှင့် endpoint အစားထိုးသတ်မှတ်မှုများ၊ ဗလာစာကြောင်းများ၊ EOF၊ ထွက်ရန်/quit၊
  တစ်ကြိမ် prompt မုဒ်၊ မမှန်ကန်သော ရွေးချယ်စရာများနှင့် အမှားဆက်လက်တင်ပြမှုတို့ကို စစ်ဆေးသည်။ Quota စမ်းသပ်မှုများက 429 အမှားကို ပြန်လည်မကြိုးစားကြောင်း သက်သေပြသည်။

## အရာအားလုံး အတူတကွ အလုပ်လုပ်ပုံ

AI ကို "5 + 3 က ဘယ်လောက်လဲ။" ဟု မေးသောအခါ လုပ်ဆောင်ပုံအပြည့်အစုံမှာ အောက်ပါအတိုင်းဖြစ်သည်-

1. **သင်** AI ကို သဘာဝဘာသာစကားဖြင့် မေးသည်
2. **AI** က သင့်တောင်းဆိုမှုကို ခွဲခြမ်းစိတ်ဖြာပြီး ပေါင်းခြင်းလိုချင်ကြောင်း သိရှိသည်
3. **AI** က MCP ဆာဗာကို ခေါ်ဆိုသည်- `add(5.0, 3.0)`
4. **Calculator ဝန်ဆောင်မှု** က တွက်ချက်သည်- `5.0 + 3.0 = 8.0`
5. **Calculator ဝန်ဆောင်မှု** က ပြန်ပေးသည်- `"5.00 + 3.00 = 8.00"`
6. **AI** က ရလဒ်ကို လက်ခံပြီး သဘာဝကျသော အဖြေအဖြစ် ပြင်ဆင်သည်
7. **သင်** ရရှိမည့်အဖြေမှာ- "5 နှင့် 3 ပေါင်းလဒ်သည် 8 ဖြစ်သည်"

## နောက်တစ်ဆင့်များ

နမူနာများ ထပ်မံကြည့်ရှုရန် [အခန်း 04: လက်တွေ့နမူနာများ](../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ပြောကြားချက်**
ဤစာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးပမ်းနေသော်လည်း၊ စက်ကိရိယာဘာသာပြန်ခြင်းများတွင် အမှားများ သို့မဟုတ် မှားယွင်းချက်များ ပါဝင်နိုင်ကြောင်း သတိပြုပါရန် လိုအပ်ပါသည်။ မူလစာတမ်းကို မူရင်းဘာသာဖြင့်သာ ယုံကြည်စိတ်ချရသော အချက်အလက်အဖြစ် သတ်မှတ်သင့်သည်။ အရေးကြီးသည့် သတင်းအချက်အလက်များအတွက် ပရော်ဖက်ရှင်နယ် လူသားဘာသာပြန်သူဝန်ဆောင်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်ချက်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော နားလည်မှုကွာခြားမှုများ သို့မဟုတ် မမှန်ကန်သော အသုံးပြုမှုများအတွက် ကျွန်ုပ်တို့ တာဝန်မခံပါ။
<!-- CO-OP TRANSLATOR DISCLAIMER END -->