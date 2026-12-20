# Foundry Local -opas Spring Bootille

Suorita pientä kielimallia omalla koneellasi ja kutsu sen OpenAI-yhteensopivaa
REST-päätepistettä Java-konsolisovelluksesta. Azure-käyttöönottoa, Azureen kirjautumista,
pilvipalvelun API-avainta tai pilvipalvelussa suoritettavaa päättelyä ei käytetä. **GPT-5.6 Luna on saatavilla vain Azuressa; älä
määritä sitä Foundry Local -malliksi.**

## Versiot ja edellytykset

| Komponentti | Versio |
| --- | --- |
| Java | 21 tai uudempi |
| Maven | 3.6.3 tai uudempi |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (paikallinen REST-palvelin) | 2.0.1 |
| Node.js (paikallinen REST-palvelin) | 20 tai uudempi |
| Foundry Local CLI (valinnainen, erillinen julkaisu) | 0.10.3-esiversio |

Spring Boot hallinnoi Spring Frameworkin, Jacksonin, JUnitin ja Maven-lisäosan versioita.
Tässä esimerkissä käytetään suoraan OpenAI Java SDK:ta, ei Spring AI:ta. Käyttämätön vanha
Spring AI:n virstanpylväsominaisuus ja repositorio on poistettu.

Suositeltu aloitusmalli on **Qwen 2.5 0.5B**, CPU-versio
`qwen2.5-0.5b-instruct-generic-cpu:4` (luettelossa noin 822 Mt).
Se ei edellytä GPU-suorituksen tarjoajia. Muita tuettuja, välimuistiin tallennettuja pieniä malleja
voi valita erikseen. Mallin ja suoritusympäristön asennus edellyttää verkkoyhteyttä;
kehotteet ja päättely pysyvät paikallisina. Foundry Local voi silti tuottaa vähäisiä suoritusympäristön
diagnostiikkatietoja, vaikka ei-välttämätön telemetria olisi poistettu käytöstä.

Suorita seuraavat komennot tämän esimerkin hakemistossa.

## Javan koonti ja testaus

```powershell
mvn clean verify
```

HTTP-sopimustestit käynnistävät väliaikaisen loopback-palvelimen ja testaavat varsinaista
OpenAI Java SDK:ta. Ne kattavat pyyntöjen sarjoituksen, mallien haun, mallin nimenomaisen
valinnan, monitulkintaiset tai virheelliset malliluettelot, HTTP-virheet, tyhjät vastaukset,
vain paikalliset URL-osoitteet ja komentorivivirheiden välittymisen. Ne eivät tarvitse mallia tai
verkkoyhteyttä Maven-riippuvuuksien asennuksen lisäksi. Live-testi on valinnainen.

## Käynnistä paikallinen malli

### Suositus: SDK-palvelin, jonka versio on kiinnitetty

Natiivissa Foundry Local Java SDK:ssa ei ole tukea. Pieni Node.js-apuohjelma isännöi
virallisen SDK:n REST-palvelinta; sovellus ja chat-pyyntö pysyvät Javassa.

Asenna riippuvuuksien kiinnitetyt versiot:

```powershell
npm ci
```

Jos Windows x64 ei saa NuGet-yhteyttä SDK:n natiiviasennuksen aikana, käytä mukana toimitettua
vararatkaisua. Se lataa vastaavan virallisen GitHub-suoritusaikapaketin, tarkistaa
julkaisun SHA-256-tiivisteen ja sijoittaa DLL-tiedostot natiivilaajennuksen viereen. Se ei
poista TLS-varmennusta käytöstä, vaadi järjestelmänvalvojan oikeuksia eikä muuta SDK:n lähdekoodia.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Luettele tähän koneeseen jo välimuistiin tallennetut mallit:

```powershell
npm run start:foundry -- --list
```

Salli ensimmäisellä suorituskerralla nimenomaisesti pienen CPU-mallin lataus:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Jätä seuraavilla suorituskeroilla `--download` pois, jos haluat edellyttää välimuistissa olevaa mallia:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Apuohjelma käyttää ensisijaisesti sopivaa välimuistissa olevaa mallia, hyväksyy aliaksen tai tarkan variantin tunnuksen
ja kieltäytyy käyttämästä puuttuvaa mallia, ellei `--download` anneta. Se rekisteröi vain
valitun mallin suoritusympäristön tarjoajan, jos sellainen tarvitaan. Välimuistissa olevat GPU-versiot voivat
silti edellyttää yhteensopivia suoritusympäristön tarjoajapaketteja ja ajureita.

Jos portti 5273 on varattu, anna parametrina `--port 0` käytettävissä oleva portti. Apuohjelma tulostaa valmiina ollessaan
`FOUNDRY_LOCAL_BASE_URL`, tarkan `FOUNDRY_LOCAL_MODEL` tunnuksen ja prosessin PID-tunnuksen.
Käytä tulostettua päätepistettä Javassa. Jätä tämä pääte auki Javan suorituksen ajaksi;
**Ctrl+C** pysäyttää REST-palvelimen ja vapauttaa mallin.

Välimuistin oletushakemisto on `~/.foundry/cache/models`. Aseta `FOUNDRY_LOCAL_CACHE_DIR` arvoksi
toinen olemassa oleva välimuistihakemisto. Lokit ja apuohjelman tila tallennetaan tämän esimerkin
`target/foundry-local` hakemistoon. Pysäytä apuohjelma ennen suorittamista `mvn clean`.

### Valinnainen: Foundry Local CLI

CLI:llä ja SDK:lla on erilliset julkaisut: CLI **0.10.3** sisältää SDK-version **1.2.4**;
yllä oleva apuohjelma käyttää SDK-versiota **2.0.1**. CLI:n uusimman version asentaminen ei asenna
uusinta kieli-SDK:ta. Katso [CLI:n julkaisutiedot](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Jos CLI puuttuu, asenna se Windowsissa käyttäjäkohtaisella asennuskomennolla:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Tai päivitä olemassa oleva asennus:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x korvaa vanhat `foundry service` komennot uusilla `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` edellyttää, että malli on jo ladattu. Tarkista `foundry model --help` latauskomennot
Käytä tilatulosteessa näkyvää todellista päätepistettä; muutoin CLI käyttää
automaattisesti määritettyä porttia. Älä käynnistä CLI:tä ja SDK-apuohjelmaa
samassa portissa. Kun olet valmis:

```powershell
foundry server stop
```

## Suorita Java-sovellus

Aseta toisessa päätteessä palvelimen tulostama päätepiste ja tarkka mallin tunnus:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Tai suorita paketoitu sovellus:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Javan ainoa käynnistyspiste on `com.example.Application`. Se tulostaa valitun
päätepisteen, todellisen mallin tunnuksen, kehotteen ja luodun vastauksen, ja sulkee sitten Springin
kontekstin ja HTTP-asiakkaan. Päättelyn epäonnistuminen tai vastaustekstin puuttuminen aiheuttaa
virheen ilmaisevan poistumiskoodin onnistumiselta näyttävän paikkamerkin sijaan.

### Määritys

| Ympäristömuuttuja | Oletusarvo | Kuvaus |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Loopback-HTTP-päätepiste, mukaan lukien `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Tyhjä | Tarkka mallin tunnus; muussa tapauksessa valitaan ainoa ilmoitettu malli |
| `FOUNDRY_LOCAL_PROMPT` | Yhden virkkeen kysymys paikallisista malleista | Konsoliohjelman lähettämä kehote |

Vastaavat Spring-parametrit ovat `--foundry.local.base-url=...`,
`--foundry.local.model=...`ja `--foundry.local.prompt=...`.
Vain loopback-HTTP-päätepisteet hyväksytään. Etä-/pilvipalvelun päätepisteet, upotetut
tunnistetiedot, kyselymerkkijonot ja polut, joissa ei ole `/v1` -arvoa, hylätään.

Tyhjä malliasetus toimii vain, jos `/v1/models` ilmoittaa täsmälleen yhden mallin.
Ilmoitettua mallia ei välttämättä ole ladattu. Jos ilmoitettuja malleja on useita,
aseta ladatun mallin tarkka tunnus sen sijaan, että luottaisit luettelon järjestykseen.

Pyynnöissä käytetään `temperature=0`-arvoa, 150 tokenin tulostusrajaa, 120 sekunnin aikakatkaisua ja
ei automaattisia uudelleenyrityksiä. Kenttä `max_tokens` pyynnössä on tarkoituksellinen:
Foundry Localin REST-sopimus tukee sitä, vaikka OpenAI Java on merkinnyt
kentän vanhentuneeksi uudempia pilvimalleja varten. Mallin tunniste saadaan määrityksestä tai
haulla, ei mallin omista väitteistä itsestään.

## Live-validointi

Kun paikallinen palvelin on käynnissä, suorita kaikki testit, myös valinnainen live-testi.
Vaihda päätepisteen portiksi palvelimesi tulostama portti. Lainaa pisteelliset
Maven-ominaisuudet PowerShellissä:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Live-testi kutsuu `Application.main`-toimintoa, antaa tiedon ”Ranskan pääkaupunki
on Pariisi”, kysyy kaupunkia ja varmistaa, että luotu teksti on
`Paris`. Se tarkistaa semanttisen tuloksen, ei pelkästään onnistunutta HTTP-tilakoodia.

Tämä on integrointitesti, ei tarkkuuden vertailutesti. Validoinnin aikana tämä
0.5B-malli vastasi erilliseen ”2 + 2” -kehotteeseen tuloksella `3` sekä Javan että suoran
REST-kutsun kautta. Älä luota siihen laskutoimituksissa tai faktatarkkuudessa ilman riippumatonta
varmistusta; käytä laskelmissa deterministisiä työkaluja.

## Vianmääritys

| Oire | Tarkista |
| --- | --- |
| Yhteyttä ei saatu muodostettua | Odota valmiusviestiä; käytä tulostettua porttia ja `/v1` polkua. |
| Ilmoitettu useita malleja | Aseta `FOUNDRY_LOCAL_MODEL` ladatun mallin tarkaksi tunnukseksi. |
| Malli puuttuu | Käytä `--list`-arvoa tai salli lataus nimenomaisesti parametrilla `--download`. |
| GPU-tarjoaja epäonnistuu tai jumiutuu | Käytä pientä CPU-mallia. Välimuistissa oleva GPU-malli tarvitsee silti oman tarjoajansa. |
| CLI pysyy `initializing` | Lue `foundry server logs --lines 80`; pysäytä taustapalvelu ja käytä SDK-apuohjelmaa. |
| NuGetin TLS/latausvirhe | Korjaa verkkoyhteys tai käytä yllä olevaa varmennettua Windows x64 -vararatkaisua. Älä poista TLS:ää käytöstä. |
| Portti varattu | Käytä `--port 0` ja määritä Javaan tulostettu päätepiste. |
| Ei vaihtoehtoja tai teksti on tyhjä | Sovellus epäonnistuu tarkoituksella; tarkista malli- ja suoritusympäristölokit. |

## Lähdekoodi ja viitteet

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): kertaluonteinen Spring Boot -ohjelma.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): tyypitetty mallien haku ja paikalliset chat-täydennykset.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP-sopimus-, käynnistysohjelma- ja live-testit.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): virallinen SDK:n REST-palvelin, jossa mallin valinta välimuistista ja siivous.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): varmennettu Windows x64 -vararatkaisu natiiville suoritusympäristölle.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), sekä [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): määritykset ja riippuvuudet.
- [Foundry Localin REST-integraatio](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 -julkaisu ja siirtymisohjeet](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Luku 04: Käytännön esimerkit](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->