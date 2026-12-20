# Mafunzo ya Foundry Local Spring Boot

Endesha modeli ndogo ya lugha kwenye mashine yako na uite endpoint yake
ya REST inayooana na OpenAI kutoka kwenye programu ya Java ya koni. Hakuna uwekaji kwenye Azure, kuingia kwenye Azure,
ufunguo wa API ya wingu, au inference ya wingu inayotumika. **GPT-5.6 Luna inapatikana kwenye Azure pekee; usiisanidi
kama modeli ya Foundry Local.**

## Matoleo na mahitaji ya awali

| Kipengele | Toleo |
| --- | --- |
| Java | 21 au la baadaye |
| Maven | 3.6.3 au la baadaye |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (seva ya REST ya ndani) | 2.0.1 |
| Node.js (seva ya REST ya ndani) | 20 au la baadaye |
| Foundry Local CLI (hiari, toleo tofauti) | 0.10.3 ya onyesho la awali |

Spring Boot hudhibiti matoleo ya Spring Framework, Jackson, JUnit, na programu-jalizi ya Maven.
Mfano huu hutumia OpenAI Java SDK moja kwa moja, si Spring AI. Sifa ya zamani isiyotumika ya
hatua muhimu ya Spring AI na hazina yake vimeondolewa.

Modeli ya kuanzia inayopendekezwa ni **Qwen 2.5 0.5B**, lahaja ya CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (takriban MB 822 kwenye katalogi).
Huepusha hitaji la watoa huduma wa utekelezaji wa GPU. Modeli nyingine ndogo zinazotumika na zilizo katika akiba
zinaweza kuchaguliwa waziwazi. Usakinishaji wa modeli na runtime unahitaji ufikiaji wa mtandao;
maelekezo na inference hubaki kwenye mashine ya ndani. Foundry Local bado inaweza kutoa
uchunguzi mdogo wa runtime hata telemetry isiyo muhimu ikiwa imezimwa.

Tekeleza amri zifuatazo kutoka kwenye saraka hii ya mfano.

## Jenga na ujaribu Java

```powershell
mvn clean verify
```

Majaribio ya mkataba wa HTTP huanzisha seva ya muda ya loopback na kujaribu
OpenAI Java SDK halisi. Hufunika usimbaji wa maombi, ugunduzi wa modeli, uteuzi wa modeli
wazi, orodha za modeli zenye utata au zilizoharibika, hitilafu za HTTP, majibu tupu,
URL za ndani pekee, na uenezi wa hitilafu za mstari wa amri. Hayahitaji modeli au
ufikiaji wa mtandao zaidi ya usakinishaji wa utegemezi wa Maven. Jaribio la moja kwa moja ni la hiari.

## Anzisha modeli ya ndani

### Inapendekezwa: seva ya SDK iliyofungwa kwa toleo

Hakuna SDK asilia ya Java ya Foundry Local. Kisaidizi kidogo cha Node.js huendesha
seva ya REST ya SDK rasmi; programu na ombi la mazungumzo hubaki kwenye Java.

Sakinisha vitegemezi vya runtime vilivyofungwa kwa matoleo haya:

```powershell
npm ci
```

Ikiwa Windows x64 haiwezi kufikia NuGet wakati usakinishaji asilia wa SDK unapoendelea, tumia
mbinu mbadala iliyotolewa. Hupakua kumbukumbu rasmi ya runtime inayolingana kutoka GitHub, hukagua
muhtasari wa SHA-256 wa toleo, na kuweka DLL zake kando ya programu-jalizi asilia. Hai
zimi uthibitishaji wa TLS, hitaji ruhusa za juu, wala kurekebisha msimbo chanzo wa SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Orodhesha modeli ambazo tayari zimehifadhiwa kwenye akiba ya mashine hii:

```powershell
npm run start:foundry -- --list
```

Unapoiendesha kwa mara ya kwanza, ruhusu waziwazi upakuaji wa modeli ndogo ya CPU:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Katika uendeshaji unaofuata, acha `--download` ili kuhitaji modeli iliyo kwenye akiba:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Kisaidizi hupendelea modeli inayolingana iliyo kwenye akiba, hukubali jina mbadala au kitambulisho halisi cha lahaja,
na hukataa modeli isiyopatikana isipokuwa `--download` imetolewa. Husajili mtoa huduma wa utekelezaji wa
modeli iliyochaguliwa pekee, inapohitajika. Lahaja za GPU zilizo kwenye akiba bado zinaweza
kuhitaji vifurushi na viendeshi vinavyooana vya mtoa huduma wa utekelezaji.

Ikiwa porti ya 5273 inatumika, pitisha `--port 0` kwa porti inayopatikana. Kisaidizi huchapisha
`FOUNDRY_LOCAL_BASE_URL`, kitambulisho halisi cha `FOUNDRY_LOCAL_MODEL` na PID yake kinapokuwa tayari.
Tumia endpoint iliyochapishwa kwenye Java. Acha terminali hii wazi unapotekeleza Java;
**Ctrl+C** husimamisha seva ya REST na kuachilia modeli.

Akiba chaguomsingi ni `~/.foundry/cache/models`. Weka `FOUNDRY_LOCAL_CACHE_DIR` ili kutumia akiba tofauti iliyopo.
Kumbukumbu na hali ya kisaidizi huhifadhiwa kwenye saraka ya mfano huu. Simamisha kisaidizi kabla ya kutekeleza
`target/foundry-local` unapoendesha `mvn clean`.

### Hiari: Foundry Local CLI

CLI na SDK zina matoleo huru: CLI **0.10.3** hujumuisha SDK **1.2.4**;
kisaidizi kilicho hapo juu hutumia SDK **2.0.1**. Kusakinisha CLI ya hivi karibuni hakusakinishi
SDK ya lugha ya hivi karibuni. Tazama [maelezo ya toleo la CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Kwenye Windows, tumia amri ya usakinishaji ya mtumiaji binafsi ikiwa CLI haipo:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Au boresha usakinishaji uliopo:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x hubadilisha amri za zamani `foundry service` kwa `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` inahitaji modeli iliyopakuliwa tayari. Angalia `foundry model --help` kwa
amri za kupakua. Tumia endpoint halisi iliyo kwenye matokeo ya hali; CLI vinginevyo
hutumia porti iliyotolewa kiotomatiki. Usianzishe CLI na kisaidizi cha SDK
kwenye porti ileile. Ukimaliza:

```powershell
foundry server stop
```

## Endesha programu ya Java

Kwenye terminali ya pili, weka endpoint na kitambulisho halisi cha modeli vilivyochapishwa na seva yako:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Au endesha programu iliyofungashwa:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Njia pekee ya kuingilia Java ni `com.example.Application`. Huchapisha
endpoint iliyochaguliwa, kitambulisho halisi cha modeli, kidokezo, na jibu lililozalishwa, kisha hufunga muktadha wa Spring
na kiteja cha HTTP. Inference ikishindwa au maandishi ya jibu yakikosekana, programu hutoa
hali ya hitilafu badala ya jibu la kujifanya kuwa limefaulu.

### Usanidi

| Kigezo cha mazingira | Chaguomsingi | Madhumuni |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Endpoint ya HTTP ya loopback, ikijumuisha `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Tupu | Kitambulisho halisi cha modeli; vinginevyo chagua modeli pekee iliyotangazwa |
| `FOUNDRY_LOCAL_PROMPT` | Swali la sentensi moja kuhusu modeli za ndani | Kidokezo kinachotumwa na kiendeshi cha koni |

Hoja zinazolingana za Spring ni `--foundry.local.base-url=...`,
`--foundry.local.model=...`, na `--foundry.local.prompt=...`.
Ni endpoint za HTTP za loopback pekee zinazokubaliwa. Endpoint za mbali za/wingu, vitambulisho vilivyopachikwa,
vigezo vya hoja za URL, na njia zisizo na `/v1` hukatazwa.

Mpangilio tupu wa modeli hufanya kazi tu ikiwa `/v1/models` inatangaza modeli moja haswa.
Modeli iliyotangazwa haimaanishi lazima iwe imepakuliwa. Ikiwa modeli nyingi zimetangazwa,
weka kitambulisho halisi cha modeli iliyopakiwa badala ya kutegemea mpangilio wa katalogi.

Maombi hutumia `temperature=0`, kikomo cha matokeo cha tokeni 150, muda wa kusubiri wa sekunde 120, na
hakuna majaribio ya kiotomatiki tena. Sehemu ya ombi ya `max_tokens` imekusudiwa: inatumika
katika mkataba wa REST wa Foundry Local, ingawa OpenAI Java imeacha kupendekeza
sehemu hiyo kwa modeli mpya zaidi za wingu. Utambulisho wa modeli hutokana na usanidi au
ugunduzi, wala si madai ya modeli kuhusu yenyewe.

## Uthibitishaji wa moja kwa moja

Seva ya ndani ikiwa inaendesha, endesha majaribio yote pamoja na jaribio la moja kwa moja la hiari.
Badilisha porti ya endpoint iwe thamani iliyochapishwa na seva yako. Weka sifa za Maven zilizo na nukta
ndani ya alama za kunukuu kwenye PowerShell:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Jaribio la moja kwa moja huita `Application.main`, hutoa ukweli "Mji mkuu wa
Ufaransa ni Paris," huuliza kuhusu jiji hilo, na kuthibitisha kwamba maandishi halisi yaliyotolewa ni
`Paris`. Hukagua matokeo ya maana, si hali ya HTTP iliyofaulu tu.

Huu ni ukaguzi wa muunganisho, si kipimo cha usahihi. Wakati wa uthibitishaji, modeli hii ya
0.5B ilijibu kidokezo tofauti cha "2 + 2" kwa `3` kupitia Java na REST
ya moja kwa moja. Usiitegemee kwa hesabu au usahihi wa ukweli bila
uthibitishaji huru; tumia zana bainifu kwa mahesabu.

## Utatuzi wa matatizo

| Dalili | Kagua |
| --- | --- |
| Muunganisho umekataliwa | Subiri ujumbe wa kuwa tayari; tumia porti iliyochapishwa na njia ya `/v1` . |
| Modeli nyingi zimetangazwa | Weka `FOUNDRY_LOCAL_MODEL` kuwa kitambulisho halisi cha modeli iliyopakiwa. |
| Modeli haipo | Tumia `--list`, au ruhusu upakuaji waziwazi kwa kutumia `--download`. |
| Mtoa huduma wa GPU unashindwa au kukwama | Tumia modeli ndogo ya CPU. Modeli ya GPU iliyo kwenye akiba bado inahitaji mtoa huduma wake. |
| CLI bado ni `initializing` | Soma `foundry server logs --lines 80`; simamisha daemon na utumie kisaidizi cha SDK. |
| TLS ya NuGet/imeshindwa kupakua | Rekebisha ufikiaji wa mtandao au tumia mbinu mbadala iliyothibitishwa ya Windows x64 iliyo hapo juu. Usizime TLS. |
| Porti inatumika | Tumia `--port 0` na usanidi Java kwa endpoint iliyochapishwa. |
| Hakuna chaguo au maandishi tupu | Programu hushindwa kimakusudi; kagua kumbukumbu za modeli na runtime. |

## Msimbo chanzo na marejeleo

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): kiendeshi cha Spring Boot cha mara moja.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): ugunduzi wenye aina maalum na ukamilishaji wa mazungumzo wa ndani.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): majaribio ya mkataba wa HTTP, kiendeshi, na ya moja kwa moja.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): seva ya REST ya SDK rasmi yenye uteuzi wa modeli zilizo kwenye akiba na usafishaji.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): mbinu mbadala iliyothibitishwa ya runtime asilia ya Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), na [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): usanidi na vitegemezi.
- [Muunganisho wa REST wa Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Toleo la Foundry Local 2.0.1 na maelezo ya uhamishaji](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Sura ya 04: Mifano ya vitendo](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->