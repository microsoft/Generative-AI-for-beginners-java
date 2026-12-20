# Tutorial de Foundry Local con Spring Boot

Ejecute un modelo de lenguaje pequeño en su propio equipo y llame a su punto de conexión
REST compatible con OpenAI desde una aplicación de consola Java. No se utiliza ninguna implementación en Azure, inicio de sesión en Azure,
clave de API en la nube ni inferencia en la nube. **GPT-5.6 Luna solo está disponible en Azure; no
lo configure como modelo de Foundry Local.**

## Versiones y requisitos previos

| Componente | Versión |
| --- | --- |
| Java | 21 o posterior |
| Maven | 3.6.3 o posterior |
| Spring Boot | 4.1.1 |
| SDK de OpenAI para Java | 4.63.1 |
| SDK de Foundry Local (servidor REST local) | 2.0.1 |
| Node.js (servidor REST local) | 20 o posterior |
| CLI de Foundry Local (versión independiente opcional) | versión preliminar 0.10.3 |

Spring Boot administra las versiones de Spring Framework, Jackson, JUnit y los complementos de Maven.
Este ejemplo usa directamente el SDK de OpenAI para Java, no Spring AI. Se han eliminado la antigua propiedad de hito
de Spring AI, que no se usaba, y su repositorio.

El modelo inicial recomendado es **Qwen 2.5 0.5B**, variante para CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (aproximadamente 822 MB en el catálogo).
Así se evita necesitar proveedores de ejecución de GPU. Se pueden seleccionar explícitamente otros modelos pequeños compatibles y almacenados en caché.
La instalación del modelo y del entorno de ejecución requiere acceso a la red;
las solicitudes y la inferencia se mantienen locales. Foundry Local aún puede emitir diagnósticos mínimos del entorno de ejecución
aunque se desactive la telemetría no esencial.

Ejecute los siguientes comandos desde el directorio de este ejemplo.

## Compilar y probar Java

```powershell
mvn clean verify
```

Las pruebas del contrato HTTP inician un servidor efímero de bucle invertido y prueban el
SDK de OpenAI para Java real. Cubren la serialización de solicitudes, la detección de modelos, la selección explícita de modelos,
las listas de modelos ambiguas o mal formadas, los errores HTTP, las respuestas vacías,
las URL solo locales y la propagación de errores de la línea de comandos. No requieren modelos ni
acceso a la red, aparte de la instalación de dependencias de Maven. La prueba en vivo es opcional.

## Iniciar el modelo local

### Recomendado: servidor del SDK fijado a una versión

No existe un SDK nativo de Foundry Local para Java. El pequeño helper de Node.js aloja el servidor REST del SDK oficial;
la aplicación y la solicitud de chat siguen siendo Java.

Instale las dependencias del entorno de ejecución fijadas a una versión:

```powershell
npm ci
```

Si Windows x64 no puede acceder a NuGet durante la instalación nativa del SDK, use la alternativa incluida.
Descarga el archivo oficial del entorno de ejecución correspondiente desde GitHub, verifica el
resumen SHA-256 de la versión y coloca sus DLL junto al complemento nativo. No
desactiva la validación TLS, requiere elevación de privilegios ni modifica el código fuente del SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Enumere los modelos que ya están almacenados en caché en este equipo:

```powershell
npm run start:foundry -- --list
```

La primera vez, permita explícitamente la descarga del pequeño modelo para CPU:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

En las ejecuciones posteriores, omita `--download` para exigir que el modelo esté en caché:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

El helper prefiere un modelo coincidente almacenado en caché, acepta un alias o un ID de variante exacto
y rechaza los modelos que faltan, a menos que se proporcione `--download` . Solo registra el proveedor de ejecución del modelo
seleccionado cuando es necesario. Las variantes de GPU almacenadas en caché aún pueden
requerir paquetes de proveedores de ejecución y controladores compatibles.

Si el puerto 5273 está ocupado, pase `--port 0` para usar un puerto disponible. El helper imprime
`FOUNDRY_LOCAL_BASE_URL`, el `FOUNDRY_LOCAL_MODEL` ID exacto y su PID cuando está listo.
Use el punto de conexión impreso en Java. Deje este terminal abierto mientras ejecuta Java;
**Ctrl+C** detiene el servidor REST y libera el modelo.

La caché predeterminada es `~/.foundry/cache/models`. Establezca `FOUNDRY_LOCAL_CACHE_DIR` para usar una
caché existente diferente. Los registros y el estado del helper se guardan en el directorio de este ejemplo. Detenga el helper antes de ejecutar
`target/foundry-local` Detenga el helper antes de ejecutar `mvn clean`.

### Opcional: CLI de Foundry Local

La CLI y el SDK tienen versiones independientes: la CLI **0.10.3** incluye el SDK **1.2.4**;
el helper anterior usa el SDK **2.0.1**. Instalar la CLI más reciente no instala el
SDK de lenguaje más reciente. Consulte las [notas de la versión de la CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

En Windows, use el comando de instalación para el usuario actual si la CLI no está instalada:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

O actualice una instalación existente:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

La CLI 0.10.x reemplaza los comandos antiguos `foundry service` por `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` requiere un modelo ya descargado. Consulte `foundry model --help` para ver los comandos de
descarga. Use el punto de conexión real que muestra el estado; de lo contrario, la CLI
usa de forma predeterminada un puerto asignado automáticamente. No inicie la CLI y el helper del SDK
en el mismo puerto. Cuando termine:

```powershell
foundry server stop
```

## Ejecutar la aplicación Java

En un segundo terminal, establezca el punto de conexión y el ID exacto del modelo que imprime el servidor:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

O ejecute la aplicación empaquetada:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

El único punto de entrada de Java es `com.example.Application`. Imprime el punto de conexión seleccionado, el
ID real del modelo, la solicitud y la respuesta generada; después, cierra su contexto de Spring
y el cliente HTTP. Si falla la inferencia o falta el texto de la respuesta, se produce un
código de salida de error en lugar de un marcador que parece indicar éxito.

### Configuración

| Variable de entorno | Valor predeterminado | Finalidad |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Punto de conexión HTTP de bucle invertido, incluido `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Vacío | ID exacto del modelo; de lo contrario, selecciona el único modelo anunciado |
| `FOUNDRY_LOCAL_PROMPT` | Una pregunta de una frase sobre modelos locales | Solicitud enviada por el ejecutor de consola |

Los argumentos equivalentes de Spring son `--foundry.local.base-url=...`,
`--foundry.local.model=...`y `--foundry.local.prompt=...`.
Solo se aceptan puntos de conexión HTTP de bucle invertido. Se rechazan los puntos de conexión/en la nube remotos, las credenciales
integradas, las cadenas de consulta y las rutas sin `/v1` .

Un ajuste de modelo vacío solo funciona si `/v1/models` anuncia exactamente un modelo.
Que un modelo esté anunciado no significa necesariamente que esté cargado. Si se anuncian varios modelos,
establezca el ID exacto del modelo cargado en vez de confiar en el orden del catálogo.

Las solicitudes usan `temperature=0`, un límite de 150 tokens de salida, un tiempo de espera de 120 segundos y
no se reintentan automáticamente. El campo `max_tokens` de la solicitud es intencional:
es compatible con el contrato REST de Foundry Local, aunque el SDK de OpenAI para Java lo marca como obsoleto
para los modelos en la nube más recientes. La identidad del modelo procede de la configuración o
la detección, no de lo que el modelo afirme sobre sí mismo.

## Validación en vivo

Con el servidor local en ejecución, ejecute todas las pruebas, incluida la prueba en vivo opcional.
Reemplace el puerto del punto de conexión por el valor que imprime el servidor. En PowerShell, ponga entre comillas
las propiedades de Maven con puntos:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

La prueba en vivo invoca `Application.main`, proporciona el dato «La capital de
Francia es París», pregunta cuál es la ciudad y comprueba que el texto generado realmente sea
`Paris`. Comprueba un resultado semántico, no solo un estado HTTP satisfactorio.

Esto es una comprobación de integración, no una prueba de precisión. Durante la validación, este
modelo 0.5B respondió a otra solicitud, «2 + 2», con `3` tanto mediante Java como mediante
REST directo. No confíe en su precisión aritmética o factual sin verificación independiente; use herramientas deterministas para los cálculos.
; use herramientas deterministas para los cálculos.

## Solución de problemas

| Síntoma | Comprobación |
| --- | --- |
| Conexión rechazada | Espere el mensaje de disponibilidad; use el puerto y la ruta `/v1` impresos. |
| Se anunciaron varios modelos | Establezca `FOUNDRY_LOCAL_MODEL` con el ID exacto del modelo cargado. |
| Falta el modelo | Use `--list`, o permita explícitamente una descarga con `--download`. |
| El proveedor de GPU falla o se bloquea | Use el pequeño modelo para CPU. Un modelo de GPU almacenado en caché sigue necesitando su proveedor. |
| La CLI sigue `initializing` | Lea `foundry server logs --lines 80`; detenga el daemon y use el helper del SDK. |
| Error TLS de NuGet/al descargar | Solucione el acceso a la red o use la alternativa verificada para Windows x64 anterior. No desactive TLS. |
| Puerto ocupado | Use `--port 0` y configure Java con el punto de conexión impreso. |
| No hay opciones o el texto está vacío | La aplicación falla deliberadamente; inspeccione los registros del modelo y del entorno de ejecución. |

## Código fuente y referencias

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): ejecutor de Spring Boot de una sola ejecución.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): detección tipada y completado de chat local.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): contrato HTTP, ejecutor y pruebas en vivo.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): servidor REST del SDK oficial con selección de modelos en caché y limpieza.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): alternativa verificada del entorno de ejecución nativo para Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), y [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): configuración y dependencias.
- [Integración REST de Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Versión 2.0.1 de Foundry Local y notas de migración](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Capítulo 04: Ejemplos prácticos](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Descargo de responsabilidad**:
Este documento ha sido traducido utilizando el servicio de traducción automática [Co-op Translator](https://github.com/Azure/co-op-translator). Aunque nos esforzamos por la precisión, tenga en cuenta que las traducciones automatizadas pueden contener errores o inexactitudes. El documento original en su idioma nativo debe considerarse la fuente autorizada. Para información crítica, se recomienda una traducción profesional humana. No somos responsables de cualquier malentendido o interpretación errónea que surja del uso de esta traducción.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->