# برنامج Foundry Local التعليمي لـ Spring Boot

شغّل نموذجًا لغويًا صغيرًا على جهازك واستدعِ نقطة نهاية
REST متوافقة مع OpenAI من تطبيق Java لوحدة التحكم. لا يُستخدم أي نشر على Azure أو تسجيل دخول إلى Azure أو
مفتاح API سحابي أو استدلال سحابي. **يتوفر GPT-5.6 Luna على Azure فقط؛ لا
تضبطه كنموذج لـ Foundry Local.**

## الإصدارات والمتطلبات الأساسية

| المكوّن | الإصدار |
| --- | --- |
| Java | 21 أو أحدث |
| Maven | 3.6.3 أو أحدث |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (خادم REST محلي) | 2.0.1 |
| Node.js (خادم REST محلي) | 20 أو أحدث |
| واجهة سطر أوامر Foundry Local (إصدار منفصل اختياري) | معاينة 0.10.3 |

يتولى Spring Boot إدارة إصدارات Spring Framework وJackson وJUnit وإضافات Maven.
يستخدم هذا المثال OpenAI Java SDK مباشرةً، وليس Spring AI. وقد أُزيلت
خاصية الإصدار المرحلي ومستودع Spring AI القديمان غير المستخدمين.

النموذج المبدئي الموصى به هو **Qwen 2.5 0.5B**, إصدار وحدة المعالجة المركزية
`qwen2.5-0.5b-instruct-generic-cpu:4` (حوالي 822 MB في الكتالوج).
لا يتطلب ذلك موفّرات تنفيذ GPU. ويمكن اختيار نماذج صغيرة أخرى مدعومة ومخزّنة مؤقتًا
صراحةً. يتطلب تثبيت النموذج وبيئة التشغيل اتصالًا بالشبكة؛
أما المطالبات والاستدلال فيبقيان محليين. قد يستمر Foundry Local في إصدار
الحد الأدنى من تشخيصات بيئة التشغيل حتى عند تعطيل القياس عن بُعد غير الضروري.

نفّذ الأوامر التالية من مجلد هذا المثال.

## إنشاء Java واختبارها

```powershell
mvn clean verify
```

تبدأ اختبارات عقد HTTP خادمًا مؤقتًا على واجهة الاسترجاع المحلية، وتختبر OpenAI
Java SDK الفعلي. وهي تغطي تسلسل الطلبات، واكتشاف النماذج، والاختيار الصريح للنموذج،
وقوائم النماذج الملتبسة أو غير السليمة، وأخطاء HTTP، والاستجابات الفارغة،
وعناوين URL المحلية فقط، وتمرير إخفاقات سطر الأوامر. لا تحتاج إلى نموذج أو
إلى اتصال بالشبكة يتجاوز تثبيت تبعيات Maven. الاختبار المباشر اختياري.

## بدء تشغيل النموذج المحلي

### موصى به: خادم SDK بإصدار محدد

لا توجد SDK أصلية لـ Foundry Local بلغة Java. تستضيف أداة المساعدة الصغيرة المكتوبة بـ Node.js
خادم REST الخاص بالـ SDK الرسمية؛ أما التطبيق وطلب المحادثة فيبقيان بلغة Java.

ثبّت تبعيات بيئة التشغيل ذات الإصدارات المحددة:

```powershell
npm ci
```

إذا تعذّر على Windows x64 الوصول إلى NuGet أثناء تثبيت SDK الأصلي، فاستخدم البديل المرفق.
ينزّل هذا البديل أرشيف بيئة التشغيل الرسمية المطابق من GitHub، ويتحقق من
ملخص SHA-256 للإصدار، ويضع ملفات DLL بجانب الإضافة الأصلية. ولا
يعطّل التحقق من TLS، أو يتطلب صلاحيات إدارية، أو يعدّل مصدر SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

اعرض النماذج المخزّنة مؤقتًا على هذا الجهاز:

```powershell
npm run start:foundry -- --list
```

في التشغيل الأول، اسمح صراحةً بتنزيل نموذج وحدة المعالجة المركزية الصغير:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

في عمليات التشغيل اللاحقة، احذف `--download` لإلزام الاستخدام بنموذج مخزّن مؤقتًا:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

تفضّل أداة المساعدة نموذجًا مخزّنًا مؤقتًا مطابقًا، وتقبل اسمًا بديلًا أو معرّف متغير دقيقًا،
وترفض النموذج غير المتوفر ما لم يتم توفير `--download` ذلك. ولا تسجّل سوى موفّر التنفيذ الخاص بالنموذج المحدد عند الحاجة إليه.
قد تظل متغيرات GPU المخزّنة مؤقتًا بحاجة إلى حزم موفّرات تنفيذ وبرامج تشغيل
متوافقة.

إذا كان المنفذ 5273 مشغولًا، فمرّر `--port 0` لمنفذ متاح. تطبع أداة المساعدة
`FOUNDRY_LOCAL_BASE_URL`، و `FOUNDRY_LOCAL_MODEL` المعرّف الدقيق، ومعرّف العملية عند الاستعداد.
استخدم نقطة النهاية المطبوعة في Java. اترك هذه الوحدة الطرفية مفتوحة أثناء تشغيل Java؛
**Ctrl+C** يوقف خادم REST ويحرر النموذج.

ذاكرة التخزين المؤقت الافتراضية هي `~/.foundry/cache/models`. اضبط `FOUNDRY_LOCAL_CACHE_DIR` لذاكرة تخزين مؤقت أخرى موجودة. تُكتب السجلات وحالة أداة المساعدة ضمن
مجلد هذا المثال. أوقف أداة المساعدة قبل تشغيل
`target/foundry-local` ؛ أوقف أداة المساعدة قبل تشغيل `mvn clean`.

### اختياري: واجهة سطر أوامر Foundry Local

للواجهة وSDK إصدارات مستقلة: الواجهة **0.10.3** تضمّن SDK بالإصدار **1.2.4**;
أما أداة المساعدة أعلاه فتستخدم SDK بالإصدار **2.0.1**. ولا يؤدي تثبيت أحدث واجهة إلى تثبيت أحدث SDK للغة. راجع
أحدث ملاحظات [إصدار الواجهة](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

في Windows، استخدم أمر التثبيت لكل مستخدم إذا لم تكن الواجهة موجودة:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

أو قم بترقية تثبيت موجود:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

تستبدل الواجهة 0.10.x الأوامر القديمة `foundry service` بأوامر `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` تتطلب نموذجًا تم تنزيله مسبقًا. تحقّق من `foundry model --help` أوامر
التنزيل. استخدم نقطة النهاية الفعلية الظاهرة في مخرجات الحالة؛ وإلا فستستخدم الواجهة
منفذًا مخصصًا تلقائيًا. لا تشغّل الواجهة وأداة المساعدة لـ SDK
على المنفذ نفسه. عند الانتهاء:

```powershell
foundry server stop
```

## تشغيل تطبيق Java

في وحدة طرفية ثانية، عيّن نقطة النهاية ومعرّف النموذج الدقيق اللذين طبعهما الخادم:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

أو شغّل التطبيق المعبأ:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

نقطة الدخول الوحيدة في Java هي `com.example.Application`. وهي تطبع نقطة النهاية المحددة،
ومعرّف النموذج الفعلي، والمطالبة، والاستجابة المُنشأة، ثم تغلق سياق Spring
والعميل HTTP. يؤدي فشل الاستدلال أو غياب نص الاستجابة إلى
خروج يشير إلى الفشل بدلًا من عنصر نائب يبدو كأنه نجاح.

### الإعدادات

| متغير البيئة | القيمة الافتراضية | الغرض |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | نقطة نهاية HTTP على واجهة الاسترجاع المحلية، بما في ذلك `/v1` |
| `FOUNDRY_LOCAL_MODEL` | فارغ | معرّف النموذج الدقيق؛ وإلا فسيُختار النموذج الوحيد المُعلن عنه |
| `FOUNDRY_LOCAL_PROMPT` | سؤال من جملة واحدة عن النماذج المحلية | المطالبة التي يرسلها مشغّل وحدة التحكم |

وسيطات Spring المكافئة هي `--foundry.local.base-url=...`,
`--foundry.local.model=...`، و `--foundry.local.prompt=...`.
لا تُقبل إلا نقاط نهاية HTTP على واجهة الاسترجاع المحلية. وتُرفض نقاط النهاية/السحابية البعيدة، و
بيانات الاعتماد المضمّنة، وسلاسل الاستعلام، والمسارات التي لا تتضمن `/v1` ذلك.

لا يعمل إعداد النموذج الفارغ إلا إذا أعلنت `/v1/models` عن نموذج واحد بالضبط.
ليس بالضرورة أن يكون النموذج المُعلن عنه قد حُمّل. إذا أُعلن عن عدة نماذج،
فعيّن المعرّف الدقيق للنموذج المحمّل بدلًا من الاعتماد على ترتيب الكتالوج.

تستخدم الطلبات `temperature=0`، وحدًا أقصى قدره 150 رمزًا للمخرجات، ومهلة قدرها 120 ثانية، و
لا تستخدم إعادة المحاولة تلقائيًا. حقل الطلب `max_tokens` مقصود؛ فهو
مدعوم في عقد REST الخاص بـ Foundry Local، رغم أن OpenAI Java تضع علامة الإهمال
على هذا الحقل للنماذج السحابية الأحدث. تُستمد هوية النموذج من الإعداد أو
الاكتشاف، لا من ادعاءات النموذج عن نفسه.

## التحقق المباشر

أثناء تشغيل الخادم المحلي، شغّل جميع الاختبارات، بما فيها الاختبار المباشر الاختياري.
استبدل منفذ نقطة النهاية بالقيمة التي يطبعها الخادم. أَحِط
خصائص Maven ذات النقاط بعلامتي اقتباس في PowerShell:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

يستدعي الاختبار المباشر `Application.main`، ويزوّده بالحقيقة «عاصمة
فرنسا هي باريس»، ويسأله عن المدينة، ثم يتحقق من أن النص المُنشأ فعليًا هو
`Paris`. إنه يتحقق من نتيجة دلالية، لا من نجاح حالة HTTP فحسب.

هذا اختبار تكامل، وليس معيارًا لقياس الدقة. أثناء التحقق، أجاب هذا
النموذج ذو 0.5B عن مطالبة منفصلة «2 + 2» بـ `3` عبر كل من Java وREST
المباشر. لا تعتمد عليه في الحساب أو الدقة الواقعية دون تحقق مستقل؛
واستخدم أدوات حتمية لإجراء العمليات الحسابية.

## استكشاف الأخطاء وإصلاحها

| العَرَض | ما يجب التحقق منه |
| --- | --- |
| رفض الاتصال | انتظر رسالة الاستعداد؛ واستخدم المنفذ المطبوع و `/v1` المسار. |
| الإعلان عن نماذج متعددة | عيّن `FOUNDRY_LOCAL_MODEL` إلى المعرّف الدقيق للنموذج المحمّل. |
| النموذج غير موجود | استخدم `--list`، أو اسمح صراحةً بالتنزيل باستخدام `--download`. |
| تعطّل موفّر GPU أو توقفه | استخدم نموذج وحدة المعالجة المركزية الصغير. لا يزال نموذج GPU المخزّن مؤقتًا بحاجة إلى موفّره. |
| ما زالت الواجهة `initializing` | اقرأ `foundry server logs --lines 80`؛ أوقف الخدمة الخفية واستخدم أداة المساعدة لـ SDK. |
| TLS لـ NuGet/فشل التنزيل | أصلح الاتصال بالشبكة أو استخدم البديل الموثّق لـ Windows x64 أعلاه. لا تعطّل TLS. |
| المنفذ مشغول | استخدم `--port 0` واضبط Java باستخدام نقطة النهاية المطبوعة. |
| لا توجد اختيارات أو النص فارغ | يتعمد التطبيق الإخفاق؛ افحص سجلات النموذج وبيئة التشغيل. |

## المصدر والمراجع

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): مشغّل Spring Boot لمرة واحدة.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): اكتشاف مضبوط النوع وإكمالات محادثة محلية.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): اختبارات عقد HTTP والمشغّل والاختبارات المباشرة.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): خادم REST الرسمي لـ SDK مع اختيار نموذج مخزّن مؤقتًا والتنظيف.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): بديل موثّق لبيئة التشغيل الأصلية على Windows x64.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml)، و [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): الإعدادات والتبعيات.
- [تكامل REST لـ Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [إصدار Foundry Local 2.0.1 وملاحظات الترحيل](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [الفصل 04: أمثلة عملية](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**تنويه**:
تمت ترجمة هذا المستند باستخدام خدمة الترجمة بالذكاء الاصطناعي [Co-op Translator](https://github.com/Azure/co-op-translator). بينما نسعى للدقة، يرجى العلم أن الترجمات الآلية قد تحتوي على أخطاء أو عدم دقة. يجب اعتبار المستند الأصلي بلغته الأصلية المصدر الرسمي والمعتمد. للمعلومات الهامة، يُنصح بالاستعانة بترجمة بشرية محترفة. نحن غير مسؤولين عن أي سوء فهم أو تفسير ناتج عن استخدام هذه الترجمة.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->