# Tutorial Spring Boot di Foundry Local

Esegui un piccolo modello linguistico sul tuo computer e richiama il suo endpoint
REST compatibile con OpenAI da un'applicazione Java console. Non vengono usati distribuzioni su Azure, accessi ad Azure,
chiavi API cloud né inferenze cloud. **GPT-5.6 Luna è disponibile solo su Azure; non
configurarlo come modello Foundry Local.**

## Versioni e prerequisiti

| Componente | Versione |
| --- | --- |
| Java | 21 o versione successiva |
| Maven | 3.6.3 o versione successiva |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (server REST locale) | 2.0.1 |
| Node.js (server REST locale) | 20 o versione successiva |
| CLI Foundry Local (facoltativa, versione indipendente) | 0.10.3 anteprima |

Spring Boot gestisce le versioni di Spring Framework, Jackson, JUnit e dei plugin Maven.
Questo esempio usa direttamente OpenAI Java SDK, non Spring AI. La vecchia proprietà milestone di
Spring AI e il repository inutilizzati sono stati rimossi.

Il modello iniziale consigliato è **Qwen 2.5 0.5B**, variante CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (circa 822 MB nel catalogo).
Evita di dover usare provider di esecuzione GPU. È possibile selezionare esplicitamente altri modelli piccoli supportati e memorizzati nella cache.
L'installazione del modello e del runtime richiede l'accesso alla rete;
prompt e inferenze rimangono locali. Foundry Local può comunque generare diagnostica minima del runtime
anche se la telemetria non essenziale è disabilitata.

Esegui i comandi seguenti dalla directory di questo esempio.

## Compilare e testare Java

```powershell
mvn clean verify
```

I test del contratto HTTP avviano un server loopback effimero ed esercitano l'effettivo
OpenAI Java SDK. Coprono la serializzazione delle richieste, il rilevamento dei modelli, la selezione esplicita dei modelli,
elenchi di modelli ambigui o malformati, errori HTTP, risposte vuote, URL solo locali
e la propagazione degli errori della riga di comando. Non richiedono modelli né
accesso alla rete oltre all'installazione delle dipendenze Maven. Il test live è facoltativo.

## Avviare il modello locale

### Consigliato: server SDK con versione bloccata

Non esiste un SDK Java nativo di Foundry Local. Il piccolo helper Node.js ospita il server REST
dell'SDK ufficiale; l'applicazione e la richiesta di chat rimangono in Java.

Installa le dipendenze del runtime con versione bloccata:

```powershell
npm ci
```

Se Windows x64 non riesce a raggiungere NuGet durante l'installazione nativa dell'SDK, usa il fallback fornito.
Scarica l'archivio ufficiale del runtime GitHub corrispondente, verifica il digest SHA-256 della
release e prepara i relativi file DLL accanto all'add-on nativo. Non
disabilita la convalida TLS, richiede privilegi elevati né modifica il codice sorgente dell'SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Elenca i modelli già memorizzati nella cache su questo computer:

```powershell
npm run start:foundry -- --list
```

Al primo avvio, autorizza esplicitamente il download del piccolo modello CPU:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Negli avvii successivi, ometti `--download` per richiedere un modello nella cache:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

L'helper preferisce un modello corrispondente presente nella cache, accetta un alias o un ID esatto della variante
e rifiuta un modello mancante se non viene fornito `--download` . Registra solo il provider di esecuzione del modello selezionato, se necessario.
Le varianti GPU memorizzate nella cache possono
comunque richiedere pacchetti e driver compatibili del provider di esecuzione.

Se la porta 5273 è occupata, passa `--port 0` per usare una porta disponibile. Quando è pronto, l'helper stampa
`FOUNDRY_LOCAL_BASE_URL`, l'ID esatto `FOUNDRY_LOCAL_MODEL` e il PID.
Usa l'endpoint stampato in Java. Lascia aperto questo terminale mentre esegui Java;
**Ctrl+C** arresta il server REST e rilascia il modello.

La cache predefinita è `~/.foundry/cache/models`. Imposta `FOUNDRY_LOCAL_CACHE_DIR` per usare una
cache esistente diversa. I log e lo stato dell'helper vengono scritti nella directory di questo esempio.
`target/foundry-local` Arresta l'helper prima di eseguire `mvn clean`.

### Facoltativo: CLI Foundry Local

CLI e SDK hanno versioni indipendenti: la CLI **0.10.3** include l'SDK **1.2.4**;
l'helper qui sopra usa l'SDK **2.0.1**. L'installazione della CLI più recente non installa l'ultima versione dell'SDK linguistico. Consulta le
note di rilascio della [CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Su Windows, se la CLI non è presente, usa il comando di installazione per utente:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Oppure aggiorna un'installazione esistente:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

La CLI 0.10.x sostituisce i vecchi `foundry service` comandi con `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` richiede un modello già scaricato. Controlla `foundry model --help` i
comandi di download. Usa l'endpoint effettivo indicato nell'output di stato; altrimenti, la CLI
usa per impostazione predefinita una porta assegnata automaticamente. Non avviare la CLI e l'helper SDK
sulla stessa porta. Al termine:

```powershell
foundry server stop
```

## Eseguire l'applicazione Java

In un secondo terminale, imposta l'endpoint e l'ID esatto del modello stampati dal server:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Oppure esegui l'applicazione pacchettizzata:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

L'unico punto di ingresso Java è `com.example.Application`. Stampa l'endpoint selezionato, l'ID effettivo
del modello, il prompt e la risposta generata, quindi chiude il contesto Spring
e il client HTTP. Un'inferenza non riuscita o l'assenza di testo nella risposta genera un
codice di uscita di errore, anziché un segnaposto che sembra indicare un successo.

### Configurazione

| Variabile d'ambiente | Valore predefinito | Scopo |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Endpoint HTTP loopback, incluso `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Vuoto | ID esatto del modello; altrimenti seleziona l'unico modello pubblicizzato |
| `FOUNDRY_LOCAL_PROMPT` | Una domanda di una frase sui modelli locali | Prompt inviato dall'esecutore della console |

Gli argomenti Spring equivalenti sono `--foundry.local.base-url=...`,
`--foundry.local.model=...`e `--foundry.local.prompt=...`.
Sono accettati solo endpoint HTTP loopback. Gli endpoint cloud/remoti, le credenziali incorporate, le stringhe di query
e i percorsi senza `/v1` vengono rifiutati.

Un'impostazione del modello vuota funziona solo se `/v1/models` pubblicizza esattamente un modello.
Un modello pubblicizzato non è necessariamente caricato. Se vengono pubblicizzati più modelli,
imposta l'ID esatto del modello caricato, senza affidarti all'ordine del catalogo.

Le richieste usano `temperature=0`, un limite di output di 150 token, un timeout di 120 secondi e
nessun nuovo tentativo automatico. Il campo della richiesta `max_tokens` è intenzionale: è
supportato dal contratto REST di Foundry Local, anche se OpenAI Java lo considera obsoleto
per i modelli cloud più recenti. L'identità del modello deriva dalla configurazione o dal
rilevamento, non dalle dichiarazioni del modello su sé stesso.

## Convalida live

Con il server locale in esecuzione, esegui tutti i test, incluso il test live facoltativo.
Sostituisci la porta dell'endpoint con il valore stampato dal server. In PowerShell, racchiudi tra virgolette le
proprietà Maven contenenti punti:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Il test live richiama `Application.main`, fornisce il fatto «La capitale della
Francia è Parigi», chiede la città e verifica che il testo effettivamente generato sia
`Paris`. Verifica un risultato semantico, non solo il buon esito dello stato HTTP.

Questo è un controllo d'integrazione, non un benchmark di accuratezza. Durante la convalida, questo
modello 0.5B ha risposto a un prompt separato «2 + 2» con `3` sia tramite Java sia tramite REST
diretto. Non farvi affidamento per calcoli o accuratezza fattuale senza una verifica
indipendente; usa strumenti deterministici per i calcoli.

## Risoluzione dei problemi

| Sintomo | Verifica |
| --- | --- |
| Connessione rifiutata | Attendi il messaggio di pronto; usa la porta stampata e il `/v1` percorso. |
| Sono stati pubblicizzati più modelli | Imposta `FOUNDRY_LOCAL_MODEL` sull'ID esatto del modello caricato. |
| Modello mancante | Usa `--list`, oppure autorizza esplicitamente un download con `--download`. |
| Il provider GPU non funziona o si blocca | Usa il piccolo modello CPU. Un modello GPU memorizzato nella cache richiede comunque il relativo provider. |
| La CLI è ancora in esecuzione `initializing` | Leggi `foundry server logs --lines 80`; arresta il daemon e usa l'helper SDK. |
| Errore TLS NuGet/durante il download | Risolvi i problemi di accesso alla rete o usa il fallback verificato per Windows x64 qui sopra. Non disabilitare TLS. |
| Porta occupata | Usa `--port 0` e configura Java con l'endpoint stampato. |
| Nessuna scelta o testo vuoto | L'applicazione genera deliberatamente un errore; esamina i log del modello e del runtime. |

## Codice sorgente e riferimenti

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): esecutore Spring Boot a esecuzione singola.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): rilevamento tipizzato e completamenti chat locali.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): test del contratto HTTP, dell'esecutore e live.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): server REST dell'SDK ufficiale con selezione dei modelli memorizzati nella cache e pulizia.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): fallback verificato del runtime nativo per Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), e [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): configurazione e dipendenze.
- [Integrazione REST di Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Note di rilascio e migrazione di Foundry Local 2.0.1](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Capitolo 04: esempi pratici](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Questo documento è stato tradotto utilizzando il servizio di traduzione AI [Co-op Translator](https://github.com/Azure/co-op-translator). Sebbene ci impegniamo per garantire la precisione, si prega di notare che le traduzioni automatizzate possono contenere errori o imprecisioni. Il documento originale nella sua lingua nativa deve essere considerato la fonte autorevole. Per informazioni critiche, si raccomanda una traduzione professionale effettuata da un essere umano. Non siamo responsabili per eventuali malintesi o interpretazioni errate derivanti dall’uso di questa traduzione.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->