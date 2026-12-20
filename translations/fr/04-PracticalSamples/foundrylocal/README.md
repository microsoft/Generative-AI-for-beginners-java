# Tutoriel Spring Boot Foundry Local

Exécutez un petit modèle de langage sur votre propre machine et appelez son point de terminaison
REST compatible avec OpenAI depuis une application console Java. Aucun déploiement Azure, aucune connexion à Azure,
aucune clé API cloud ni aucune inférence dans le cloud ne sont utilisés. **GPT-5.6 Luna est réservé à Azure ; ne le
configurez pas comme modèle Foundry Local.**

## Versions et prérequis

| Composant | Version |
| --- | --- |
| Java | 21 ou ultérieure |
| Maven | 3.6.3 ou ultérieure |
| Spring Boot | 4.1.1 |
| SDK Java OpenAI | 4.63.1 |
| SDK Foundry Local (serveur REST local) | 2.0.1 |
| Node.js (serveur REST local) | 20 ou ultérieure |
| CLI Foundry Local (version facultative distincte) | version préliminaire 0.10.3 |

Spring Boot gère les versions de Spring Framework, Jackson, JUnit et des plugins Maven.
Cet exemple utilise directement le SDK Java OpenAI, et non Spring AI. L'ancienne propriété
de jalon et le dépôt inutilisés de Spring AI ont été supprimés.

Le modèle de démarrage recommandé est **Qwen 2.5 0.5B**, variante CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (environ 822 Mo dans le catalogue).
Il évite d'avoir à utiliser des fournisseurs d'exécution GPU. D'autres petits modèles pris en charge et mis en cache
peuvent être sélectionnés explicitement. L'installation du modèle et de l'environnement d'exécution nécessite un accès réseau ;
les invites et l'inférence restent locales. Foundry Local peut tout de même émettre un minimum de diagnostics
d'exécution, même lorsque la télémétrie non essentielle est désactivée.

Exécutez les commandes suivantes depuis le répertoire de cet exemple.

## Compiler et tester Java

```powershell
mvn clean verify
```

Les tests du contrat HTTP démarrent un serveur de bouclage éphémère et utilisent le véritable
SDK Java OpenAI. Ils couvrent la sérialisation des requêtes, la découverte des modèles, la sélection explicite d'un modèle,
les listes de modèles ambiguës ou mal formées, les erreurs HTTP, les réponses vides,
les URL locales uniquement et la propagation des échecs de la ligne de commande. Ils ne nécessitent aucun modèle ni
accès réseau, hormis l'installation des dépendances Maven. Le test en direct est facultatif.

## Démarrer le modèle local

### Recommandé : serveur SDK épinglé

Il n'existe pas de SDK Java natif pour Foundry Local. Le petit auxiliaire Node.js héberge le
serveur REST du SDK officiel ; l'application et la requête de discussion restent en Java.

Installez les dépendances d'exécution épinglées :

```powershell
npm ci
```

Si Windows x64 ne peut pas accéder à NuGet pendant l'installation native du SDK, utilisez la solution de repli fournie.
Elle télécharge l'archive d'exécution officielle correspondante depuis GitHub, vérifie la
somme de contrôle SHA-256 de la version et place ses DLL à côté de l'extension native. Elle ne
désactive pas la validation TLS, ne nécessite pas de privilèges élevés et ne modifie pas le code source du SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Répertoriez les modèles déjà mis en cache sur cette machine :

```powershell
npm run start:foundry -- --list
```

Lors de la première exécution, autorisez explicitement le téléchargement du petit modèle CPU :

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Lors des exécutions suivantes, omettez `--download` pour exiger un modèle en cache :

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

L'auxiliaire privilégie un modèle correspondant déjà en cache, accepte un alias ou un ID de variante exact,
et refuse un modèle manquant, sauf si `--download` est fourni. Il enregistre uniquement le fournisseur d'exécution du
modèle sélectionné si nécessaire. Les variantes GPU en cache peuvent
néanmoins nécessiter des packages de fournisseurs d'exécution et des pilotes compatibles.

Si le port 5273 est occupé, indiquez `--port 0` pour utiliser un port disponible. Une fois prêt, l'auxiliaire affiche
`FOUNDRY_LOCAL_BASE_URL`, l'ID `FOUNDRY_LOCAL_MODEL` exact et son PID.
Utilisez le point de terminaison affiché dans Java. Laissez ce terminal ouvert pendant l'exécution de Java ;
**Ctrl+C** arrête le serveur REST et libère le modèle.

Le cache par défaut se trouve dans `~/.foundry/cache/models`. Définissez `FOUNDRY_LOCAL_CACHE_DIR` pour utiliser un
autre cache existant. Les journaux et l'état de l'auxiliaire sont enregistrés dans le répertoire de cet exemple. Arrêtez l'auxiliaire avant d'exécuter
`target/foundry-local` l'application. `mvn clean`.

### Facultatif : CLI Foundry Local

La CLI et le SDK ont des versions indépendantes : la CLI **0.10.3** intègre le SDK **1.2.4**;
l'auxiliaire ci-dessus utilise le SDK **2.0.1**. L'installation de la dernière CLI n'installe pas la dernière version du
SDK de langage. Consultez les [notes de version de la CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Sous Windows, utilisez la commande d'installation par utilisateur si la CLI est absente :

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Ou mettez à niveau une installation existante :

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

La CLI 0.10.x remplace les anciennes `foundry service` commandes par `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` nécessite un modèle déjà téléchargé. Consultez `foundry model --help` les commandes de
téléchargement. Utilisez le point de terminaison réel indiqué dans l'état ; sinon, la CLI
utilise par défaut un port attribué automatiquement. Ne démarrez pas la CLI et l'auxiliaire SDK
sur le même port. Une fois terminé :

```powershell
foundry server stop
```

## Exécuter l'application Java

Dans un deuxième terminal, définissez le point de terminaison et l'ID de modèle exact affichés par votre serveur :

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Ou exécutez l'application empaquetée :

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Le point d'entrée Java unique est `com.example.Application`. Il affiche le point de terminaison sélectionné, l'ID réel du modèle, l'invite et la réponse générée, puis ferme son contexte Spring
et son client HTTP. Un échec de l'inférence ou l'absence de texte dans la réponse entraîne un
code de sortie d'échec plutôt qu'un substitut ressemblant à une réussite.
Configuration

### Configuration

| Variable d'environnement | Valeur par défaut | Fonction |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Point de terminaison HTTP en boucle locale, y compris `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Vide | ID de modèle exact ; sinon, sélection du seul modèle annoncé |
| `FOUNDRY_LOCAL_PROMPT` | Question d'une phrase sur les modèles locaux | Invite envoyée par l'exécuteur de la console |

Les arguments Spring équivalents sont `--foundry.local.base-url=...`,
`--foundry.local.model=...`, et `--foundry.local.prompt=...`.
Seuls les points de terminaison HTTP en boucle locale sont acceptés. Les points de terminaison cloud/distants, les identifiants intégrés, les chaînes de requête et les chemins sans
sont refusés. `/v1` sont refusés.

Un paramètre de modèle vide ne fonctionne que si `/v1/models` annonce exactement un modèle.
Un modèle annoncé n'est pas nécessairement chargé. Si plusieurs modèles sont annoncés,
définissez l'ID exact du modèle chargé au lieu de vous fier à l'ordre du catalogue.

Les requêtes utilisent `temperature=0`, une limite de sortie de 150 jetons, un délai d'expiration de 120 secondes et
aucune nouvelle tentative automatique. Le champ de requête `max_tokens` est intentionnel : il est
pris en charge par le contrat REST de Foundry Local, bien que le SDK Java OpenAI déconseille
ce champ pour les modèles cloud plus récents. L'identité du modèle provient de la configuration ou de la
découverte, et non des affirmations du modèle à son propre sujet.

## Validation en direct

Avec le serveur local en cours d'exécution, lancez tous les tests, y compris le test en direct facultatif.
Remplacez le port du point de terminaison par la valeur affichée par votre serveur. Mettez entre guillemets les propriétés Maven avec points
dans PowerShell :

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Le test en direct appelle `Application.main`, fournit le fait « La capitale de
la France est Paris », demande la ville et vérifie que le texte réellement généré est
`Paris`. Il vérifie un résultat sémantique, et pas seulement la réussite du statut HTTP.

Il s'agit d'un test d'intégration, et non d'une évaluation de précision. Lors de la validation, ce
modèle 0.5B a répondu à une autre question « 2 + 2 » par `3` via Java comme via l'API
REST directe. Ne vous y fiez pas pour les calculs ou l'exactitude factuelle sans vérification indépendante ; utilisez des outils déterministes pour les calculs.
et pour les calculs.

## Dépannage

| Problème | Vérification |
| --- | --- |
| Connexion refusée | Attendez le message indiquant que le serveur est prêt ; utilisez le port et le chemin affichés `/v1` . |
| Plusieurs modèles annoncés | Définissez `FOUNDRY_LOCAL_MODEL` sur l'ID exact du modèle chargé. |
| Modèle manquant | Utilisez `--list`, ou autorisez explicitement un téléchargement avec `--download`. |
| Le fournisseur GPU échoue ou se bloque | Utilisez le petit modèle CPU. Un modèle GPU en cache nécessite toujours son fournisseur. |
| La CLI reste `initializing` | Lisez `foundry server logs --lines 80`; arrêtez le démon et utilisez l'auxiliaire SDK. |
| TLS NuGet/échec du téléchargement | Rétablissez l'accès réseau ou utilisez la solution de repli Windows x64 vérifiée ci-dessus. Ne désactivez pas TLS. |
| Port occupé | Utilisez `--port 0` et configurez Java avec le point de terminaison affiché. |
| Aucun choix ou texte vide | L'application échoue délibérément ; examinez les journaux du modèle et de l'environnement d'exécution. |

## Sources et références

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): exécuteur Spring Boot à exécution unique.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): découverte typée et complétions de discussion locales.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): contrat HTTP, exécuteur et tests en direct.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): serveur REST du SDK officiel avec sélection des modèles en cache et nettoyage.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): solution de repli vérifiée pour l'environnement d'exécution natif Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), et [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): configuration et dépendances.
- [Intégration REST Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Notes de version et de migration Foundry Local 2.0.1](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Chapitre 04 : Exemples pratiques](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->