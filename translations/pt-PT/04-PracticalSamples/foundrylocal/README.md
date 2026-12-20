# Tutorial do Foundry Local com Spring Boot

Execute um modelo de linguagem pequeno na sua própria máquina e invoque o respetivo
endpoint REST compatível com OpenAI a partir de uma aplicação de consola Java. Não é utilizada qualquer implementação no Azure, início de sessão no Azure,
chave de API na cloud nem inferência na cloud. **O GPT-5.6 Luna só está disponível no Azure; não o
configure como modelo do Foundry Local.**

## Versões e pré-requisitos

| Componente | Versão |
| --- | --- |
| Java | 21 ou posterior |
| Maven | 3.6.3 ou posterior |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (servidor REST local) | 2.0.1 |
| Node.js (servidor REST local) | 20 ou posterior |
| Foundry Local CLI (opcional, versão independente) | 0.10.3 preview |

O Spring Boot gere as versões do Spring Framework, Jackson, JUnit e dos plugins do Maven.
Este exemplo utiliza diretamente o OpenAI Java SDK, não o Spring AI. A antiga propriedade de marco do
Spring AI e o repositório não utilizados foram removidos.

O modelo inicial recomendado é o **Qwen 2.5 0.5B**, variante para CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (aproximadamente 822 MB no catálogo).
Evita a necessidade de fornecedores de execução de GPU. É possível selecionar explicitamente outros modelos pequenos suportados e em cache.
A instalação do modelo e do runtime requer acesso à rede;
os pedidos e a inferência permanecem locais. O Foundry Local pode ainda emitir diagnósticos mínimos do runtime
mesmo com a telemetria não essencial desativada.

Execute os seguintes comandos a partir do diretório deste exemplo.

## Compilar e testar Java

```powershell
mvn clean verify
```

Os testes do contrato HTTP iniciam um servidor efémero de loopback e testam o
OpenAI Java SDK real. Abrangem a serialização dos pedidos, a descoberta de modelos, a seleção explícita de modelos,
listas de modelos ambíguas ou malformadas, falhas HTTP, respostas vazias,
URLs apenas locais e a propagação de erros da linha de comandos. Não precisam de modelos nem de
acesso à rede para além da instalação das dependências do Maven. O teste em execução real é opcional.

## Iniciar o modelo local

### Recomendado: servidor SDK fixado

Não existe um SDK Java nativo do Foundry Local. O pequeno auxiliar Node.js aloja o servidor REST do SDK oficial;
a aplicação e o pedido de conversa continuam a ser Java.

Instale as dependências do runtime fixadas:

```powershell
npm ci
```

Se o Windows x64 não conseguir aceder ao NuGet durante a instalação nativa do SDK, utilize a alternativa fornecida.
Esta transfere o arquivo de runtime oficial correspondente do GitHub, verifica o
resumo SHA-256 da versão e coloca os respetivos DLLs junto do suplemento nativo. Não
desativa a validação TLS, requer privilégios elevados nem modifica o código-fonte do SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Listar os modelos já em cache nesta máquina:

```powershell
npm run start:foundry -- --list
```

Na primeira execução, permita explicitamente a transferência do pequeno modelo para CPU:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Nas execuções seguintes, omita `--download` para exigir um modelo em cache:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

O auxiliar dá preferência a um modelo em cache compatível, aceita um alias ou o ID exato de uma variante
e recusa um modelo inexistente, a menos que `--download` seja indicado. Regista apenas o fornecedor de execução do
modelo selecionado, quando necessário. As variantes de GPU em cache podem
continuar a necessitar de pacotes de fornecedores de execução e controladores compatíveis.

Se a porta 5273 estiver ocupada, indique `--port 0` uma porta disponível. Quando estiver pronto, o auxiliar apresenta
`FOUNDRY_LOCAL_BASE_URL`, o `FOUNDRY_LOCAL_MODEL` ID exato e o PID.
Utilize o endpoint apresentado em Java. Mantenha este terminal aberto enquanto executa Java;
**Ctrl+C** interrompe o servidor REST e liberta o modelo.

A cache predefinida é `~/.foundry/cache/models`. Defina `FOUNDRY_LOCAL_CACHE_DIR` para utilizar uma
cache existente diferente. Os registos e o estado do auxiliar são escritos no diretório deste exemplo.
`target/foundry-local` Interrompa o auxiliar antes de executar `mvn clean`.

### Opcional: Foundry Local CLI

A CLI e o SDK têm versões independentes: a CLI **0.10.3** inclui o SDK **1.2.4**;
o auxiliar acima utiliza o SDK **2.0.1**. A instalação da CLI mais recente não instala o
SDK de linguagem mais recente. Consulte as [notas de versão da CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

No Windows, utilize o comando de instalação por utilizador se a CLI não estiver instalada:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Ou atualize uma instalação existente:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

A CLI 0.10.x substitui os antigos `foundry service` comandos por `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` requer um modelo já transferido. Verifique `foundry model --help` para consultar os
comandos de transferência. Utilize o endpoint indicado no resultado do estado; caso contrário, a CLI
utiliza por predefinição uma porta atribuída automaticamente. Não inicie a CLI e o auxiliar do SDK
na mesma porta. Quando terminar:

```powershell
foundry server stop
```

## Executar a aplicação Java

Num segundo terminal, defina o endpoint e o ID exato do modelo apresentados pelo servidor:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Ou execute a aplicação empacotada:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

O único ponto de entrada Java é `com.example.Application`. Apresenta o
endpoint selecionado, o ID real do modelo, o pedido e a resposta gerada e, em seguida, fecha o contexto do Spring
e o cliente HTTP. Uma falha de inferência ou a ausência de texto na resposta resulta num
código de saída de erro, em vez de um resultado fictício com aspeto de sucesso.

### Configuração

| Variável de ambiente | Predefinição | Finalidade |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Endpoint HTTP de loopback, incluindo `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Vazio | ID exato do modelo; caso contrário, seleciona o único modelo anunciado |
| `FOUNDRY_LOCAL_PROMPT` | Uma pergunta, numa frase, sobre modelos locais | Pedido enviado pelo executor de consola |

Os argumentos Spring equivalentes são `--foundry.local.base-url=...`,
`--foundry.local.model=...`e `--foundry.local.prompt=...`.
Só são aceites endpoints HTTP de loopback. Os endpoints remotos/na cloud, as credenciais incorporadas,
cadeias de consulta e caminhos sem `/v1` são rejeitados.

Uma definição de modelo vazia só funciona quando `/v1/models` anuncia exatamente um modelo.
Um modelo anunciado não está necessariamente carregado. Se forem anunciados vários modelos,
defina o ID exato do modelo carregado, em vez de confiar na ordem do catálogo.

Os pedidos utilizam `temperature=0`, um limite de saída de 150 tokens, um tempo limite de 120 segundos e
não são repetidos automaticamente. O campo de `max_tokens` pedido é intencional: é
suportado pelo contrato REST do Foundry Local, embora o OpenAI Java tenha descontinuado
esse campo para modelos mais recentes da cloud. A identidade do modelo provém da configuração ou da
descoberta, não das afirmações do próprio modelo sobre si mesmo.

## Validação em execução real

Com o servidor local em execução, execute todos os testes, incluindo o teste opcional em execução real.
Substitua a porta do endpoint pelo valor apresentado pelo servidor. No PowerShell, coloque entre aspas as
propriedades Maven com pontos:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

O teste em execução real invoca `Application.main`, fornece o facto «A capital de
França é Paris», pergunta qual é a cidade e verifica se o texto efetivamente gerado é
`Paris`. Verifica um resultado semântico, não apenas um estado HTTP de sucesso.

Esta é uma verificação de integração, não uma avaliação da precisão. Durante a validação, este
modelo 0.5B respondeu a um pedido separado «2 + 2» com `3` tanto através de Java como diretamente por
REST. Não confie nele para cálculos aritméticos ou precisão factual sem verificação
independente; utilize ferramentas determinísticas para os cálculos.

## Resolução de problemas

| Sintoma | Verificação |
| --- | --- |
| Ligação recusada | Aguarde pela mensagem de pronto; utilize a porta indicada e o caminho `/v1` . |
| Vários modelos anunciados | Defina `FOUNDRY_LOCAL_MODEL` com o ID exato do modelo carregado. |
| Modelo inexistente | Utilize `--list`, ou permita explicitamente uma transferência com `--download`. |
| O fornecedor de GPU falha ou bloqueia | Utilize o pequeno modelo para CPU. Um modelo de GPU em cache continua a precisar do respetivo fornecedor. |
| A CLI continua `initializing` | Consulte `foundry server logs --lines 80`; pare o daemon e utilize o auxiliar do SDK. |
| Falha de transferência TLS/do NuGet | Resolva o acesso à rede ou utilize a alternativa verificada para Windows x64 indicada acima. Não desative o TLS. |
| Porta ocupada | Utilize `--port 0` e configure Java com o endpoint apresentado. |
| Sem opções ou texto vazio | A aplicação falha deliberadamente; examine os registos do modelo e do runtime. |

## Código-fonte e referências

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): executor Spring Boot de execução única.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): descoberta tipada e conclusões de conversação locais.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): contrato HTTP, executor e testes em execução real.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): servidor REST do SDK oficial com seleção de modelos em cache e limpeza.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): alternativa verificada para o runtime nativo do Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), e [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): configuração e dependências.
- [Integração REST do Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Notas de versão e migração do Foundry Local 2.0.1](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Capítulo 04: Exemplos práticos](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->