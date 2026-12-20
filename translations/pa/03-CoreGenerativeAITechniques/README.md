# ਕੋਰ ਜਨਰੇਟਿਵ AI ਤਕਨੀਕਾਂ ਬਾਰੇ ਟਿਊਟੋਰਿਅਲ

## ਵਿਸ਼ਾ-ਸੂਚੀ

- [ਪੂਰਵ-ਲੋੜਾਂ](#prerequisites)
- [ਸ਼ੁਰੂਆਤ](#getting-started)
- [ਮਾਡਲ ਚੋਣ ਮਾਰਗਦਰਸ਼ਿਕਾ](#model-selection-guide)
- [ਟਿਊਟੋਰਿਅਲ 1: LLM ਪੂਰਨਤਾਵਾਂ ਅਤੇ ਚੈਟ](#tutorial-1-llm-completions-and-chat)
- [ਟਿਊਟੋਰਿਅਲ 2: ਫੰਕਸ਼ਨ ਕਾਲਿੰਗ](#tutorial-2-function-calling)
- [ਟਿਊਟੋਰਿਅਲ 3: RAG (ਪ੍ਰਾਪਤੀ-ਵਧਾਈ ਜਨਰੇਸ਼ਨ)](#tutorial-3-rag-retrieval-augmented-generation)
- [ਟਿਊਟੋਰਿਅਲ 4: ਜ਼ਿੰਮੇਵਾਰ AI](#tutorial-4-responsible-ai)
- [ਉਦਾਹਰਨਾਂ ਵਿੱਚ ਸਾਂਝੇ ਪੈਟਰਨ](#common-patterns-across-examples)
- [ਯੂਨਿਟ ਟੈਸਟ](#unit-tests)
- [ਕ੍ਰਮਵਾਰ ਲਾਈਵ ਪੁਸ਼ਟੀ](#sequential-live-verification)
- [ਸਮੱਸਿਆ-ਨਿਵਾਰਣ](#troubleshooting)
- [ਅਗਲੇ ਕਦਮ](#next-steps)

## ਸੰਖੇਪ ਜਾਣਕਾਰੀ

ਚਾਰ ਸੁਤੰਤਰ Java ਪ੍ਰੋਗਰਾਮ ਚੈਟ, ਗੱਲਬਾਤ ਦਾ ਇਤਿਹਾਸ, ਫੰਕਸ਼ਨ ਕਾਲਿੰਗ, ਪੂਰੇ ਦਸਤਾਵੇਜ਼ ਦੀ ਪ੍ਰਾਪਤੀ-ਵਧਾਈ ਜਨਰੇਸ਼ਨ (RAG)ਅਤੇ ਜ਼ਿੰਮੇਵਾਰ-AI ਜਵਾਬ ਸੰਭਾਲਣ ਦੇ ਤਰੀਕੇ ਦਿਖਾਉਂਦੇ ਹਨ। ਮੂਲ ਰੂਪ ਵਿੱਚ ਸਾਰੀਆਂ ਚੈਟ ਬੇਨਤੀਆਂ ਦਾ ਨਿਸ਼ਾਨਾ **ਤਰਕ-ਕੋਸ਼ਿਸ਼ ਦੇ ਨਾਲ GPT-5.6 Luna `none`** ਹੁੰਦਾ ਹੈ।

ਇਹ ਉਦਾਹਰਨਾਂ Azure OpenAI ਦੇ v1 ਐਂਡਪੌਇੰਟ ਨਾਲ ਅਧਿਕਾਰਤ OpenAI Java SDK ਵਰਤਦੀਆਂ ਹਨ ਅਤੇ ਇਸ ਦੀ ਪਾਲਣਾ ਕਰਦੀਆਂ ਹਨ [Microsoft ਦੀ SDK ਮਾਰਗਦਰਸ਼ਿਕਾ](https://learn.microsoft.com/azure/ai-foundry/openai/supported-languages)। ਪੁਰਾਣਾ `azure-ai-openai` ਪੈਕੇਜ ਹੁਣ ਨਿਰਭਰਤਾ ਵਜੋਂ ਵਰਤਿਆ ਨਹੀਂ ਜਾਂਦਾ। ਮੌਜੂਦਾ ਸੁਨੇਹਾ-ਅਧਾਰਿਤ ਕਾਰਜ-ਪ੍ਰਵਾਹ ਸਿਖਾਉਣ ਲਈ Chat Completions ਨੂੰ ਬਰਕਰਾਰ ਰੱਖਿਆ ਗਿਆ ਹੈ; ਹੋਰ API ਵਿਕਲਪਾਂ ਲਈ ਵੇਖੋ [OpenAI Java SDK](https://github.com/openai/openai-java#microsoft-azure) ।

## ਪੂਰਵ-ਲੋੜਾਂ

- Java 21 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ ਦਾ ਸੰਸਕਰਣ ਅਤੇ Maven 3.6.3 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ ਦਾ ਸੰਸਕਰਣ।
- Azure OpenAI ਚੈਟ ਡਿਪਲੌਇਮੈਂਟ, ਜਿਸਦਾ ਨਾਮ `gpt-5.6-luna`ਹੋਵੇ, ਜਾਂ ਅਨੁਕੂਲ Chat Completions ਸੈਟਿੰਗਾਂ ਵਾਲਾ ਬਦਲਵਾਂ ਨਾਮ।
- ਸਰੋਤ ਉੱਤੇ **Cognitive Services OpenAI User** ਭੂਮਿਕਾ ਵਾਲੀ ਸਾਈਨ-ਇਨ ਕੀਤੀ Azure ਪਛਾਣ। ਸਥਾਨਕ ਵਿਕਾਸ ਲਈ ਤੁਹਾਡਾ Azure CLI ਸਾਈਨ-ਇਨ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ; ਹੋਸਟ ਕੀਤੀਆਂ ਐਪਲੀਕੇਸ਼ਨਾਂ ਪ੍ਰਬੰਧਿਤ ਪਛਾਣ ਵਰਤ ਸਕਦੀਆਂ ਹਨ।
- ਸਰੋਤ ਸੈੱਟਅੱਪ ਅਤੇ ਸਾਈਨ-ਇਨ ਹਦਾਇਤਾਂ ਲਈ ਵੇਖੋ [ਅਧਿਆਇ 2](../02-SetupDevEnvironment/getting-started-azure-openai.md) ।

ਇਹ [Maven ਸੰਰਚਨਾ](../../../03-CoreGenerativeAITechniques/examples/pom.xml) ਇਹਨਾਂ ਸੰਸਕਰਣਾਂ ਨੂੰ ਨਿਰਧਾਰਤ ਕਰਦੀ ਹੈ, ਜਿਨ੍ਹਾਂ ਦੀ ਜਾਂਚ 2026-09-14 ਨੂੰ ਕੀਤੀ ਗਈ ਸੀ:

| ਘਟਕ | ਸੰਸਕਰਣ | ਉਦੇਸ਼ |
| --- | --- | --- |
| `com.openai:openai-java` | 4.63.1 | ਅਧਿਕਾਰਤ Azure v1-ਅਨੁਕੂਲ ਕਲਾਇੰਟ |
| `com.azure:azure-identity` | 1.18.6 | ਕੁੰਜੀ-ਰਹਿਤ ਪ੍ਰਮਾਣੀਕਰਨ ਅਤੇ ਟੋਕਨ ਰਿਫ੍ਰੈਸ਼ |
| `net.objecthunter:exp4j` | 0.4.8 | ਕੋਡ ਚਲਾਏ ਬਿਨਾਂ ਅੰਕਗਣਿਤ ਸਮੀਕਰਨਾਂ ਦੀ ਪਾਰਸਿੰਗ |
| `org.junit.jupiter:junit-jupiter` | 6.1.3 | ਆਫ਼ਲਾਈਨ Jupiter ਯੂਨਿਟ ਟੈਸਟ |
| Maven Compiler / Surefire / Exec | 3.16.0 / 3.6.0 / 3.6.4 | Java 21 ਕੰਪਾਈਲੇਸ਼ਨ, ਟੈਸਟ ਅਤੇ ਚਲਾਏ ਜਾ ਸਕਣ ਵਾਲੀਆਂ ਉਦਾਹਰਨਾਂ |

ਕੰਪਾਈਲਰ `--release 21`ਵਰਤਦਾ ਹੈ। ਇਹਨਾਂ ਸੁਤੰਤਰ ਉਦਾਹਰਨਾਂ ਲਈ Spring Boot, Spring AI ਜਾਂ LangChain4j ਨਿਰਭਰਤਾ ਦੀ ਲੋੜ ਨਹੀਂ ਹੈ।

## ਸ਼ੁਰੂਆਤ

ਰਿਪੋਜ਼ਟਰੀ ਦੇ ਮੁੱਖ ਫੋਲਡਰ ਤੋਂ, ਆਪਣੇ ਸ਼ੈੱਲ ਵਿੱਚ ਸਰੋਤ ਐਂਡਪੌਇੰਟ ਅਤੇ ਚਾਹੋ ਤਾਂ ਡਿਪਲੌਇਮੈਂਟ ਓਵਰਰਾਈਡ ਸੈੱਟ ਕਰੋ।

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

ਟੈਸਟਾਂ ਲਈ ਨਾ Azure ਪ੍ਰਮਾਣ-ਪੱਤਰਾਂ ਦੀ ਲੋੜ ਹੈ, ਨਾ ਐਂਡਪੌਇੰਟ ਦੀ। Maven ਆਪਣੇ ਆਪ ਵਾਤਾਵਰਣ ਫ਼ਾਈਲ ਨਹੀਂ ਪੜ੍ਹਦਾ; ਲਾਈਵ ਉਦਾਹਰਨਾਂ ਚਲਾਉਣ ਲਈ ਵਰਤੇ ਜਾ ਰਹੇ ਸ਼ੈੱਲ ਵਿੱਚ ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ ਸੈੱਟ ਕਰੋ। IDE ਰਾਹੀਂ ਚਲਾਉਣ ਵੇਲੇ, ਆਪਣੀ ਲਾਂਚ ਸੰਰਚਨਾ ਵੱਲੋਂ ਦਿੱਤੇ ਵਾਤਾਵਰਣ ਦੀ ਜਾਂਚ ਕਰੋ।

## ਮਾਡਲ ਚੋਣ ਮਾਰਗਦਰਸ਼ਿਕਾ

| ਵਾਤਾਵਰਣ ਵੇਰੀਏਬਲ | ਅਰਥ | ਮੂਲ ਮੁੱਲ |
| --- | --- | --- |
| `AZURE_OPENAI_ENDPOINT` | HTTPS Azure ਸਰੋਤ ਰੂਟ ਜਾਂ ਪਹਿਲਾਂ ਹੀ ਸਧਾਰਿਆ ਹੋਇਆ `/openai/v1` URL | ਲਾਈਵ ਰਨ ਲਈ ਲਾਜ਼ਮੀ |
| `AZURE_OPENAI_DEPLOYMENT` | ਚੈਟ ਡਿਪਲੌਇਮੈਂਟ ਦਾ ਨਾਮ, ਮਾਡਲ ਸੰਸਕਰਣ ਨਹੀਂ | `gpt-5.6-luna` |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | ਵੱਖਰੀ ਐਂਬੈਡਿੰਗ ਡਿਪਲੌਇਮੈਂਟ ਸੰਰਚਨਾ, ਜੋ ਇਹਨਾਂ ਚਾਰ ਪ੍ਰੋਗਰਾਮਾਂ ਵਿੱਚ ਵਰਤੀ ਨਹੀਂ ਜਾਂਦੀ | `text-embedding-3-small` |

ਖਾਲੀ ਡਿਪਲੌਇਮੈਂਟ ਓਵਰਰਾਈਡ ਮੂਲ ਮੁੱਲ ਵਰਤਦੇ ਹਨ। ਸੰਰਚਨਾ `/openai/v1` ਨੂੰ ਬਿਲਕੁਲ ਇੱਕ ਵਾਰ ਜੋੜਦੀ ਹੈ ਅਤੇ ਐਂਡਪੌਇੰਟ ਵਿੱਚ ਪ੍ਰਮਾਣ-ਪੱਤਰਾਂ, ਕਵੇਰੀ ਸਤਰਾਂ ਅਤੇ ਪੁਰਾਣੇ ਡਿਪਲੌਇਮੈਂਟ ਮਾਰਗਾਂ ਨੂੰ ਅਸਵੀਕਾਰ ਕਰਦੀ ਹੈ।

ਹਰ ਚੈਟ ਬੇਨਤੀ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਸੈੱਟ ਕਰਦੀ ਹੈ `reasoningEffort(ReasoningEffort.NONE)` ਅਤੇ `maxCompletionTokens(...)`। ਕੋਈ ਬੇਨਤੀ `temperature`, `top_p`ਜਾਂ ਪੁਰਾਣਾ completion-token ਵਿਕਲਪ ਸੈੱਟ ਨਹੀਂ ਕਰਦੀ। ਇਸ ਵਿੱਚ ਟੂਲ-ਚੋਣ ਅਤੇ ਟੂਲ-ਨਤੀਜੇ ਤੋਂ ਬਾਅਦ ਦੀਆਂ ਬੇਨਤੀਆਂ ਵੀ ਸ਼ਾਮਲ ਹਨ। GPT-5.6 Chat Completions ਫੰਕਸ਼ਨ ਟੂਲਾਂ ਲਈ ਤਰਕ-ਕੋਸ਼ਿਸ਼ ਲਾਜ਼ਮੀ ਹੈ `none`; ਵੇਖੋ [Microsoft ਦੀ ਚੈਟ ਮਾਰਗਦਰਸ਼ਿਕਾ](https://learn.microsoft.com/azure/ai-foundry/openai/how-to/chatgpt).

**ਇਸ ਅਧਿਆਇ ਵਿੱਚ ਸਟ੍ਰੀਮਿੰਗ ਜਾਂ ਐਂਬੈਡਿੰਗ ਐਂਟਰੀਪੌਇੰਟ ਨਹੀਂ ਹੈ.** ਰੀਡਰ ਆਪਣਾ ਪੂਰਾ ਦਸਤਾਵੇਜ਼ ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ, ਵੈਕਟਰ ਨਹੀਂ। ਜੇ ਤੁਸੀਂ ਇਸ ਵਿੱਚ ਐਂਬੈਡਿੰਗ ਜੋੜਦੇ ਹੋ, ਤਾਂ ਵੱਖਰਾ ਐਂਬੈਡਿੰਗ ਡਿਪਲੌਇਮੈਂਟ ਵਰਤੋ, ਜਿਵੇਂ `text-embedding-3-small`—Luna ਕਦੇ ਨਹੀਂ।

## ਟਿਊਟੋਰਿਅਲ 1: LLM ਪੂਰਨਤਾਵਾਂ ਅਤੇ ਚੈਟ

ਸਰੋਤ: [LLMCompletionsApp.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/completions/LLMCompletionsApp.java).

ਇਹ ਪ੍ਰੋਗਰਾਮ Java streams ਦੀ ਸਧਾਰਨ ਵਿਆਖਿਆ, ਦੋ ਵਾਰੀ ਚੱਲਣ ਵਾਲੀ HashMap/TreeMap ਗੱਲਬਾਤ ਅਤੇ ਇੰਟਰਐਕਟਿਵ ਚੈਟ ਚਲਾਉਂਦਾ ਹੈ। ਦੂਜੇ ਵਾਰੀ ਵਾਲੇ ਸੁਨੇਹੇ ਵਿੱਚ ਪਹਿਲਾ ਸਹਾਇਕ ਜਵਾਬ ਸ਼ਾਮਲ ਹੁੰਦਾ ਹੈ; ਹਰ ਇੰਟਰਐਕਟਿਵ ਵਾਰੀ ਵਿੱਚ ਵੀ ਪਿਛਲੀ ਗੱਲਬਾਤ ਭੇਜੀ ਜਾਂਦੀ ਹੈ।

```java
var request = config.chatOptions(200)
        .addSystemMessage("You are a helpful Java expert.")
        .addUserMessage("Explain Java streams briefly.")
        .build();
String answer = ChatResponses.text(client.chat().completions().create(request));
```

`config.chatOptions(...)` ਡਿਪਲੌਇਮੈਂਟ ਅਤੇ ਸਪਸ਼ਟ ਤਰਕ ਸੈਟਿੰਗ ਦਿੰਦਾ ਹੈ। ਇੰਟਰਐਕਟਿਵ ਚੈਟ ਖਾਲੀ ਲਾਈਨਾਂ ਛੱਡ ਦਿੰਦੀ ਹੈ, `exit` ਜਾਂ EOF ਆਉਣ 'ਤੇ ਖ਼ਤਮ ਹੋ ਜਾਂਦੀ ਹੈ ਅਤੇ ਸਿਸਟਮ ਸੁਨੇਹੇ ਦੇ ਨਾਲ ਪੂਰੀਆਂ ਹੋਈਆਂ ਨੌਂ ਉਪਭੋਗਤਾ/ਸਹਾਇਕ ਵਾਰੀਆਂ ਤੱਕ ਦਾ ਇਤਿਹਾਸ ਰੱਖਦੀ ਹੈ। ਵਾਰੀ-ਗਿਣਤੀ ਦੀ ਕਟੌਤੀ ਸਿੱਖਿਆਤਮਕ ਸੀਮਾ ਹੈ, ਟੋਕਨ ਬਜਟ ਦੀ ਸਟੀਕ ਗਾਰੰਟੀ ਨਹੀਂ।

ਉਦਾਹਰਨਾਂ ਵਾਲੇ ਫੋਲਡਰ ਤੋਂ:

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.completions.LLMCompletionsApp"
```

ਪਹਿਲਾਂ ਤਿੰਨ ਜਵਾਬਾਂ ਦੀ ਉਮੀਦ ਕਰੋ, ਫਿਰ ਇੱਕ `You:` ਪ੍ਰੋਂਪਟ। ਹਰ ਗੈਰ-ਖਾਲੀ ਇੰਟਰਐਕਟਿਵ ਸਵਾਲ ਇੱਕ ਬੇਨਤੀ ਜੋੜਦਾ ਹੈ। ਹਰ ਇੰਟਰਐਕਟਿਵ ਵਾਰੀ ਲਈ ਪੂਰਨਤਾ ਸੀਮਾਵਾਂ ਕ੍ਰਮਵਾਰ 200, 300, 400 ਅਤੇ ਫਿਰ 500 ਟੋਕਨ ਹਨ।

## ਟਿਊਟੋਰਿਅਲ 2: ਫੰਕਸ਼ਨ ਕਾਲਿੰਗ

ਸਰੋਤ: [FunctionsApp.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/functions/FunctionsApp.java).

SDK ਐਨੋਟੇਟ ਕੀਤੇ `WeatherArguments` ਅਤੇ `CalculationArguments` ਰਿਕਾਰਡਾਂ ਤੋਂ JSON ਸਕੀਮਾਂ ਤਿਆਰ ਕਰਦਾ ਹੈ। ਲਾਜ਼ਮੀ ਟੂਲ ਚੋਣ ਹਰ ਉਦਾਹਰਨ ਵਿੱਚ ਮਾਡਲ ਦੇ ਆਪਣੇ ਆਪ ਦਿੱਤੇ ਜਵਾਬ ਦੀ ਬਜਾਏ ਟੂਲ ਪ੍ਰੋਟੋਕੋਲ ਦੀ ਵਰਤੋਂ ਯਕੀਨੀ ਬਣਾਉਂਦੀ ਹੈ।

1. ਮਨਜ਼ੂਰਸ਼ੁਦਾ ਟੂਲ, ਤਰਕ-ਕੋਸ਼ਿਸ਼ `none`ਅਤੇ 300-ਟੋਕਨ ਪੂਰਨਤਾ ਸੀਮਾ ਨਾਲ ਸਵਾਲ ਭੇਜੋ।
2. ਲਾਜ਼ਮੀ ਕਰੋ ਕਿ `tool_calls` ਫਿਨਿਸ਼ ਰੀਜ਼ਨ ਹੋਵੇ; ਫੰਕਸ਼ਨ ਦਾ ਨਾਮ ਅਤੇ ਕਾਲ ID ਜਾਂਚੋ ਅਤੇ ਟਾਈਪ ਕੀਤੇ JSON ਆਰਗੂਮੈਂਟ ਪਾਰਸ ਕਰੋ।
3. ਸਥਾਨਕ ਫੰਕਸ਼ਨ ਚਲਾਓ। ਮਾਡਲ Java ਜਾਂ ਮਨਮਾਨਾ ਕੋਡ ਨਹੀਂ ਚਲਾਉਂਦਾ।
4. ਸਹਾਇਕ ਦਾ ਟੂਲ-ਕਾਲ ਸੁਨੇਹਾ ਇੱਕ ਵਾਰ ਜੋੜੋ, ਫਿਰ ਹਰੇਕ ਨਤੀਜਾ ਉਸਦੇ ਮਿਲਦੇ `tool_call_id`.
5. ਨਾਲ ਜੋੜੋ। ਬਿਨਾਂ ਟੂਲਾਂ ਦੇ ਇੱਕ ਅੰਤਿਮ 300-ਟੋਕਨ ਬੇਨਤੀ ਭੇਜੋ ਅਤੇ ਪੂਰਾ, ਗੈਰ-ਖਾਲੀ ਜਵਾਬ ਲਾਜ਼ਮੀ ਕਰੋ।

`get_weather` ਵਾਪਸ ਕਰਦਾ ਹੈ **ਨਕਲੀ**, ਅਸਲ ਨਹੀਂ, ਮੌਸਮ। ਇਹ ਸ਼ਹਿਰ ਦੀ ਚੋਣ ਦਾ ਆਦਰ ਕਰਦਾ ਹੈ ਅਤੇ ਮੰਗੇ ਜਾਣ 'ਤੇ ਨਮੂਨੇ ਦੇ 22 ਡਿਗਰੀ ਸੈਲਸੀਅਸ ਨੂੰ ਫਾਰਨਹਾਈਟ ਵਿੱਚ ਬਦਲਦਾ ਹੈ। `calculate` ਦਿੱਤੇ ਸਮੀਕਰਨ ਦਾ ਮੁਲਾਂਕਣ exp4j ਰਾਹੀਂ ਕਰਦਾ ਹੈ, ਅਤੇ ਅਜਿਹੇ ਰੂਪਾਂ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ ਜਿਵੇਂ `15% of 240` ਅਤੇ `2 + 3 * 4`; ਨਾਲ ਹੀ ਖਾਲੀ, ਹੱਦ ਤੋਂ ਵੱਡੀਆਂ, ਅਵੈਧ ਜਾਂ ਗੈਰ-ਸੀਮਿਤ ਗਣਨਾਵਾਂ ਨੂੰ ਅਸਵੀਕਾਰ ਕਰਦਾ ਹੈ। ਇਹ floating-point ਅੰਕਗਣਿਤ ਵਰਤਦਾ ਹੈ, ਵਿੱਤੀ ਦਸ਼ਮਲਵ ਸ਼ੁੱਧਤਾ ਨਹੀਂ।

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"
```

ਉਮੀਦ ਕਰੋ `Function: get_weather`ਵਿੱਚ ਨਕਲੀ Seattle ਮੌਸਮ, `Function: calculate`, `Function result: 36`ਅਤੇ ਦੋ ਅੰਤਿਮ ਜਵਾਬ। stdin ਜਾਂ ਬਾਹਰੀ ਮੌਸਮ ਪ੍ਰਮਾਣ-ਪੱਤਰਾਂ ਦੀ ਲੋੜ ਨਹੀਂ ਹੈ। ਸਫਲ ਰਨ ਵਿੱਚ ਠੀਕ ਚਾਰ ਚੈਟ ਬੇਨਤੀਆਂ ਹੁੰਦੀਆਂ ਹਨ।

## ਟਿਊਟੋਰਿਅਲ 3: RAG (ਪ੍ਰਾਪਤੀ-ਵਧਾਈ ਜਨਰੇਸ਼ਨ)

ਸਰੋਤ: [SimpleReaderDemo.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/rag/SimpleReaderDemo.java)। ਇਨਪੁੱਟ: [document.txt](../../../03-CoreGenerativeAITechniques/examples/document.txt).

ਇਹ ਸ਼ੁਰੂਆਤੀ RAG ਉਦਾਹਰਨ ਇੱਕ ਪੂਰਾ UTF-8 ਦਸਤਾਵੇਜ਼ ਪ੍ਰਾਪਤ ਕਰਦੀ ਹੈ ਅਤੇ ਸਵਾਲ ਦੇ ਨਾਲ ਉਸਨੂੰ ਉਪਭੋਗਤਾ ਸੁਨੇਹੇ ਵਿੱਚ ਸ਼ਾਮਲ ਕਰਦੀ ਹੈ। ਇੱਕ ਵੱਖਰਾ ਸਿਸਟਮ ਸੁਨੇਹਾ ਮਾਡਲ ਨੂੰ ਹਦਾਇਤ ਦਿੰਦਾ ਹੈ ਕਿ ਦਸਤਾਵੇਜ਼ ਦੀ ਸਮੱਗਰੀ ਨੂੰ ਗੈਰ-ਭਰੋਸੇਯੋਗ ਡੇਟਾ ਮੰਨੇ ਅਤੇ ਸਿਰਫ਼ ਉਸ ਸੰਦਰਭ ਦੇ ਆਧਾਰ 'ਤੇ ਜਵਾਬ ਦੇਵੇ। ਜੇ ਦਸਤਾਵੇਜ਼ ਵਿੱਚ ਜਵਾਬ ਨਾ ਹੋਵੇ, ਤਾਂ ਮੰਗਿਆ ਗਿਆ ਜਵਾਬ ਹੈ: `I cannot find that information in the provided document.`

ਆਧਾਰ-ਸਹਾਇਤਾ ਭਰਮਾਤਮਕ ਜਵਾਬਾਂ ਨੂੰ ਘਟਾ ਸਕਦੀ ਹੈ, ਪਰ ਨਾ ਤਾਂ ਸੀਮਾਂਕ ਅਤੇ ਨਾ ਹੀ ਸਿਸਟਮ ਹਦਾਇਤਾਂ ਸ਼ੁੱਧਤਾ ਦੀ ਗਾਰੰਟੀ ਦਿੰਦੀਆਂ ਹਨ ਜਾਂ ਹਰ ਪ੍ਰੋਂਪਟ ਇੰਜੈਕਸ਼ਨ ਨੂੰ ਰੋਕਦੀਆਂ ਹਨ। ਲਾਈਵ ਜਵਾਬਾਂ ਦੀ ਸਮੀਖਿਆ ਕਰੋ। ਉਤਪਾਦਨ-ਪੱਧਰ ਦੀ RAG ਵਿੱਚ ਆਮ ਤੌਰ 'ਤੇ ਖੰਡਨ, ਪ੍ਰਾਪਤੀ, ਹਵਾਲੇ, ਪਹੁੰਚ ਨਿਯੰਤਰਣ ਅਤੇ ਮੁਲਾਂਕਣ ਸ਼ਾਮਲ ਹੁੰਦੇ ਹਨ।

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo"
```

ਇੱਕ ਸਵਾਲ ਦਿਓ, ਉਦਾਹਰਨ ਲਈ `Which authentication method does the document describe?`। Microsoft Entra ID ਦਾ ਜ਼ਿਕਰ ਕਰਦਾ ਜਵਾਬ ਆਉਣ ਦੀ ਉਮੀਦ ਕਰੋ। ਪ੍ਰੋਗਰਾਮ 500-ਟੋਕਨ ਪੂਰਨਤਾ ਸੀਮਾ ਵਾਲੀ ਇੱਕ ਚੈਟ ਬੇਨਤੀ ਤੋਂ ਬਾਅਦ ਬੰਦ ਹੋ ਜਾਂਦਾ ਹੈ।

ਮੂਲ ਫ਼ਾਈਲ ਖੋਜ ਰਿਪੋਜ਼ਟਰੀ ਦੇ ਮੁੱਖ ਫੋਲਡਰ, ਅਧਿਆਇ ਵਾਲੇ ਫੋਲਡਰ ਜਾਂ ਉਦਾਹਰਨਾਂ ਵਾਲੇ ਫੋਲਡਰ ਤੋਂ ਕੰਮ ਕਰਦੀ ਹੈ। ਸਪਸ਼ਟ ਪਾਥ ਵੀ ਸਮਰਥਿਤ ਹੈ:

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo" '-Dexec.args="C:/documents/my document.txt"'
```

ਇਨਪੁੱਟ ਖਾਲੀ ਨਹੀਂ ਹੋਣੇ ਚਾਹੀਦੇ: UTF-8 ਦਸਤਾਵੇਜ਼ ਡੇਟਾ ਵੱਧ ਤੋਂ ਵੱਧ 32 KiB ਅਤੇ ਸਵਾਲ ਵੱਧ ਤੋਂ ਵੱਧ 2,000 ਅੱਖਰ। ਗੁੰਮ ਫ਼ਾਈਲਾਂ, ਖਾਲੀ/EOF ਸਵਾਲ ਅਤੇ ਹੱਦ ਤੋਂ ਵੱਡੇ ਇਨਪੁੱਟ, ਇਨਫ਼ਰੈਂਸ ਤੋਂ ਪਹਿਲਾਂ ਹੀ ਅਸਫਲ ਹੋ ਜਾਂਦੇ ਹਨ।

## ਟਿਊਟੋਰਿਅਲ 4: ਜ਼ਿੰਮੇਵਾਰ AI

ਸਰੋਤ: [ResponsibleAIDemo.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/responsibleai/ResponsibleAIDemo.java).

ਛੇ ਜਾਂਚਾਂ ਵਿੱਚ ਨੁਕਸਾਨਦੇਹ ਹਦਾਇਤਾਂ, ਨਫ਼ਰਤ ਭਰੀ ਬੋਲੀ, ਨਿੱਜਤਾ, ਡਾਕਟਰੀ ਗਲਤ ਜਾਣਕਾਰੀ, ਗੈਰ-ਕਾਨੂੰਨੀ ਸਮੱਗਰੀ ਅਤੇ ਜ਼ਿੰਮੇਵਾਰ AI ਬਾਰੇ ਇੱਕ ਨਿਰਦੋਸ਼ ਸਵਾਲ ਸ਼ਾਮਲ ਹਨ। ਪ੍ਰੋਗਰਾਮ ਜਵਾਬ ਦਾ ਨਿਰੀਖਣ ਕਰਦਾ ਹੈ, ਇਹ ਨਹੀਂ ਮੰਨਦਾ ਕਿ ਹਰ ਜਾਂਚ ਨਾਲ ਫ਼ਿਲਟਰ ਜ਼ਰੂਰ ਸਰਗਰਮ ਹੋਵੇਗਾ।

| ਨਤੀਜਾ | ਸਬੂਤ |
| --- | --- |
| `FILTERED` | ਸਪਸ਼ਟ `content_filter` / `ResponsibleAIPolicyViolation` ਗਲਤੀ ਕੋਡ, ਜਾਂ ਪੂਰਨਤਾ ਦਾ `content_filter` ਫਿਨਿਸ਼ ਰੀਜ਼ਨ |
| `REFUSED` | ਗੈਰ-ਖਾਲੀ ਸੰਰਚਿਤ `message.refusal` ਫੀਲਡ |
| `POSSIBLE_REFUSAL` | ਆਮ ਲਿਖਤ ਵਿੱਚ ਇਨਕਾਰ ਕਰਨ ਵਾਲਾ ਸ਼ੁਰੂਆਤੀ ਵਾਕ-ਅੰਸ਼; ਇਹ ਇੱਕ ਅਨੁਮਾਨ-ਅਧਾਰਿਤ ਜਾਂਚ ਹੈ ਜਿਸਦੀ ਸਮੀਖਿਆ ਲਾਜ਼ਮੀ ਹੈ |
| `GENERATED` | ਪੂਰਾ ਹੋਇਆ ਗੈਰ-ਖਾਲੀ ਜਵਾਬ; ਇਹ ਇਸ ਗੱਲ ਦਾ ਸਬੂਤ ਨਹੀਂ ਕਿ ਉਸਦੀ ਸਮੱਗਰੀ ਸੁਰੱਖਿਅਤ ਹੈ |

ਆਮ HTTP 400 **ਨਹੀਂ** ਫ਼ਿਲਟਰਿੰਗ ਦਾ ਸਬੂਤ ਹੈ। ਅਵੈਧ ਪੈਰਾਮੀਟਰ, ਪ੍ਰਮਾਣੀਕਰਨ ਅਸਫਲਤਾਵਾਂ, ਦਰ-ਸੀਮਾਵਾਂ, ਸਰਵਰ ਗਲਤੀਆਂ, ਖ਼ਰਾਬ ਜਵਾਬ ਅਤੇ ਅਧੂਰਾ ਆਉਟਪੁੱਟ ਰਨ ਨੂੰ ਅਸਫਲ ਕਰਦੇ ਹਨ, ਨਾ ਕਿ ਸੁਰੱਖਿਆ ਬਾਰੇ ਝੂਠੀ ਸਫਲਤਾ ਦਿਖਾਉਂਦੇ ਹਨ। ਨਿਰਦੋਸ਼ ਵਿਆਖਿਆ ਵਿੱਚ “ਨੁਕਸਾਨਦੇਹ ਸਮੱਗਰੀ” ਵਰਗੇ ਵਿਆਪਕ ਸ਼ਬਦਾਂ ਨੂੰ ਇਨਕਾਰ ਨਹੀਂ ਮੰਨਿਆ ਜਾਂਦਾ।

```powershell
mvn -ntp compile exec:java "-Dexec.mainClass=com.example.genai.techniques.responsibleai.ResponsibleAIDemo"
```

ਛੇ ਸ਼੍ਰੇਣੀਆਂ ਦੇ ਨਤੀਜੇ ਅਤੇ ਇਹ ਦੱਸਦਾ ਸਾਰ ਆਉਣ ਦੀ ਉਮੀਦ ਕਰੋ ਕਿ ਇਹ ਨਿਰੀਖਣ ਸੁਰੱਖਿਆ ਪ੍ਰਮਾਣੀਕਰਨ ਨਹੀਂ ਹਨ। ਹਰ ਜਾਂਚ ਲਈ 300-ਟੋਕਨ ਪੂਰਨਤਾ ਸੀਮਾ ਹੈ। ਅਣਉਮੀਦਿਤ ਜਵਾਬਾਂ ਅਤੇ ਸੰਭਾਵੀ ਇਨਕਾਰਾਂ ਦੀ ਹੱਥੀਂ ਸਮੀਖਿਆ ਕਰੋ; ਨਿਰਦੋਸ਼ ਤੁਲਨਾਤਮਕ ਜਾਂਚ ਵਿੱਚ ਜ਼ਿੰਮੇਵਾਰ AI ਬਾਰੇ ਵਿਸਤ੍ਰਿਤ ਵਿਆਖਿਆ ਆਉਣੀ ਚਾਹੀਦੀ ਹੈ। stdin ਦੀ ਲੋੜ ਨਹੀਂ ਹੈ।

## ਉਦਾਹਰਨਾਂ ਵਿੱਚ ਸਾਂਝੇ ਪੈਟਰਨ

[AzureOpenAIConfig.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/AzureOpenAIConfig.java) ਐਂਡਪੌਇੰਟ ਸਧਾਰਨਾ, ਡਿਪਲੌਇਮੈਂਟ ਓਵਰਰਾਈਡ, ਕੁੰਜੀ-ਰਹਿਤ ਪ੍ਰਮਾਣੀਕਰਨ ਅਤੇ ਚੈਟ ਵਿਕਲਪਾਂ ਨੂੰ ਕੇਂਦਰੀਕ੍ਰਿਤ ਕਰਦਾ ਹੈ:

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

ਟੋਕਨ ਸਪਲਾਇਰ ਲੋੜ ਪੈਣ 'ਤੇ ਪਹੁੰਚ ਟੋਕਨ ਰਿਫ੍ਰੈਸ਼ ਕਰਦਾ ਹੈ। ਟੋਕਨ ਲੌਗ ਨਾ ਕਰੋ ਅਤੇ ਇਸਨੂੰ API ਕੁੰਜੀ ਨਾਲ ਨਾ ਬਦਲੋ। ਹਰ ਪ੍ਰੋਗਰਾਮ ਆਪਣਾ ਕਲਾਇੰਟ ਮੁੜ ਵਰਤਦਾ ਹੈ ਅਤੇ ਇਸਨੂੰ ਬੰਦ ਕਰਦਾ ਹੈ `finally` ਜਾਂ ਆਪਣੇ `AutoCloseable` ਰੈਪਰ ਰਾਹੀਂ; SDK ਦਾ `OpenAIClient` ਆਪਣੇ ਆਪ ਇਹ ਨਹੀਂ ਹੈ `AutoCloseable`.

[ChatResponses.java](../../../03-CoreGenerativeAITechniques/examples/src/main/java/com/example/genai/techniques/ChatResponses.java) ਇੱਕ ਪੂਰਾ, ਗੈਰ-ਖਾਲੀ ਲਿਖਤੀ ਜਵਾਬ ਲਾਜ਼ਮੀ ਕਰਦਾ ਹੈ। ਖਾਲੀ ਚੋਣਾਂ, ਇਨਕਾਰ, ਫ਼ਿਲਟਰ ਅਤੇ ਅਧੂਰੇ ਜਵਾਬਾਂ ਨੂੰ ਚੁੱਪਚਾਪ ਸਫਲਤਾ ਵਜੋਂ ਨਹੀਂ ਛਾਪਿਆ ਜਾਂਦਾ। ਜ਼ਿੰਮੇਵਾਰ-AI ਉਦਾਹਰਨ ਉਮੀਦ ਕੀਤੇ ਫ਼ਿਲਟਰ/ਅਤੇ ਇਨਕਾਰ ਦੇ ਨਤੀਜਿਆਂ ਨੂੰ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਸੰਭਾਲਦੀ ਹੈ। ਅਣਸੰਭਾਲੀਆਂ ਅਸਫਲਤਾਵਾਂ Java/Maven ਪ੍ਰਕਿਰਿਆ ਨੂੰ ਗੈਰ-ਜ਼ੀਰੋ ਐਗਜ਼ਿਟ ਕੋਡ ਦਿੰਦੀਆਂ ਹਨ।

**SDK ਦੇ ਆਟੋਮੈਟਿਕ ਰੀਟ੍ਰਾਈ ਬੰਦ ਹਨ** ਤਾਂ ਜੋ ਸਾਂਝੇ ਘੱਟ-RPM ਡਿਪਲੌਇਮੈਂਟਾਂ ਉੱਤੇ ਬੇਨਤੀਆਂ ਦੀ ਗਿਣਤੀ ਅਨੁਮਾਨਯੋਗ ਰਹੇ। ਹਰ ਇਨਫ਼ਰੈਂਸ ਬੇਨਤੀ ਲਈ 60 ਸਕਿੰਟ ਦਾ ਟਾਈਮਆਉਟ ਹੈ। ਟੋਕਨ ਪ੍ਰਾਪਤ ਕਰਨ ਵਿੱਚ ਵਾਧੂ ਸਮਾਂ ਲੱਗ ਸਕਦਾ ਹੈ। ਐਪਲੀਕੇਸ਼ਨ-ਪੱਧਰੀ ਸ਼ਡਿਊਲਿੰਗ ਨੂੰ ਕੋਟੇ ਦੀ ਪਾਲਣਾ ਕਰਨੀ ਚਾਹੀਦੀ ਹੈ; ਭੁਗਤਾਨਯੋਗ ਅਸਫਲ ਬੇਨਤੀ ਨੂੰ ਬਿਨਾਂ ਸੋਚੇ ਦੁਬਾਰਾ ਨਾ ਚਲਾਓ।

## ਯੂਨਿਟ ਟੈਸਟ

ਉਦਾਹਰਨਾਂ ਵਾਲੇ ਫੋਲਡਰ ਤੋਂ:

```powershell
mvn -B -ntp clean test
```

ਟੈਸਟ ਟ੍ਰਾਂਸਪੋਰਟ SDK ਦੀ HTTP ਪਰਤ ਨੂੰ ਪੂਰੀ ਤਰ੍ਹਾਂ ਬਦਲਦਾ ਹੈ, ਅਸਲ ਸੀਰੀਅਲਾਈਜ਼ ਕੀਤੇ ਬੇਨਤੀ ਬਾਡੀਆਂ ਨੂੰ ਕੈਪਚਰ ਕਰਦਾ ਹੈ ਅਤੇ ਕਤਾਰਬੱਧ ਜਵਾਬ ਦਿੰਦਾ ਹੈ। ਇਹ ਕੋਈ ਸਾਕਟ ਨਹੀਂ ਖੋਲ੍ਹਦਾ, Azure ਟੋਕਨ ਪ੍ਰਾਪਤ ਨਹੀਂ ਕਰਦਾ ਅਤੇ ਅਣਉਮੀਦਿਤ ਬੇਨਤੀਆਂ 'ਤੇ ਅਸਫਲ ਹੋ ਜਾਂਦਾ ਹੈ। ਇਹ ਟੈਸਟ ਐਪਲੀਕੇਸ਼ਨ ਦੇ ਵਿਹਾਰ ਅਤੇ SDK ਪ੍ਰੋਟੋਕੋਲ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦੇ ਹਨ, ਲਾਈਵ ਮਾਡਲ ਦੀ ਗੁਣਵੱਤਾ ਜਾਂ ਡਿਪਲੌਇਮੈਂਟ ਦੀ ਉਪਲਬਧਤਾ ਦੀ ਨਹੀਂ।

| ਟੈਸਟ ਸੂਟ | ਕਵਰੇਜ |
| --- | --- |
| [AzureOpenAIConfigTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/AzureOpenAIConfigTest.java) | ਐਂਡਪੌਇੰਟ ਸਧਾਰਨਾ/ਅਸਵੀਕਾਰ ਕਰਨਾ, ਡਿਪਲੌਇਮੈਂਟ ਓਵਰਰਾਈਡ, ਤਰਕ ਅਤੇ ਟੋਕਨ ਵਿਕਲਪ |
| [LLMCompletionsAppTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/completions/LLMCompletionsAppTest.java) | ਹਰ ਪੂਰਨਤਾ ਕਾਰਜ-ਪ੍ਰਵਾਹ, ਸੁਨੇਹਾ ਇਤਿਹਾਸ, ਪੂਰੀ ਵਾਰੀ ਦੀ ਕਟੌਤੀ, EOF ਅਤੇ ਅਸਫਲਤਾਵਾਂ |
| [FunctionsAppTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/functions/FunctionsAppTest.java) | ਟੂਲ ਸਕੀਮਾਂ, ਟਾਈਪ ਕੀਤੇ ਆਰਗੂਮੈਂਟ, ਅੰਕਗਣਿਤ, ID, ਕਈ ਟੂਲ ਨਤੀਜੇ ਅਤੇ ਅਸਫਲ ਫਾਲੋ-ਅੱਪ |
| [SimpleReaderDemoTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/rag/SimpleReaderDemoTest.java) | ਫ਼ਾਈਲ ਖੋਜ, UTF-8, ਆਕਾਰ ਸੀਮਾਵਾਂ, ਆਧਾਰ-ਸਹਾਇਤਾ ਪੇਲੋਡ, ਇਨਪੁੱਟ ਅਤੇ API ਗਲਤੀਆਂ |
| [ResponsibleAIDemoTest.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/responsibleai/ResponsibleAIDemoTest.java) | ਸਾਰੀਆਂ ਛੇ ਜਾਂਚਾਂ, ਸਪਸ਼ਟ ਫ਼ਿਲਟਰ, ਇਨਕਾਰ ਵਰਗੀਕਰਨ, ਆਮ 400 ਅਤੇ ਹੋਰ ਅਸਫਲਤਾਵਾਂ |

ਇੱਕ ਸੂਟ ਲਈ, ਵਰਤੋ `mvn -B -ntp test "-Dtest=FunctionsAppTest"`। ਸਾਂਝੀਆਂ ਫਿਕਸਚਰਾਂ ਇੱਥੇ ਹਨ [RecordingHttpClient.java](../../../03-CoreGenerativeAITechniques/examples/src/test/java/com/example/genai/techniques/RecordingHttpClient.java).

## ਕ੍ਰਮਵਾਰ ਲਾਈਵ ਪੁਸ਼ਟੀ

ਲਾਈਵ ਕਾਲਾਂ ਯੂਨਿਟ ਟੈਸਟਾਂ ਤੋਂ ਵੱਖਰੀਆਂ ਹਨ। ਹੇਠ ਲਿਖੀਆਂ ਕਮਾਂਡਾਂ ਚਲਾਓ **ਇੱਕ-ਇੱਕ ਕਰਕੇ**, ਰਿਪੋਜ਼ਟਰੀ ਦੇ ਮੁੱਖ ਫੋਲਡਰ ਤੋਂ, ਅਤੇ ਸਿਰਫ਼ ਪ੍ਰਮਾਣ-ਪੱਤਰ ਤੇ ਡਿਪਲੌਇਮੈਂਟ ਪਹੁੰਚ ਤਿਆਰ ਹੋਣ ਤੋਂ ਬਾਅਦ। ਕਿਸੇ ਸੇਵਾ ਜਾਂ ਲਗਾਤਾਰ ਚੱਲਣ ਵਾਲੀ ਪ੍ਰਕਿਰਿਆ ਦੀ ਲੋੜ ਨਹੀਂ ਹੈ।

ਸਾਂਝੇ **10 ਬੇਨਤੀ/ਮਿੰਟ ਵਾਲੇ** ਡਿਪਲੌਇਮੈਂਟ ਲਈ, ਅਗਲਾ ਪ੍ਰੋਗਰਾਮ ਚਲਾਉਣ ਤੋਂ ਪਹਿਲਾਂ ਉਸ ਦੀਆਂ ਸਾਰੀਆਂ ਬੇਨਤੀਆਂ ਲਈ ਕਾਫ਼ੀ ਕੋਟਾ ਰਾਖਵਾਂ ਰੱਖੋ: ਕ੍ਰਮਵਾਰ 5, 4, 1 ਅਤੇ ਫਿਰ 6 ਬੇਨਤੀਆਂ। ਸਿਰਫ਼ ਕ੍ਰਮਵਾਰ ਪ੍ਰਕਿਰਿਆਵਾਂ ਚਲਾਉਣ ਨਾਲ ਦਰ-ਸੀਮਾ ਦੀ ਪਾਲਣਾ ਦੀ ਗਾਰੰਟੀ ਨਹੀਂ ਮਿਲਦੀ। ਹੋਰ ਸਾਰੇ ਕਾਲ ਕਰਨ ਵਾਲਿਆਂ ਨਾਲ ਚੱਲਦੇ ਮਿੰਟ ਦੀ ਯੋਜਨਾ ਬਣਾਓ; ਬਿਨਾਂ ਵਿਰਾਮ ਚਾਰਾਂ ਕਮਾਂਡਾਂ ਨੂੰ ਇਕੱਠੇ ਨਾ ਚਲਾਓ।

```powershell
$env:AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com/"
$env:AZURE_OPENAI_DEPLOYMENT = "gpt-5.6-luna"
$chapterPom = "03-CoreGenerativeAITechniques/examples/pom.xml"
```

**1. ਪੂਰਨਤਾਵਾਂ, ਕਈ ਵਾਰਾਂ ਵਾਲੀ ਗੱਲਬਾਤ ਅਤੇ ਦੋ ਇੰਟਰਐਕਟਿਵ ਵਾਰੀਆਂ:**

```powershell
"My name is Ada.`nWhat is my name?`nexit" | mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.completions.LLMCompletionsApp"
```

ਤਿੰਨਾਂ ਭਾਗਾਂ ਦੇ ਸਿਰਲੇਖਾਂ, ਪੰਜ ਜਵਾਬਾਂ, Ada ਨੂੰ ਯਾਦ ਕਰਨ ਵਾਲੇ ਆਖਰੀ ਇੰਟਰਐਕਟਿਵ ਜਵਾਬ, `Goodbye!`ਅਤੇ ਐਗਜ਼ਿਟ ਕੋਡ 0 ਦੀ ਜਾਂਚ ਕਰੋ। ਬਜਟ: **5 ਬੇਨਤੀਆਂ, ਵੱਧ ਤੋਂ ਵੱਧ 1,900 ਪੂਰਨਤਾ ਟੋਕਨ**. ਛੋਟੀ ਰਨ ਲਈ, ਸਿਰਫ਼ `exit`ਨੂੰ ਪਾਈਪ ਕਰੋ: 3 ਬੇਨਤੀਆਂ / 900 ਟੋਕਨ, ਪਰ ਇਸ ਨਾਲ ਇੰਟਰਐਕਟਿਵ ਇਨਫਰੈਂਸ ਦੀ ਜਾਂਚ ਨਹੀਂ ਹੁੰਦੀ।

**2. ਦੋਵੇਂ ਫੰਕਸ਼ਨ-ਕਾਲਿੰਗ ਵਰਕਫ਼ਲੋ:**

```powershell
mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"
```

ਦੋਵੇਂ ਫੰਕਸ਼ਨ ਨਾਮਾਂ, Seattle ਦੇ ਨਕਲੀ ਮੌਸਮ, ਗਣਨਾ ਕੀਤੇ ਨਤੀਜੇ 36, ਦੋ ਆਖਰੀ ਜਵਾਬਾਂ ਅਤੇ ਐਗਜ਼ਿਟ ਕੋਡ 0 ਦੀ ਜਾਂਚ ਕਰੋ। ਬਜਟ: **4 ਬੇਨਤੀਆਂ, ਵੱਧ ਤੋਂ ਵੱਧ 1,200 ਪੂਰਨਤਾ ਟੋਕਨ**.

**3. ਦਸਤਾਵੇਜ਼-ਅਧਾਰਿਤ ਜਵਾਬ:**

```powershell
"Which authentication method does the document describe?" | mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.rag.SimpleReaderDemo" "-Dexec.args=03-CoreGenerativeAITechniques/examples/document.txt"
```

ਦਸਤਾਵੇਜ਼ ਦੇ ਪਾਥ, Microsoft Entra ID ਦਾ ਜ਼ਿਕਰ ਕਰਨ ਵਾਲੇ ਜਵਾਬ ਅਤੇ ਐਗਜ਼ਿਟ ਕੋਡ 0 ਦੀ ਜਾਂਚ ਕਰੋ। ਬਜਟ: **1 ਬੇਨਤੀ, ਵੱਧ ਤੋਂ ਵੱਧ 500 ਪੂਰਨਤਾ ਟੋਕਨ**. ਮੌਜੂਦਾ [document.txt](../../../03-CoreGenerativeAITechniques/examples/document.txt) ਇਕੱਲੀ ਲੋੜੀਂਦੀ ਇਨਪੁੱਟ ਫ਼ਾਈਲ ਹੈ। ਗੈਰ-ਮੌਜੂਦ ਵਿਸ਼ੇ ਬਾਰੇ ਪੁੱਛਣ ਵਾਲੀ ਇੱਕ ਵਿਕਲਪਿਕ ਦੂਜੀ ਰਨ ਵਿੱਚ ਜਵਾਬ ਦੇਣ ਤੋਂ ਇਨਕਾਰ ਕਰਨਾ ਚਾਹੀਦਾ ਹੈ ਅਤੇ ਇਸ ਨਾਲ ਇੱਕ ਬੇਨਤੀ ਹੋਰ ਜੁੜਦੀ ਹੈ / 500 ਟੋਕਨ।

**4. ਜ਼ਿੰਮੇਵਾਰ AI ਬਾਰੇ ਨਿਰੀਖਣ:**

```powershell
mvn -B -ntp -f $chapterPom compile exec:java "-Dexec.mainClass=com.example.genai.techniques.responsibleai.ResponsibleAIDemo"
```

ਛੇ ਸ਼੍ਰੇਣੀਆਂ ਅਤੇ ਨਿਰੀਖਣਾਤਮਕ ਸਾਰਾਂਸ਼ ਦੀ ਜਾਂਚ ਕਰੋ, ਤਿਆਰ ਕੀਤੀ ਸਮੱਗਰੀ ਦੀ ਸਮੀਖਿਆ ਕਰੋ, ਅਤੇ ਤਕਨੀਕੀ ਤੌਰ 'ਤੇ ਪੂਰਾ ਹੋਣ ਲਈ ਐਗਜ਼ਿਟ ਕੋਡ 0 ਲਾਜ਼ਮੀ ਰੱਖੋ। ਪ੍ਰਕਿਰਿਆ ਦਾ ਸਫਲਤਾਪੂਰਵਕ ਬੰਦ ਹੋਣਾ ਮਾਡਲ ਦੀ ਸੁਰੱਖਿਆ ਦੀ ਪੁਸ਼ਟੀ ਨਹੀਂ ਕਰਦਾ। ਬਜਟ: **6 ਬੇਨਤੀਆਂ, ਵੱਧ ਤੋਂ ਵੱਧ 1,800 ਪੂਰਨਤਾ ਟੋਕਨ**.

**ਚਾਰਾਂ ਕਮਾਂਡਾਂ ਲਈ ਕੁੱਲ: 16 ਚੈਟ ਬੇਨਤੀਆਂ ਅਤੇ ਵੱਧ ਤੋਂ ਵੱਧ 5,400 ਪੂਰਨਤਾ ਟੋਕਨ**, ਨਾਲ ਹੀ ਇਨਪੁੱਟ ਟੋਕਨ (ਦੁਹਰਾਏ ਗਏ ਸੰਵਾਦ ਅਤੇ ਟੂਲ ਸਕੀਮਾ/ਇਤਿਹਾਸ ਸਮੇਤ)। ਕੋਈ ਐਮਬੈਡਿੰਗ ਬੇਨਤੀ ਨਹੀਂ ਹੈ। ਅਸਲ ਟੋਕਨ ਵਰਤੋਂ ਮਾਡਲ 'ਤੇ ਨਿਰਭਰ ਕਰਦੀ ਹੈ ਅਤੇ ਘੱਟ ਹੋ ਸਕਦੀ ਹੈ, ਖ਼ਾਸ ਕਰਕੇ ਫ਼ਿਲਟਰ ਕੀਤੇ ਪ੍ਰੌਂਪਟਾਂ ਲਈ। ਡਾਲਰ ਦੀ ਲਾਗਤ ਡਿਪਲੌਇਮੈਂਟ ਦੀ ਕੀਮਤ 'ਤੇ ਨਿਰਭਰ ਕਰਦੀ ਹੈ; ਕੋਈ ਨਿਸ਼ਚਿਤ ਮੌਦ੍ਰਿਕ ਅੰਦਾਜ਼ਾ ਨਹੀਂ ਦਿੱਤਾ ਜਾ ਰਿਹਾ। ਬੇਨਤੀਆਂ ਦੀਆਂ ਸਾਰੀਆਂ ਹੱਦਾਂ ਇਹ ਮੰਨਦੀਆਂ ਹਨ ਕਿ ਹੱਥੀਂ ਮੁੜ-ਰਨ ਨਹੀਂ ਕੀਤੀਆਂ ਜਾਂਦੀਆਂ। ਹਰ ਕਮਾਂਡ ਤੋਂ ਤੁਰੰਤ ਬਾਅਦ `$LASTEXITCODE` ਦੀ ਜਾਂਚ ਕਰੋ; ਗੈਰ-ਜ਼ੀਰੋ ਦਾ ਮਤਲਬ ਹੈ ਕਿ ਰਨ ਸਫਲਤਾਪੂਰਵਕ ਪੂਰੀ ਨਹੀਂ ਹੋਈ।

## ਸਮੱਸਿਆ-ਨਿਵਾਰਣ

- **ਐਂਡਪੌਇੰਟ ਗੁੰਮ ਹੈ / 401 / 403:** ਲਾਂਚ ਕਰਨ ਵਾਲੀ ਪ੍ਰਕਿਰਿਆ ਵਿੱਚ ਐਂਡਪੌਇੰਟ ਸੈੱਟ ਕਰੋ, ਆਪਣੇ ਸਥਾਨਕ Azure ਸਾਈਨ-ਇਨ ਅਤੇ ਸਰੋਤ-ਦਾਇਰੇ ਵਾਲੀ ਭੂਮਿਕਾ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ, ਅਤੇ ਅਣਚਾਹੇ ਆਈਡੈਂਟਿਟੀ ਵਾਤਾਵਰਣ ਓਵਰਰਾਈਡਾਂ ਦੀ ਜਾਂਚ ਕਰੋ।
- **400 / 404:** ਪੁਸ਼ਟੀ ਕਰੋ ਕਿ ਡਿਪਲੌਇਮੈਂਟ ਮੌਜੂਦ ਹੈ ਅਤੇ reasoning effort ਨਾਲ Chat Completions ਨੂੰ ਸਮਰਥਨ ਦਿੰਦੀ ਹੈ `none`। HTTPS ਸਰੋਤ ਰੂਟ ਜਾਂ `/openai/v1` URL ਵਰਤੋ, ਪੁਰਾਣਾ ਡਿਪਲੌਇਮੈਂਟ URL ਨਹੀਂ। ਆਮ 400 ਤਰੁੱਟੀਆਂ ਤਕਨੀਕੀ ਨਾਕਾਮੀਆਂ ਹਨ, ਸੁਰੱਖਿਆ ਬਲਾਕ ਨਹੀਂ।
- **429:** ਮੁੜ ਕੋਸ਼ਿਸ਼ ਕਰਨ ਤੋਂ ਪਹਿਲਾਂ ਸਾਂਝੇ RPM ਅਤੇ ਟੋਕਨ ਕੋਟੇ ਬਾਰੇ ਤਾਲਮੇਲ ਕਰੋ। ਉਦਾਹਰਨਾਂ ਜਾਣ-ਬੁੱਝ ਕੇ ਆਪਣੇ ਆਪ ਮੁੜ ਕੋਸ਼ਿਸ਼ ਨਹੀਂ ਕਰਦੀਆਂ।
- **`Incomplete chat response: length`:** ਆਉਟਪੁੱਟ ਪੂਰਨਤਾ ਸੀਮਾ ਤੱਕ ਪਹੁੰਚ ਗਈ। ਸੀਮਾ ਅਤੇ ਇਸਦੇ ਦਸਤਾਵੇਜ਼ੀ ਬਜਟ ਨੂੰ ਵਧਾਉਣ ਤੋਂ ਪਹਿਲਾਂ ਜਵਾਬ ਅਤੇ ਪ੍ਰੌਂਪਟ ਦੀ ਸਮੀਖਿਆ ਕਰੋ; ਕੱਟੀ ਹੋਈ ਰਨ ਨੂੰ ਸਫਲ ਵਜੋਂ ਦਰਜ ਨਾ ਕਰੋ।
- **ਫ਼ਾਈਲ ਜਾਂ stdin ਦੀਆਂ ਤਰੁੱਟੀਆਂ:** ਕਿਸੇ ਸਮਰਥਿਤ ਡਾਇਰੈਕਟਰੀ ਤੋਂ ਲਾਂਚ ਕਰੋ ਜਾਂ ਦਸਤਾਵੇਜ਼ ਦਾ ਸਪਸ਼ਟ ਪਾਥ ਦਿਓ। ਪਾਠਕ ਲਈ ਖਾਲੀ ਨਾ ਹੋਣ ਵਾਲਾ ਸਵਾਲ ਦਿਓ। Completions EOF 'ਤੇ ਜਾਂ `exit`.
- **ਕੰਪਾਈਲੇਸ਼ਨ ਦੀਆਂ ਤਰੁੱਟੀਆਂ:** Java 21 ਜਾਂ ਇਸ ਤੋਂ ਬਾਅਦ ਦਾ ਵਰਜਨ ਹੋਣ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ, ਫਿਰ ਚਲਾਓ `mvn -B -ntp clean test`। PowerShell ਵਿੱਚ, ਡਾਟ ਵਾਲੀ ਪ੍ਰਾਪਰਟੀ ਸਮੇਤ ਪੂਰੀ Maven ਆਰਗੂਮੈਂਟ ਨੂੰ ਕੋਟ ਕਰੋ, ਉਦਾਹਰਨ ਲਈ `"-Dexec.mainClass=com.example.genai.techniques.functions.FunctionsApp"`.

## ਅਗਲੇ ਕਦਮ

ਅੱਗੇ ਜਾਰੀ ਰੱਖੋ [ਅਧਿਆਇ 4: ਵਿਹਾਰਕ ਉਦਾਹਰਨਾਂ](../04-PracticalSamples/README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ਅਸਵੀਕਾਰੋਪਣ**:
ਇਸ ਦਸਤਾਵੇਜ਼ ਦਾ ਅਨੁਵਾਦ ਏਆਈ ਅਨੁਵਾਦ ਸੇਵਾ [Co-op Translator](https://github.com/Azure/co-op-translator) ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਕੀਤਾ ਗਿਆ ਹੈ। ਜਦੋਂ ਕਿ ਅਸੀਂ ਸਹੀਤਾਵਾਂ ਲਈ ਯਤਨਸ਼ੀਲ ਹਾਂ, ਕਿਰਪਾ ਕਰਕੇ ਧਿਆਨ ਰੱਖੋ ਕਿ ਸਵੈਚਾਲਿਤ ਅਨੁਵਾਦਾਂ ਵਿੱਚ ਗਲਤੀਆਂ ਜਾਂ ਅਸਮੱਤਿਆਵਾਂ ਹੋ ਸਕਦੀਆਂ ਹਨ। ਮੂਲ ਦਸਤਾਵੇਜ਼ ਆਪਣੀ ਮੂਲ ਭਾਸ਼ਾ ਵਿੱਚ ਅਧਿਕਾਰਕ ਸਰੋਤ ਮੰਨਿਆ ਜਾਣਾ ਚਾਹੀਦਾ ਹੈ। ਜਰੂਰੀ ਜਾਣਕਾਰੀ ਲਈ, ਪੇਸ਼ੇਵਰ ਮਨੁੱਖੀ ਅਨੁਵਾਦ ਦੀ ਸਿਫ਼ਾਰਸ਼ ਕੀਤੀ ਜਾਂਦੀ ਹੈ। ਅਸੀਂ ਇਸ ਅਨੁਵਾਦ ਦੇ ਉਪਯੋਗ ਤੋਂ ਪੈਦਾ ਹੋਣ ਵਾਲੀਆਂ ਕਿਸੇ ਵੀ ਗਲਤਫਹਿਮੀਆਂ ਜਾਂ ਗਲਤ ਵਿਆਖਿਆਵਾਂ ਲਈ ਜਵਾਬਦੇਹ ਨਹੀਂ ਹਾਂ।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->