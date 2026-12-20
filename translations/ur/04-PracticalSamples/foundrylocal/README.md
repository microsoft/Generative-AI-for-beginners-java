# Foundry Local Spring Boot ٹیوٹوریل

ایک چھوٹا زبان ماڈل اپنی مشین پر چلائیں اور اس کے OpenAI-compatible
REST endpoint کو Java کنسول ایپلیکیشن سے کال کریں۔ Azure پر تعیناتی، Azure میں سائن اِن،
کلاؤڈ API key یا کلاؤڈ inference استعمال نہیں ہوتا۔ **GPT-5.6 Luna صرف Azure پر دستیاب ہے؛ اسے
Foundry Local ماڈل کے طور پر کنفیگر نہ کریں.**

## ورژنز اور پیشگی تقاضے

| جزو | ورژن |
| --- | --- |
| Java | 21 یا اس کے بعد کا ورژن |
| Maven | 3.6.3 یا اس کے بعد کا ورژن |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (مقامی REST سرور) | 2.0.1 |
| Node.js (مقامی REST سرور) | 20 یا اس کے بعد کا ورژن |
| Foundry Local CLI (اختیاری، الگ ریلیز) | 0.10.3 پیش نظارہ |

Spring Boot، Spring Framework، Jackson، JUnit اور Maven پلگ اِن کے ورژنز کا انتظام کرتا ہے۔
یہ مثال Spring AI کے بجائے براہِ راست OpenAI Java SDK استعمال کرتی ہے۔ پرانی، غیر استعمال شدہ
Spring AI milestone پراپرٹی اور repository ہٹا دی گئی ہیں۔

تجویز کردہ ابتدائی ماڈل **Qwen 2.5 0.5B**, CPU ورژن
`qwen2.5-0.5b-instruct-generic-cpu:4` (کیٹلاگ میں تقریباً 822 MB).
اس کے لیے GPU execution providers درکار نہیں۔ دیگر معاون، کیش شدہ چھوٹے ماڈلز
واضح طور پر منتخب کیے جا سکتے ہیں۔ ماڈل اور رن ٹائم کی تنصیب کے لیے نیٹ ورک درکار ہے؛
prompts اور inference مقامی طور پر ہی رہتے ہیں۔ غیر ضروری ٹیلی میٹری بند ہونے کے باوجود Foundry Local
کم سے کم رن ٹائم تشخیصی معلومات بھیج سکتا ہے۔

اس نمونے کی ڈائریکٹری سے درج ذیل کمانڈز چلائیں۔

## Java بنائیں اور ٹیسٹ کریں

```powershell
mvn clean verify
```

HTTP کنٹریکٹ ٹیسٹ ایک عارضی loopback سرور شروع کرتے ہیں اور اصل
OpenAI Java SDK کو آزماتے ہیں۔ ان میں درخواست کی serialization، ماڈل کی دریافت، واضح ماڈل
انتخاب، مبہم یا خراب ماڈل فہرستیں، HTTP کی ناکامیاں، خالی جوابات،
صرف مقامی URLs اور کمانڈ لائن کی ناکامیوں کا پھیلاؤ شامل ہیں۔ انہیں کسی ماڈل یا
Maven کے انحصار نصب کرنے کے علاوہ نیٹ ورک تک رسائی درکار نہیں۔ لائیو ٹیسٹ اختیاری ہے۔

## مقامی ماڈل شروع کریں

### تجویز کردہ: متعین ورژن والا SDK سرور

کوئی مقامی Foundry Local Java SDK موجود نہیں۔ چھوٹا Node.js helper
سرکاری SDK کا REST سرور چلاتا ہے؛ ایپلیکیشن اور chat درخواست Java ہی میں رہتی ہے۔

متعین ورژن والے رن ٹائم انحصارات نصب کریں:

```powershell
npm ci
```

اگر Windows x64، SDK کی مقامی تنصیب کے دوران NuGet تک رسائی حاصل نہ کر سکے تو فراہم کردہ
متبادل طریقہ استعمال کریں۔ یہ مطابقت رکھنے والا سرکاری GitHub رن ٹائم آرکائیو ڈاؤن لوڈ کرتا ہے،
ریلیز کے SHA-256 digest کی تصدیق کرتا ہے اور اس کی DLL فائلیں مقامی addon کے ساتھ رکھتا ہے۔ یہ
TLS کی توثیق بند نہیں کرتا، ایڈمنسٹریٹر کے اختیارات نہیں مانگتا اور SDK کے سورس میں ترمیم نہیں کرتا۔

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

اس مشین پر پہلے سے کیش شدہ ماڈلز کی فہرست دیکھیں:

```powershell
npm run start:foundry -- --list
```

پہلی بار چلانے پر چھوٹے CPU ماڈل کے ڈاؤن لوڈ کی واضح اجازت دیں:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

بعد کے اجرا میں `--download` حذف کریں تاکہ صرف کیش شدہ ماڈل درکار ہو:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

helper پہلے مطابقت رکھنے والے کیش شدہ ماڈل کو ترجیح دیتا ہے، عرف یا عین variant ID قبول کرتا ہے،
اور ماڈل موجود نہ ہو تو انکار کر دیتا ہے، الا یہ کہ `--download` دیا گیا ہو۔ یہ صرف
منتخب ماڈل کا execution provider رجسٹر کرتا ہے، جب اس کی ضرورت ہو۔ کیش شدہ GPU variants کے لیے
اب بھی مطابقت رکھنے والے execution-provider پیکیجز اور ڈرائیور درکار ہو سکتے ہیں۔

اگر پورٹ 5273 مصروف ہو تو دستیاب پورٹ کے لیے `--port 0` استعمال کریں۔ تیار ہونے پر helper
`FOUNDRY_LOCAL_BASE_URL`، عین `FOUNDRY_LOCAL_MODEL` ID اور اس کا PID دکھاتا ہے۔
Java میں دکھایا گیا endpoint استعمال کریں۔ Java چلاتے وقت یہ ٹرمینل کھلا رکھیں؛
**Ctrl+C** REST سرور کو روکتا اور ماڈل کو میموری سے آزاد کرتا ہے۔

پہلے سے طے شدہ cache ہے `~/.foundry/cache/models`۔ ایک `FOUNDRY_LOCAL_CACHE_DIR` مختلف موجودہ cache کے لیے
استعمال کریں۔ لاگز اور helper کی حالت اس نمونے کی ڈائریکٹری میں لکھی جاتی ہے۔
`target/foundry-local` چلانے سے پہلے helper روک دیں `mvn clean`.

### اختیاری: Foundry Local CLI

CLI اور SDK کی ریلیز الگ الگ ہیں: CLI **0.10.3** SDK کو شامل کرتا ہے **1.2.4**;
اوپر والا helper SDK **2.0.1**. تازہ ترین CLI نصب کرنے سے
تازہ ترین language SDK نصب نہیں ہوتا۔ دیکھیں [CLI کی ریلیز نوٹس](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Windows پر، اگر CLI موجود نہ ہو تو فی صارف تنصیب کی کمانڈ استعمال کریں:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

یا موجودہ تنصیب کو اپ گریڈ کریں:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x پرانے `foundry service` کمانڈز کی جگہ نئے کمانڈز لاتا ہے `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` کے لیے ماڈل پہلے سے ڈاؤن لوڈ ہونا ضروری ہے۔ دیکھیں `foundry model --help` ڈاؤن لوڈ کمانڈز کے لیے
اصل endpoint کے لیے status کا آؤٹ پٹ دیکھیں؛ ورنہ CLI خودکار طور پر مختص کردہ پورٹ
استعمال کرتا ہے۔ CLI اور SDK helper کو ایک ہی پورٹ پر شروع نہ کریں۔ کام مکمل ہونے پر:
اسے روک دیں:

```powershell
foundry server stop
```

## Java ایپلیکیشن چلائیں

دوسرے ٹرمینل میں اپنے سرور کا دکھایا ہوا endpoint اور عین ماڈل ID سیٹ کریں:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

یا پیکیج شدہ ایپلیکیشن چلائیں:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Java کا واحد entrypoint یہ ہے `com.example.Application`۔ یہ منتخب کردہ
endpoint، اصل ماڈل ID، prompt اور تیار کردہ جواب دکھاتا ہے، پھر اپنا Spring
context اور HTTP client بند کر دیتا ہے۔ inference ناکام ہونے یا جواب کا متن موجود نہ ہونے پر
کامیابی ظاہر کرنے والے فرضی جواب کے بجائے ناکامی کا exit ہوتا ہے۔

### ترتیب

| ماحولیاتی متغیر | طے شدہ قدر | مقصد |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Loopback HTTP endpoint، بشمول `/v1` |
| `FOUNDRY_LOCAL_MODEL` | خالی | عین ماڈل ID؛ بصورتِ دیگر اشتہار کردہ واحد ماڈل منتخب کریں |
| `FOUNDRY_LOCAL_PROMPT` | مقامی ماڈلز کے بارے میں ایک جملے پر مشتمل سوال | کنسول رنر کی جانب سے بھیجا گیا prompt |

اس کے مساوی Spring arguments یہ ہیں `--foundry.local.base-url=...`,
`--foundry.local.model=...`، اور `--foundry.local.prompt=...`.
صرف loopback HTTP endpoints قبول کیے جاتے ہیں۔ بیرونی/کلاؤڈ endpoints، شامل کردہ
اسناد، query strings اور ایسے paths جن میں `/v1` موجود نہ ہو، مسترد کیے جاتے ہیں۔

ماڈل کی خالی ترتیب صرف تب کام کرتی ہے جب `/v1/models` بالکل ایک ماڈل کا اشتہار دے۔
اشتہار کردہ ماڈل لازماً لوڈ شدہ نہیں ہوتا۔ اگر متعدد ماڈلز کا اشتہار دیا گیا ہو،
تو کیٹلاگ کی ترتیب پر بھروسا کرنے کے بجائے لوڈ شدہ عین ID سیٹ کریں۔

درخواستوں میں `temperature=0`، 150 ٹوکن کی آؤٹ پٹ حد، 120 سیکنڈ کا timeout اور
خودکار طور پر دوبارہ کوشش نہ کرنے کی ترتیب استعمال ہوتی ہے۔ `max_tokens` درخواست کی فیلڈ جان بوجھ کر شامل کی گئی ہے:
یہ Foundry Local REST کنٹریکٹ میں معاون ہے، اگرچہ OpenAI Java نئے کلاؤڈ ماڈلز کے لیے
اس فیلڈ کو متروک قرار دیتا ہے۔ ماڈل کی شناخت ترتیب یا دریافت سے آتی ہے،
ماڈل کے اپنے بارے میں کیے گئے دعووں سے نہیں۔

## لائیو توثیق

مقامی سرور چل رہا ہو تو اختیاری لائیو ٹیسٹ سمیت تمام ٹیسٹ چلائیں۔
endpoint کی پورٹ کو اپنے سرور کی دکھائی گئی قدر سے بدلیں۔ PowerShell میں نقطوں والی
Maven پراپرٹیز کو quotation marks میں لکھیں:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

لائیو ٹیسٹ چلاتا ہے `Application.main`، یہ حقیقت فراہم کرتا ہے کہ "فرانس کا دارالحکومت
پیرس ہے،" شہر پوچھتا ہے اور تصدیق کرتا ہے کہ تیار کردہ اصل متن
`Paris`ہے۔ یہ صرف کامیاب HTTP status نہیں بلکہ معنوی نتیجے کو جانچتا ہے۔

یہ انضمامی جانچ ہے، درستگی کا معیار نہیں۔ توثیق کے دوران اس
0.5B ماڈل نے "2 + 2" کے الگ سوال کا جواب `3` Java اور براہِ راست
REST، دونوں کے ذریعے دیا۔ آزادانہ توثیق کے بغیر حساب یا حقائق کی درستی کے لیے اس پر
بھروسا نہ کریں؛ حساب کے لیے متعین نتائج دینے والے ٹولز استعمال کریں۔

## مسائل کا ازالہ

| علامت | جانچیں |
| --- | --- |
| کنکشن مسترد کر دیا گیا | تیار ہونے کا پیغام آنے تک انتظار کریں؛ دکھائی گئی پورٹ اور `/v1` path استعمال کریں۔ |
| متعدد ماڈلز کا اشتہار دیا گیا | سیٹ کریں `FOUNDRY_LOCAL_MODEL` تاکہ لوڈ شدہ ماڈل کی عین ID ہو۔ |
| ماڈل موجود نہیں | استعمال کریں `--list`، یا `--download`. |
| کے ساتھ ڈاؤن لوڈ کی واضح اجازت دیں | چھوٹا CPU ماڈل استعمال کریں۔ کیش شدہ GPU ماڈل کے لیے بھی اس کا provider درکار ہے۔ |
| CLI بدستور `initializing` | ہے `foundry server logs --lines 80`پڑھیں؛ daemon روکیں اور SDK helper استعمال کریں۔ |
| NuGet TLS/ڈاؤن لوڈ کی ناکامی | نیٹ ورک تک رسائی درست کریں یا اوپر دیا گیا تصدیق شدہ Windows x64 متبادل استعمال کریں۔ TLS بند نہ کریں۔ |
| پورٹ مصروف ہے | استعمال کریں `--port 0` اور Java کو دکھائے گئے endpoint کے ساتھ ترتیب دیں۔ |
| کوئی انتخاب یا خالی متن نہیں | ایپ جان بوجھ کر ناکام ہوتی ہے؛ ماڈل اور رن ٹائم لاگز دیکھیں۔ |

## سورس اور حوالے

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): Spring Boot کا یک وقتی رنر۔
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): ٹائپ شدہ دریافت اور مقامی chat completions۔
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP کنٹریکٹ، رنر اور لائیو ٹیسٹ۔
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): کیش شدہ ماڈل کے انتخاب اور صفائی کے ساتھ سرکاری SDK REST سرور۔
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): تصدیق شدہ Windows x64 مقامی رن ٹائم کا متبادل۔
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)، اور [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): ترتیب اور انحصارات۔
- [Foundry Local REST انضمام](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 ریلیز اور منتقلی کے نوٹس](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [باب 04: عملی نمونے](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ڈس کلیمر**:
یہ دستاویز AI ترجمہ سروس [Co-op Translator](https://github.com/Azure/co-op-translator) کے ذریعے ترجمہ کی گئی ہے۔ جبکہ ہم درستگی کے لیے کوشاں ہیں، براہ کرم اس بات سے آگاہ رہیں کہ خودکار ترجمے میں غلطیاں یا عدم درستیاں ہو سکتی ہیں۔ اصل دستاویز اپنے مادری زبان میں مستند ماخذ سمجھی جائے گی۔ حساس معلومات کے لیے پیشہ ور انسانی ترجمہ کی سفارش کی جاتی ہے۔ اس ترجمے کے استعمال سے پیدا ہونے والی کسی بھی غلط فہمی یا غلط تشریح کی ذمہ داری ہم قبول نہیں کرتے۔
<!-- CO-OP TRANSLATOR DISCLAIMER END -->