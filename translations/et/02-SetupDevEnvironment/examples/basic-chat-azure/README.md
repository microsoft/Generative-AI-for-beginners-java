# Lihtne vestlus Azure AI Foundryga – terviklik näide

See näide on lihtne Spring Booti rakendus, mis loob ühenduse **Azure AI Foundry** mudeliga, kasutades **võtmeta autentimist** (Microsoft Entra ID kaudu) ja testib teie seadistust. See kasutab Spring AI `ChatClient`kihti, mida toetab **ametlik OpenAI Java SDK** ja **Azure OpenAI v1** lõpp-punkt.

Versioonid failis [pom.xml](../../../../../02-SetupDevEnvironment/examples/basic-chat-azure/pom.xml) on Spring Boot **4.1.1**, Spring AI **2.0.1**, OpenAI Java **4.63.1**, Azure Identity **1.18.6**, ja dotenv-java **3.2.0**. Näidis kasutab `spring-ai-starter-model-openai` ja deklareerib selgesõnaliselt `openai-java` ja `azure-identity`; Spring AI 2 eemaldas vana Azure OpenAI käivituskomponendi.

## Sisukord

- [Eeltingimused](#prerequisites)
- [Kiirkäivitus](#quick-start)
- [Autentimise toimimine](#how-authentication-works)
- [Rakenduse käivitamine](#running-the-application)
  - [Maveni kasutamine](#using-maven)
  - [VS Code'i kasutamine](#using-vs-code)
  - [Oodatav väljund](#expected-output)
- [Konfiguratsiooni viide](#configuration-reference)
  - [Keskkonnamuutujad](#environment-variables)
  - [Springi konfiguratsioon](#spring-configuration)
- [Tõrkeotsing](#troubleshooting)
  - [Levinud probleemid](#common-issues)
  - [Silumisrežiim](#debug-mode)
- [Järgmised sammud](#next-steps)
- [Ressursid](#resources)

## Eeltingimused

Enne selle näite käivitamist veenduge, et teil oleks:

- Azure AI Foundry ressurss, millel on `gpt-5.6-luna` juurutus – looge see käsuga `azd up` või käsitsi, järgides [Azure AI Foundry seadistamise juhendit](../../getting-started-azure-openai.md)
- Selle ressursi jaoks **Cognitive Services OpenAI User** roll (Bicepi mallid määravad selle rolli teie eest)
- Azure'i [Azure CLI (`az`)](https://learn.microsoft.com/cli/azure/install-azure-cli), millesse olete sisse logitud `az login`
- Java 21+ ja Maven 3.9+

> **API-võtit pole vaja** — autentimine toimub võtmeta Microsoft Entra ID kaudu.

## Kiirkäivitus

```bash
# 1. Navigate to project
cd 02-SetupDevEnvironment/examples/basic-chat-azure

# 2. Sign in so keyless auth can get a token
az login

# 3. Configure the endpoint
#    - If you ran `azd up`, .env was written for you (skip this).
#    - Otherwise copy the template and set AZURE_OPENAI_ENDPOINT:
cp .env.example .env

# 4. Run the application
mvn spring-boot:run
```

## Autentimise toimimine

See näide kasutab autentimiseks **Microsoft Entra ID-d** — API-võtit pole vaja.

Rakendus konfigureerib autentimise selgesõnaliselt failis [BasicChatApplication.java](../../../../../02-SetupDevEnvironment/examples/basic-chat-azure/src/main/java/com/example/BasicChatApplication.java):

1. `azureCredential()` loob `BearerTokenCredential` kasutades `AuthenticationUtil.getBearerTokenSupplier` koos `DefaultAzureCredential` ja `https://ai.azure.com/.default` ulatusega.
2. `azureOpenAiClient()` loob `OpenAIClient` koos `OpenAIOkHttpClient.builder()`, teisendab ressursi lõpp-punktiks `/openai/v1`ja edastab kandja mandaadi koos `.credential(...)`.
3. `azureChatModel()` edastab selle kliendi Spring AI `OpenAiChatModel`käsutusse, mis toetab õppetunni `ChatClient`.

Need selgesõnalised oad takistavad globaalsel `OPENAI_API_KEY` Azure'i autentimist üle kirjutamast. API-võtme väljajätmine YAML-failist üksi ei taga autentimise seadistamist. `DefaultAzureCredential` saab kohalikult kasutada teie `az login` seanssi või Azure'i hallatavat identiteeti; valitud identiteedil peab olema eespool loetletud ressursiroll.

## Rakenduse käivitamine

### Maveni kasutamine

```bash
mvn spring-boot:run
```

### VS Code'i kasutamine

1. Avage projekt VS Code'is
2. Vajutage `F5` või kasutage paneeli „Run and Debug“
3. Valige konfiguratsioon „Spring Boot-BasicChatApplication“

> **Märkus**: Rakendus laadib faili `.env` oma töökataloogist, ka siis, kui see käivitatakse VS Code'ist.

### Oodatav väljund

Näidisväljund pärast edukat käivitamist (käivituslogid on välja jäetud; vastuse sõnastus võib erineda):

```text
Starting Basic Chat with Azure OpenAI...
Environment variables loaded from .env file
Endpoint: https://your-resource.openai.azure.com/
Deployment: gpt-5.6-luna
Auth: keyless (Microsoft Entra ID via DefaultAzureCredential)
Connecting to Azure OpenAI...
Sending prompt: What is AI in a short sentence? Max 100 words.

AI Response:
================
AI, or Artificial Intelligence, is the simulation of human intelligence in machines programmed to think and learn like humans.
================

Success! Azure OpenAI connection is working correctly.
```

## Konfiguratsiooni viide

### Keskkonnamuutujad

| Muutuja | Kirjeldus | Nõutav | Näide |
|----------|-------------|----------|---------|
| `AZURE_OPENAI_ENDPOINT` | Foundry (Azure OpenAI) lõpp-punkti URL | Jah | `https://my-resource.openai.azure.com/` |
| `AZURE_OPENAI_DEPLOYMENT` | Vestlusmudeli juurutuse nimi | Ei | `gpt-5.6-luna` (vaikimisi) |

> Puudub **API-võtme** muutuja — autentimine toimub võtmeta (Microsoft Entra ID kaudu, kasutades `az login`).

### Springi konfiguratsioon

Faili [application.yml](../../../../../02-SetupDevEnvironment/examples/basic-chat-azure/src/main/resources/application.yml) sätted kasutavad `spring.ai.openai` prefiksit ja lihtsustatud vestlusomadusi (pole `options` plokki):

```yaml
spring:
  ai:
    openai:
      base-url: ${AZURE_OPENAI_ENDPOINT}
      microsoft-foundry: true
      chat:
        model: ${AZURE_OPENAI_DEPLOYMENT:gpt-5.6-luna}
        reasoning-effort: none
        max-completion-tokens: 500
```

`model` on **Azure'i juurutuse nimi**. Autentimine toimub eespool kirjeldatud selgesõnaliste ubade kaudu, mitte `api-key` sätte kaudu. Õppetund keelab arutluse ja piirab lõpetuse tokenite arvu 500-ga; see jätab `temperature` ja pärand- `max-tokens` määramata.

Microsoft soovitab uute rakenduste jaoks kasutada [ametlikku OpenAI SDK-d koos Azure OpenAI v1 ja Responses API-ga](https://learn.microsoft.com/azure/foundry/openai/supported-languages?pivots=programming-language-java). Chat Completions on selle olemasoleva sõnumipõhise õppetunni jaoks endiselt toetatud. GPT-5.6 puhul peavad Chat Completionsi tööriistu sisaldavad päringud määrama `reasoning_effort` väärtuseks `none`; arutluse ja tööriistade kombineerimisel kasutage Responses API-t. Vaadake [arutlusmudelite tööriistakutseid](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning#tool-calling-with-reasoning-models).

## Tõrkeotsing

### Levinud probleemid

<details>
<summary><strong>Viga: 401 / „PermissionDenied“ / tõrked tokeniga</strong></summary>

- Käivitage `az login` — võtmeta autentimiseks on tokeni saamiseks vaja aktiivset sisselogimist
- Veenduge, et teie kontol oleks ressursi jaoks roll **Cognitive Services OpenAI User** ressursi juures
- Kui määrasite rolli just nüüd, oodake selle jõustumist minut
- Veenduge, et oleksite õiges rentnikus ja/tellimuses (`az account show`)
</details>

<details>
<summary><strong>Viga: „Lõpp-punkt ei ole kehtiv“ / ühenduse vead</strong></summary>

- Veenduge, et `AZURE_OPENAI_ENDPOINT` oleks täielik baasaadress (nt `https://your-resource.openai.azure.com/`)
- Kontrollige, kas lõpus oleva kaldkriipsu kasutus on järjepidev
- Veenduge, et lõpp-punkt vastaks ettevalmistatud ressursile (`azd env get-values`)
</details>

<details>
<summary><strong>Viga: „Juurutust ei leitud“</strong></summary>

- Veenduge, et `AZURE_OPENAI_DEPLOYMENT` vastaks Azure'i juurutuse nimele
- Kontrollige, kas mudel on edukalt juurutatud ja aktiivne
- Vaikimisi juurutuse nimi on `gpt-5.6-luna`
</details>

<details>
<summary><strong>Viga: 429 / päringumäära limiit ületatud</strong></summary>

- GPT-5.6 Luna vaikejuurutuse Global Standardi maht on 10: 10 päringut/minutis ja 10 000 tokenit/minutis
- Käivitage näited ükshaaval ja oodake enne uuesti proovimist teenuse korduskatsete intervall
- See lihtne näide keelab SDK automaatsed korduskatsed, seega kuvatakse nurjunud päringu viga otse
</details>

<details>
<summary><strong>VS Code: keskkonnamuutujaid ei laadita</strong></summary>

- Veenduge, et teie `.env` fail asuks projekti juurkataloogis (samal tasemel kui `pom.xml`)
- Proovige käivitada `mvn spring-boot:run` VS Code'i integreeritud terminalis
- Kontrollige, kas VS Code'i Java laiendus on õigesti installitud
</details>

### Silumisrežiim

Üksikasjaliku logimise lubamiseks eemaldage failis need read kommentaaridest [application.yml](../../../../../02-SetupDevEnvironment/examples/basic-chat-azure/src/main/resources/application.yml):

```yaml
logging:
  level:
    "[org.springframework.ai]": DEBUG
    "[com.azure]": DEBUG
```

## Järgmised sammud

**Seadistamine on lõpetatud!** Jätkake õpiteekonda:

[3. peatükk: generatiivse tehisintellekti põhitehnikad](../../../03-CoreGenerativeAITechniques/README.md)

## Ressursid

- [Spring AI 2 üleminek OpenAI Java SDK-le](https://docs.spring.io/spring-ai/reference/upgrade-notes.html#_openai_java_sdk_transition)
- [Ametlik OpenAI Java SDK koos Azure OpenAI v1-ga](https://learn.microsoft.com/azure/foundry/openai/supported-languages?pivots=programming-language-java)
- [Võtmeta autentimine Microsoft Entra ID-ga](https://learn.microsoft.com/azure/ai-foundry/foundry-models/how-to/configure-entra-id)
- [Azure AI Foundry portaal](https://ai.azure.com/)
- [Azure AI Foundry dokumentatsioon](https://learn.microsoft.com/azure/ai-foundry/)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Lahtiütlus**:
See dokument on tõlgitud kasutades AI tõlketeenust [Co-op Translator](https://github.com/Azure/co-op-translator). Kuigi me püüdleme täpsuse poole, palun pange tähele, et automatiseeritud tõlgetes võib esineda vigu või ebatäpsusi. Originaaldokument selle emakeeles tuleks pidada autoriteetseks allikaks. Olulise teabe puhul soovitatakse kasutada professionaalset inimtõlget. Me ei vastuta selle tõlkega seotud eksimustest või valesti mõistmistest.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->