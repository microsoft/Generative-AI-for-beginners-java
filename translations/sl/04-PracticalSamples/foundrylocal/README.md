# Vadnica za Foundry Local in Spring Boot

Zaženite majhen jezikovni model v svojem računalniku in pokličite njegovo
končno točko REST, združljivo z OpenAI, iz konzolne aplikacije Java. Ne uporabljamo uvedbe v Azure, prijave v Azure,
ključa API-ja v oblaku ali sklepanja v oblaku. **GPT-5.6 Luna je na voljo samo v Azure;
ne konfigurirajte ga kot model Foundry Local.**

## Različice in predpogoji

| Komponenta | Različica |
| --- | --- |
| Java | 21 ali novejša |
| Maven | 3.6.3 ali novejša |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (lokalni strežnik REST) | 2.0.1 |
| Node.js (lokalni strežnik REST) | 20 ali novejša |
| Foundry Local CLI (izbirna, ločena izdaja) | 0.10.3, predogledna izdaja |

Spring Boot upravlja različice Spring Framework, Jackson, JUnit in vtičnikov Maven.
Ta primer neposredno uporablja OpenAI Java SDK, ne pa Spring AI. Odstranjena sta bila
neuporabljena lastnost mejnika Spring AI in repozitorij.

Priporočeni začetni model je **Qwen 2.5 0.5B**, različica za CPE
`qwen2.5-0.5b-instruct-generic-cpu:4` (približno 822 MB v katalogu).
Za njegovo izvajanje niso potrebni ponudniki izvajanja za GPE. Izrecno lahko izberete tudi druge podprte majhne modele, shranjene v predpomnilniku.
Namestitev modela in izvajalnega okolja zahteva omrežno povezavo;
pozivi in sklepanje ostanejo lokalni. Foundry Local lahko kljub onemogočeni nepotrebni telemetriji
še vedno izpisuje minimalne diagnostične podatke izvajalnega okolja.

Naslednje ukaze zaženite iz imenika tega vzorca.

## Gradnja in preizkušanje Jave

```powershell
mvn clean verify
```

Preizkusi pogodbe HTTP zaženejo začasni strežnik vmesnika loopback in preizkusijo dejanski
OpenAI Java SDK. Zajemajo serializacijo zahtev, odkrivanje modelov, izrecno izbiro modela,
dvoumne ali nepravilno oblikovane sezname modelov, napake HTTP, prazne odgovore,
URL-je, ki omogočajo samo lokalni dostop, in posredovanje napak ukazne vrstice. Ne potrebujejo modela ali
omrežnega dostopa, razen za namestitev odvisnosti Maven. Preizkus v živo je izbiren.

## Zagon lokalnega modela

### Priporočeno: strežnik SDK z zaklenjeno različico

Za Javo ni izvirnega SDK-ja Foundry Local. Majhen pomočnik Node.js gosti strežnik REST
uradnega SDK-ja; aplikacija in zahteva za klepet pa ostaneta v Javi.

Namestite odvisnosti izvajalnega okolja z zaklenjenimi različicami:

```powershell
npm ci
```

Če Windows x64 med izvirno namestitvijo SDK-ja ne more dostopati do NuGet, uporabite priloženi
nadomestni postopek. Prenese ustrezen uradni arhiv izvajalnega okolja z GitHub, preveri
zgoščeno vrednost SHA-256 izdaje in namesti datoteke DLL ob izvirni dodatek. Ne
onemogoči preverjanja TLS, ne zahteva povišanih dovoljenj in ne spreminja izvorne kode SDK-ja.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Izpišite modele, ki so že shranjeni v predpomnilniku tega računalnika:

```powershell
npm run start:foundry -- --list
```

Ob prvem zagonu izrecno dovolite prenos majhnega modela za CPE:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Pri naslednjih zagonih izpustite `--download` če želite zahtevati predpomnjeni model:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Pomočnik daje prednost ustreznemu modelu v predpomnilniku, sprejme vzdevek ali natančen ID različice
in zavrne manjkajoči model, razen če je podan `--download` . Registrira samo ponudnika izvajanja
izbranega modela, kadar je to potrebno. Različice za GPE v predpomnilniku lahko
še vedno zahtevajo združljive pakete ponudnika izvajanja in gonilnike.

Če so vrata 5273 zasedena, podajte `--port 0` prosta vrata. Pomočnik ob pripravljenosti izpiše
`FOUNDRY_LOCAL_BASE_URL`, natančen `FOUNDRY_LOCAL_MODEL` ID in njegov PID.
V Javi uporabite izpisano končno točko. Med izvajanjem Jave pustite ta terminal odprt;
**Ctrl+C** ustavi strežnik REST in sprosti model.

Privzeti predpomnilnik je `~/.foundry/cache/models`. Nastavite `FOUNDRY_LOCAL_CACHE_DIR` za uporabo
drugega obstoječega predpomnilnika. Dnevniki in stanje pomočnika se shranjujejo v
`target/foundry-local` imeniku tega vzorca. Ustavite pomočnika, preden zaženete `mvn clean`.

### Izbirno: Foundry Local CLI

CLI in SDK imata neodvisni izdaji: CLI **0.10.3** vključuje SDK **1.2.4**;
zgornji pomočnik pa uporablja SDK **2.0.1**. Z namestitvijo najnovejšega CLI-ja ne namestite
najnovejšega jezikovnega SDK-ja. Oglejte si [opombe ob izdaji CLI-ja](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

V sistemu Windows uporabite ukaz za namestitev za posameznega uporabnika, če CLI ni nameščen:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Ali pa nadgradite obstoječo namestitev:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x zamenja stare ukaze `foundry service` z novimi `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` zahteva že prenesen model. Za `foundry model --help` ukaze za prenos preverite
dejansko končno točko v izpisu stanja; CLI sicer privzeto uporabi samodejno dodeljena vrata. CLI-ja in pomočnika SDK ne zaženite
na istih vratih. Ko končate:
Ko končate:

```powershell
foundry server stop
```

## Zagon aplikacije Java

V drugem terminalu nastavite končno točko in natančni ID modela, ki ju izpiše strežnik:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Ali pa zaženite zapakirano aplikacijo:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Edina vstopna točka Java je `com.example.Application`. Izpiše izbrano
končno točko, dejanski ID modela, poziv in ustvarjeni odgovor, nato pa zapre kontekst Spring
in odjemalca HTTP. Neuspešno sklepanje ali manjkajoče besedilo odgovora povzroči
izhod z napako namesto nadomestnega rezultata, ki bi bil videti kot uspešen.

### Konfiguracija

| Spremenljivka okolja | Privzeta vrednost | Namen |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Končna točka HTTP vmesnika loopback, vključno s `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Prazno | Natančen ID modela; sicer izberi edini oglaševani model |
| `FOUNDRY_LOCAL_PROMPT` | Enostavčno vprašanje o lokalnih modelih | Poziv, ki ga pošlje izvajalnik konzole |

Enakovredni argumenti Spring so `--foundry.local.base-url=...`,
`--foundry.local.model=...`, in `--foundry.local.prompt=...`.
Sprejete so samo končne točke HTTP vmesnika loopback. Oddaljene/končne točke v oblaku, vdelani
poverilnice, nizi poizvedbe in poti brez `/v1` so zavrnjeni.

Prazna nastavitev modela deluje samo, če `/v1/models` oglašuje natanko en model.
Oglaševani model ni nujno naložen. Če je oglaševanih več modelov,
nastavite natančen ID naloženega modela, namesto da se zanašate na vrstni red v katalogu.

Zahteve uporabljajo `temperature=0`, omejitev izhoda na 150 žetonov, časovno omejitev 120 sekund in
brez samodejnih ponovnih poskusov. Polje zahteve `max_tokens` je uporabljeno namenoma:
pogodba REST za Foundry Local ga podpira, čeprav ga OpenAI Java za novejše modele v oblaku označuje kot zastarelo.
Identiteta modela izhaja iz konfiguracije ali odkrivanja,
ne pa iz trditev modela o samem sebi.

## Preverjanje v živo

Ko lokalni strežnik deluje, zaženite vse preizkuse, vključno z izbirnim preizkusom v živo.
Vrata končne točke zamenjajte z vrednostjo, ki jo izpiše strežnik. Lastnosti Maven z ločili v PowerShellu
zapišite v narekovajih:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Preizkus v živo pokliče `Application.main`, poda dejstvo »Glavno mesto
Francije je Pariz,« vpraša po mestu in preveri, ali je dejansko ustvarjeno besedilo
`Paris`. Preveri semantični rezultat, ne le uspešnega stanja HTTP.

To je integracijski preizkus, ne merilo natančnosti. Med preverjanjem je ta
model 0.5B na ločen poziv »2 + 2« odgovoril z `3` prek Jave in neposrednega
REST. Ne zanašajte se nanj pri računanju ali zagotavljanju dejstev brez neodvisnega
preverjanja; za izračune uporabite deterministična orodja.

## Odpravljanje težav

| Simptom | Preverite |
| --- | --- |
| Povezava zavrnjena | Počakajte na sporočilo o pripravljenosti; uporabite izpisana vrata in `/v1` pot. |
| Oglaševanih je več modelov | Nastavite `FOUNDRY_LOCAL_MODEL` na natančen ID naloženega modela. |
| Model manjka | Uporabite `--list`ali izrecno dovolite prenos z `--download`. |
| Ponudnik GPE ne deluje ali se zatakne | Uporabite majhen model za CPE. Model za GPE v predpomnilniku še vedno potrebuje svojega ponudnika. |
| CLI še vedno deluje `initializing` | Preberite `foundry server logs --lines 80`; ustavite demon in uporabite pomočnika SDK. |
| TLS za NuGet/prenos ni uspel | Odpravite težave z omrežnim dostopom ali uporabite zgoraj navedeni preverjeni nadomestni postopek za Windows x64. Ne onemogočite TLS. |
| Vrata so zasedena | Uporabite `--port 0` in konfigurirajte Javo z izpisano končno točko. |
| Ni možnosti ali pa je besedilo prazno | Aplikacija namerno odpove; preglejte dnevnike modela in izvajalnega okolja. |

## Izvorna koda in reference

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): enkratni izvajalnik Spring Boot.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): tipizirano odkrivanje in lokalni klepet z dopolnjevanjem.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): pogodba HTTP, izvajalnik in preizkusi v živo.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): strežnik REST uradnega SDK-ja z izbiro modela iz predpomnilnika in čiščenjem.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): preverjen nadomestni postopek za izvirno izvajalno okolje Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), in [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): konfiguracija in odvisnosti.
- [Integracija REST za Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Izdaja Foundry Local 2.0.1 in opombe o selitvi](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Poglavje 04: Praktični vzorci](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->