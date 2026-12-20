# آموزش Spring Boot برای Foundry Local

یک مدل زبانی کوچک را روی رایانهٔ خود اجرا کنید و از طریق نقطهٔ پایانی
REST سازگار با OpenAI آن، از یک برنامهٔ کنسولی Java استفاده کنید. نیازی به استقرار در Azure، ورود به Azure،
کلید API ابری یا استنتاج ابری نیست. **GPT-5.6 Luna فقط در Azure در دسترس است؛ آن را
به‌عنوان مدل Foundry Local پیکربندی نکنید.**

## نسخه‌ها و پیش‌نیازها

| مؤلفه | نسخه |
| --- | --- |
| Java | 21 یا بالاتر |
| Maven | 3.6.3 یا بالاتر |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (سرور REST محلی) | 2.0.1 |
| Node.js (سرور REST محلی) | 20 یا بالاتر |
| Foundry Local CLI (انتشار جداگانه و اختیاری) | نسخهٔ پیش‌نمایش 0.10.3 |

Spring Boot نسخه‌های Spring Framework، Jackson، JUnit و افزونه‌های Maven را مدیریت می‌کند.
این مثال مستقیماً از OpenAI Java SDK استفاده می‌کند، نه Spring AI. ویژگی و مخزنِ
قدیمی و بلااستفادهٔ نسخهٔ آزمایشی Spring AI حذف شده‌اند.

مدل آغازین پیشنهادی **Qwen 2.5 0.5B**, گونهٔ CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (تقریباً 822 MB در فهرست مدل‌ها).
با این مدل نیازی به فراهم‌کننده‌های اجرای GPU نیست. می‌توان مدل‌های کوچکِ پشتیبانی‌شده و ذخیره‌شدهٔ دیگری
را نیز به‌صراحت انتخاب کرد. نصب مدل و زمان اجرا به دسترسی شبکه نیاز دارد؛
درخواست‌ها و استنتاج به‌صورت محلی انجام می‌شوند. حتی با غیرفعال بودن تله‌متری غیرضروری، ممکن است Foundry Local
همچنان حداقل اطلاعات تشخیصی زمان اجرا را ثبت کند.

دستورهای زیر را از پوشهٔ این نمونه اجرا کنید.

## ساخت و آزمون Java

```powershell
mvn clean verify
```

آزمون‌های قرارداد HTTP یک سرور موقت حلقه‌بازگشت راه‌اندازی می‌کنند و OpenAI Java SDK واقعی را
آزمایش می‌کنند. این آزمون‌ها سریال‌سازی درخواست، شناسایی مدل، انتخاب صریح مدل،
فهرست مدل‌های مبهم یا نامعتبر، خطاهای HTTP، پاسخ‌های خالی، نشانی‌های اینترنتی فقط محلی
و انتقال خطاهای خط فرمان را پوشش می‌دهند. به مدل یا دسترسی شبکه‌ای فراتر از نصب وابستگی‌های Maven
نیازی ندارند. آزمون زنده به‌صورت اختیاری اجرا می‌شود.

## راه‌اندازی مدل محلی

### پیشنهادی: سرور SDK با نسخهٔ ثابت

SDK بومی Java برای Foundry Local وجود ندارد. راهنمای کوچک Node.js سرور
REST رسمی SDK را میزبانی می‌کند؛ برنامه و درخواست چت همچنان با Java هستند.

وابستگی‌های زمان اجرای نسخهٔ ثابت را نصب کنید:

```powershell
npm ci
```

اگر Windows x64 هنگام نصب بومی SDK نتواند به NuGet دسترسی پیدا کند، از راهکار جایگزینِ ارائه‌شده
استفاده کنید. این راهکار بایگانی رسمی زمان اجرای منطبق را از GitHub بارگیری می‌کند، چکیدهٔ SHA-256 انتشار را
بررسی می‌کند و فایل‌های DLL آن را کنار افزونهٔ بومی قرار می‌دهد. اعتبارسنجی TLS را
غیرفعال نمی‌کند، به دسترسی سطح مدیر نیاز ندارد و کد منبع SDK را تغییر نمی‌دهد.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

مدل‌های ازپیش‌ذخیره‌شده در این رایانه را فهرست کنید:

```powershell
npm run start:foundry -- --list
```

در نخستین اجرا، بارگیری مدل کوچک CPU را صریحاً مجاز کنید:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

در اجراهای بعدی، `--download` را حذف کنید تا فقط مدل ذخیره‌شدهٔ محلی پذیرفته شود:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

راهنما مدل ذخیره‌شدهٔ منطبق را در اولویت قرار می‌دهد، نام مستعار یا شناسهٔ دقیق گونه را می‌پذیرد،
و اگر `--download` ارائه نشده باشد، در صورت نبود مدل از ادامه کار خودداری می‌کند. فقط فراهم‌کنندهٔ اجرای
مدل انتخاب‌شده را، در صورت نیاز، ثبت می‌کند. گونه‌های GPU ذخیره‌شده همچنان ممکن است به بسته‌های سازگارِ
فراهم‌کنندهٔ اجرا و درایورها نیاز داشته باشند.

اگر درگاه 5273 اشغال است، `--port 0` را برای انتخاب درگاهی آزاد وارد کنید. راهنما پس از آماده‌شدن،
`FOUNDRY_LOCAL_BASE_URL`، شناسهٔ دقیق `FOUNDRY_LOCAL_MODEL` و PID آن را چاپ می‌کند.
از نقطهٔ پایانی چاپ‌شده در Java استفاده کنید. هنگام اجرای Java این پنجرهٔ ترمینال را باز نگه دارید؛
**Ctrl+C** سرور REST را متوقف می‌کند و مدل را آزاد می‌کند.

حافظهٔ نهان پیش‌فرض `~/.foundry/cache/models`است. برای استفاده از `FOUNDRY_LOCAL_CACHE_DIR` یک
حافظهٔ نهان موجود دیگر، آن را تنظیم کنید. گزارش‌ها و وضعیت راهنما در پوشهٔ این نمونه ذخیره می‌شوند.
`target/foundry-local` پیش از اجرای `mvn clean`.

### اختیاری: Foundry Local CLI

CLI و SDK نسخه‌های انتشار مستقلی دارند: CLI **0.10.3** از SDK نسخهٔ **1.2.4**;
استفاده می‌کند؛ راهنمای بالا از SDK نسخهٔ **2.0.1**. نصب جدیدترین CLI به‌معنای نصب جدیدترین SDK زبان نیست. به
یادداشت‌های انتشار CLI [مراجعه کنید](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

در Windows، اگر CLI نصب نیست، از فرمان نصب برای کاربر جاری استفاده کنید:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

یا نصب موجود را ارتقا دهید:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI نسخهٔ 0.10.x فرمان‌های قدیمی را با `foundry service` جایگزین می‌کند `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` به مدلی نیاز دارد که از قبل بارگیری شده باشد. برای مشاهدهٔ `foundry model --help` فرمان‌های
بارگیری، خروجی وضعیت را بررسی کنید. از نقطهٔ پایانی واقعیِ نمایش‌داده‌شده در خروجی وضعیت استفاده کنید؛ CLI در غیر این صورت
به‌طور پیش‌فرض درگاهی را به‌صورت خودکار اختصاص می‌دهد. CLI و راهنمای SDK را روی یک درگاه اجرا نکنید.
پس از پایان کار:

```powershell
foundry server stop
```

## اجرای برنامهٔ Java

در پنجرهٔ ترمینال دومی، نقطهٔ پایانی و شناسهٔ دقیق مدلی را که سرور چاپ کرده است تنظیم کنید:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

یا برنامهٔ بسته‌بندی‌شده را اجرا کنید:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

تنها نقطهٔ ورود Java عبارت است از `com.example.Application`. این برنامه نقطهٔ پایانی انتخاب‌شده، شناسهٔ واقعی مدل، درخواست و پاسخ تولیدشده را چاپ می‌کند و سپس زمینهٔ Spring
و کارخواه HTTP خود را می‌بندد. در صورت شکست استنتاج یا نبود متن پاسخ، به‌جای یک مقدار جایگزینِ ظاهراً موفق،
با وضعیت خطا خارج می‌شود.
استفاده می‌کند.

### پیکربندی

| متغیر محیطی | پیش‌فرض | کاربرد |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | نقطهٔ پایانی HTTP حلقه‌بازگشت، از جمله `/v1` |
| `FOUNDRY_LOCAL_MODEL` | خالی | شناسهٔ دقیق مدل؛ در غیر این صورت، تنها مدل اعلام‌شده انتخاب می‌شود |
| `FOUNDRY_LOCAL_PROMPT` | پرسشی یک‌جمله‌ای دربارهٔ مدل‌های محلی | درخواستی که اجراکنندهٔ کنسول می‌فرستد |

آرگومان‌های معادل Spring عبارت‌اند از `--foundry.local.base-url=...`,
`--foundry.local.model=...`، و `--foundry.local.prompt=...`.
فقط نقطه‌های پایانی HTTP حلقه‌بازگشت پذیرفته می‌شوند. نقطه‌های پایانی ابریِ/راه‌دور،
اعتبارنامه‌های تعبیه‌شده، رشته‌های پرس‌وجو و مسیرهای بدون `/v1` رد می‌شوند.

تنظیم خالی مدل فقط زمانی پذیرفته می‌شود که `/v1/models` دقیقاً یک مدل را اعلام کند.
اعلام‌شدن یک مدل به‌معنای بارگذاری‌شدن آن نیست. اگر چند مدل اعلام شده‌اند،
به‌جای اتکا به ترتیب فهرست، شناسهٔ دقیق مدل بارگذاری‌شده را تنظیم کنید.

درخواست‌ها از `temperature=0`، محدودیت خروجی 150 توکنی، مهلت زمانی 120 ثانیه‌ای و
بدون تلاش مجدد خودکار استفاده می‌کنند. فیلد درخواست `max_tokens` عمداً استفاده شده است: این فیلد
در قرارداد REST مربوط به Foundry Local پشتیبانی می‌شود، هرچند OpenAI Java استفاده از
آن را برای مدل‌های ابری جدیدتر منسوخ کرده است. هویت مدل از پیکربندی یا
شناسایی به دست می‌آید، نه از ادعاهای خود مدل دربارهٔ هویتش.

## اعتبارسنجی زنده

درحالی‌که سرور محلی در حال اجراست، همهٔ آزمون‌ها، ازجمله آزمون زندهٔ اختیاری را اجرا کنید.
درگاه نقطهٔ پایانی را با مقداری که سرور چاپ کرده است جایگزین کنید. در PowerShell، ویژگی‌های نقطه‌دار
Maven را داخل گیومه بگذارید:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

آزمون زنده، `Application.main`را اجرا می‌کند، این واقعیت را ارائه می‌دهد که «پایتخت
فرانسه پاریس است»، نام شهر را می‌پرسد و بررسی می‌کند که متن تولیدشدهٔ واقعی
`Paris`باشد. این آزمون نتیجه‌ای معنایی را می‌سنجد، نه صرفاً موفقیت وضعیت HTTP را.

این یک بررسی یکپارچه‌سازی است، نه معیار سنجش دقت. هنگام اعتبارسنجی، این
مدل 0.5B به پرسشی جداگانه دربارهٔ «2 + 2» پاسخ `3` را هم از طریق Java و هم از طریق
REST داد. بدون اعتبارسنجی مستقل، به آن برای محاسبات یا دقت واقعیت‌ها اتکا نکنید؛
برای محاسبات از ابزارهای قطعی استفاده کنید.

## عیب‌یابی

| نشانه | بررسی |
| --- | --- |
| اتصال رد شد | منتظر پیام آماده‌بودن بمانید؛ از درگاه چاپ‌شده و مسیر `/v1` استفاده کنید. |
| چند مدل اعلام شده‌اند | را برای تنظیم `FOUNDRY_LOCAL_MODEL` روی شناسهٔ دقیق مدل بارگذاری‌شده وارد کنید. |
| مدل پیدا نشد | از `--list`استفاده کنید، یا با `--download`. |
| فراهم‌کنندهٔ GPU از کار می‌افتد یا متوقف می‌ماند | از مدل کوچک CPU استفاده کنید. مدل GPU ذخیره‌شده نیز همچنان به فراهم‌کنندهٔ خودش نیاز دارد. |
| CLI همچنان در حال اجراست `initializing` | را بخوانید `foundry server logs --lines 80`؛ سرویس پس‌زمینه را متوقف کنید و از راهنمای SDK استفاده کنید. |
| TLS مربوط به NuGet/بارگیری ناموفق بود | دسترسی شبکه را برطرف کنید یا از راهکار جایگزینِ تأییدشدهٔ Windows x64 در بالا استفاده کنید. TLS را غیرفعال نکنید. |
| درگاه اشغال است | از `--port 0` استفاده کنید و Java را با نقطهٔ پایانی چاپ‌شده پیکربندی کنید. |
| گزینه‌ای وجود ندارد یا متن خالی است | برنامه عمداً با خطا خارج می‌شود؛ گزارش‌های مدل و زمان اجرا را بررسی کنید. |

## منبع و مراجع

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): اجراکنندهٔ یک‌بارهٔ Spring Boot.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): شناسایی نوع‌دار و تکمیل چت محلی.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): آزمون‌های قرارداد HTTP، اجراکننده و زنده.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): سرور REST رسمی SDK با انتخاب مدل ذخیره‌شده و پاک‌سازی.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): راهکار جایگزین زمان اجرای بومی Windows x64 که تأیید شده است.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)، و [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): پیکربندی و وابستگی‌ها.
- [یکپارچه‌سازی REST مربوط به Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [یادداشت‌های انتشار و مهاجرت Foundry Local 2.0.1](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [فصل 04: نمونه‌های کاربردی](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**سلب مسئولیت**:
این سند با استفاده از سرویس ترجمه هوش مصنوعی [Co-op Translator](https://github.com/Azure/co-op-translator) ترجمه شده است. در حالی که ما در تلاش برای دقت هستیم، لطفاً توجه داشته باشید که ترجمه‌های خودکار ممکن است شامل خطاها یا نادرستی‌هایی باشند. سند اصلی به زبان مادری خود باید به عنوان منبع معتبر در نظر گرفته شود. برای اطلاعات حیاتی، ترجمه حرفه‌ای انسانی توصیه می‌شود. ما در قبال هرگونه سوء تفاهم یا برداشت نادرست ناشی از استفاده از این ترجمه مسئولیتی نداریم.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->