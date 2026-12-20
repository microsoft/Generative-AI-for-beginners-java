# Foundry Local Spring Boot টিউটোরিয়াল

নিজের মেশিনে একটি ছোট ভাষা মডেল চালান এবং এর OpenAI-সামঞ্জস্যপূর্ণ
REST এন্ডপয়েন্টে একটি Java কনসোল অ্যাপ্লিকেশন থেকে কল করুন। Azure-এ স্থাপন, Azure-এ সাইন-ইন,
ক্লাউড API কী বা ক্লাউড ইনফারেন্স—কোনোটিই ব্যবহার করা হয় না। **GPT-5.6 Luna শুধুমাত্র Azure-এ উপলভ্য; এটিকে
Foundry Local মডেল হিসেবে কনফিগার করবেন না.**

## সংস্করণ ও পূর্বশর্ত

| উপাদান | সংস্করণ |
| --- | --- |
| Java | 21 বা পরবর্তী সংস্করণ |
| Maven | 3.6.3 বা পরবর্তী সংস্করণ |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (স্থানীয় REST সার্ভার) | 2.0.1 |
| Node.js (স্থানীয় REST সার্ভার) | 20 বা পরবর্তী সংস্করণ |
| Foundry Local CLI (ঐচ্ছিক, পৃথক রিলিজ) | 0.10.3 প্রিভিউ |

Spring Boot Spring Framework, Jackson, JUnit এবং Maven প্লাগইনের সংস্করণ পরিচালনা করে।
এই উদাহরণে Spring AI নয়, সরাসরি OpenAI Java SDK ব্যবহার করা হয়েছে। পুরোনো অব্যবহৃত
Spring AI মাইলস্টোন প্রপার্টি ও রিপোজিটরি সরিয়ে ফেলা হয়েছে।

প্রস্তাবিত স্টার্টার মডেল হলো **Qwen 2.5 0.5B**, CPU ভ্যারিয়েন্ট
`qwen2.5-0.5b-instruct-generic-cpu:4` (ক্যাটালগে আনুমানিক 822 MB).
এতে GPU এক্সিকিউশন প্রোভাইডার লাগবে না। সমর্থিত ও ক্যাশ করা অন্য ছোট মডেল
স্পষ্টভাবে বেছে নেওয়া যায়। মডেল ও রানটাইম ইনস্টল করতে নেটওয়ার্ক অ্যাক্সেস দরকার;
প্রম্পট ও ইনফারেন্স স্থানীয় থাকে। অপ্রয়োজনীয় টেলিমেট্রি নিষ্ক্রিয় থাকলেও Foundry Local
ন্যূনতম রানটাইম ডায়াগনস্টিক পাঠাতে পারে।

এই নমুনা ডিরেক্টরি থেকে নিচের কমান্ডগুলো চালান।

## Java বিল্ড ও পরীক্ষা

```powershell
mvn clean verify
```

HTTP কন্ট্রাক্ট পরীক্ষাগুলো একটি অস্থায়ী লুপব্যাক সার্ভার চালু করে এবং প্রকৃত
OpenAI Java SDK পরীক্ষা করে। এগুলোতে অনুরোধ সিরিয়ালাইজেশন, মডেল খোঁজা, স্পষ্টভাবে মডেল
নির্বাচন, অস্পষ্ট বা ত্রুটিপূর্ণ মডেল তালিকা, HTTP ত্রুটি, ফাঁকা প্রতিক্রিয়া,
শুধু স্থানীয় URL এবং কমান্ড-লাইন ব্যর্থতার প্রচার পরীক্ষা করা হয়। কোনো মডেল বা
Maven নির্ভরতা ইনস্টল করা ছাড়া নেটওয়ার্ক অ্যাক্সেসের দরকার নেই। লাইভ পরীক্ষা ঐচ্ছিক।

## স্থানীয় মডেল চালু করুন

### প্রস্তাবিত: নির্দিষ্ট SDK সার্ভার

কোনো নেটিভ Foundry Local Java SDK নেই। ছোট Node.js সহায়কটি
অফিশিয়াল SDK-এর REST সার্ভার চালায়; অ্যাপ্লিকেশন ও চ্যাটের অনুরোধ Java-তেই থাকে।

নির্দিষ্ট রানটাইম নির্ভরতাগুলো ইনস্টল করুন:

```powershell
npm ci
```

Windows x64-এ SDK-এর নেটিভ ইনস্টল চলাকালে NuGet-এ সংযোগ করা না গেলে দেওয়া
বিকল্পটি ব্যবহার করুন। এটি GitHub থেকে মিলে যাওয়া অফিশিয়াল রানটাইম আর্কাইভ ডাউনলোড করে,
রিলিজের SHA-256 ডাইজেস্ট যাচাই করে এবং এর DLL-গুলো নেটিভ অ্যাড-অনের পাশে রাখে। এটি
TLS যাচাই নিষ্ক্রিয় করে না, অ্যাডমিন অধিকার চায় না বা SDK সোর্স পরিবর্তন করে না।

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

এই মেশিনে আগে থেকে ক্যাশ করা মডেলগুলোর তালিকা দেখুন:

```powershell
npm run start:foundry -- --list
```

প্রথমবার চালানোর সময় ছোট CPU মডেল ডাউনলোডের অনুমতি স্পষ্টভাবে দিন:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

পরেরবার চালানোর সময় বাদ দিন `--download` যাতে শুধু ক্যাশ করা মডেলই ব্যবহার করা হয়:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

সহায়কটি মিলে যাওয়া ক্যাশ করা মডেলকে অগ্রাধিকার দেয়, একটি alias বা নির্দিষ্ট ভ্যারিয়েন্ট ID গ্রহণ করে
এবং `--download` দেওয়া না থাকলে অনুপস্থিত মডেল প্রত্যাখ্যান করে। এটি শুধু
নির্বাচিত মডেলের প্রয়োজনীয় এক্সিকিউশন প্রোভাইডার নিবন্ধন করে। ক্যাশ করা GPU ভ্যারিয়েন্টের জন্য
এখনও সামঞ্জস্যপূর্ণ এক্সিকিউশন-প্রোভাইডার প্যাকেজ ও ড্রাইভার লাগতে পারে।

5273 পোর্টটি ব্যবহৃত হলে, `--port 0` অন্য একটি খালি পোর্টের জন্য দিন। প্রস্তুত হলে সহায়কটি
`FOUNDRY_LOCAL_BASE_URL`এবং সঠিক `FOUNDRY_LOCAL_MODEL` ID ও তার PID দেখায়।
Java-তে দেখানো এন্ডপয়েন্ট ব্যবহার করুন। Java চালানোর সময় এই টার্মিনাল খোলা রাখুন;
**Ctrl+C** REST সার্ভার থামায় এবং মডেলটি ছেড়ে দেয়।

ডিফল্ট ক্যাশ হলো `~/.foundry/cache/models`. একটি `FOUNDRY_LOCAL_CACHE_DIR` দিয়ে
অন্য বিদ্যমান ক্যাশ নির্ধারণ করুন। লগ ও সহায়কটির অবস্থা এই নমুনার
`target/foundry-local` ডিরেক্টরির অধীনে লেখা হয়। চালানোর আগে সহায়কটি থামান `mvn clean`.

### ঐচ্ছিক: Foundry Local CLI

CLI ও SDK-এর রিলিজ আলাদা: CLI **0.10.3** এর সঙ্গে SDK বান্ডল করে **1.2.4**;
ওপরের সহায়কটি SDK ব্যবহার করে **2.0.1**. সর্বশেষ CLI ইনস্টল করলে সর্বশেষ
ভাষা SDK ইনস্টল হয় না। দেখুন [CLI রিলিজ নোট](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Windows-এ CLI না থাকলে ব্যবহারকারী-নির্দিষ্ট ইনস্টল কমান্ড ব্যবহার করুন:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

অথবা আগে থেকে ইনস্টল করা সংস্করণ আপগ্রেড করুন:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x-এ পুরোনো `foundry service` কমান্ডগুলোর বদলে নতুন কমান্ড এসেছে `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` এর জন্য আগে থেকে ডাউনলোড করা মডেল দরকার। দেখুন `foundry model --help` ডাউনলোড কমান্ডের জন্য। স্ট্যাটাস আউটপুটে দেখানো প্রকৃত এন্ডপয়েন্ট ব্যবহার করুন; CLI অন্যথায়
স্বয়ংক্রিয়ভাবে নির্ধারিত পোর্ট ব্যবহার করে। একই পোর্টে CLI ও SDK সহায়ক
একসঙ্গে চালাবেন না। কাজ শেষ হলে:
চালান:

```powershell
foundry server stop
```

## Java অ্যাপ্লিকেশন চালান

দ্বিতীয় টার্মিনালে আপনার সার্ভারে দেখানো এন্ডপয়েন্ট ও নির্দিষ্ট মডেল ID সেট করুন:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

অথবা প্যাকেজ করা অ্যাপ্লিকেশনটি চালান:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Java-এর একমাত্র এন্ট্রি পয়েন্ট হলো `com.example.Application`। এটি নির্বাচিত
এন্ডপয়েন্ট, প্রকৃত মডেল ID, প্রম্পট ও তৈরি করা প্রতিক্রিয়া দেখায়, তারপর Spring
কনটেক্সট ও HTTP ক্লায়েন্ট বন্ধ করে। ইনফারেন্স ব্যর্থ হলে বা প্রতিক্রিয়ার লেখা অনুপস্থিত থাকলে
সাফল্যের মতো দেখানো বিকল্পের বদলে ব্যর্থতার প্রস্থান-অবস্থা দেয়।

### কনফিগারেশন

| পরিবেশ ভেরিয়েবল | ডিফল্ট | উদ্দেশ্য |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | লুপব্যাক HTTP এন্ডপয়েন্ট, যার মধ্যে `/v1` |
| `FOUNDRY_LOCAL_MODEL` | ফাঁকা | নির্দিষ্ট মডেল ID; অন্যথায় বিজ্ঞাপিত একমাত্র মডেলটি বেছে নিন |
| `FOUNDRY_LOCAL_PROMPT` | স্থানীয় মডেল সম্পর্কে এক বাক্যের প্রশ্ন | কনসোল রানার পাঠানো প্রম্পট |

সমতুল্য Spring আর্গুমেন্ট হলো `--foundry.local.base-url=...`,
`--foundry.local.model=...`এবং `--foundry.local.prompt=...`.
শুধু লুপব্যাক HTTP এন্ডপয়েন্ট গ্রহণ করা হয়। দূরবর্তী/ক্লাউড এন্ডপয়েন্ট, এমবেড করা
শংসাপত্র, কোয়েরি স্ট্রিং এবং `/v1` ছাড়া পাথ প্রত্যাখ্যান করা হয়।

মডেল সেটিং ফাঁকা রাখা যাবে শুধু তখনই, যখন `/v1/models` ঠিক একটি মডেল বিজ্ঞাপিত করে।
বিজ্ঞাপিত মডেল মানেই সেটি লোড করা আছে—এমন নয়। একাধিক মডেল বিজ্ঞাপিত হলে,
ক্যাটালগের ক্রমের ওপর নির্ভর না করে লোড করা সঠিক ID সেট করুন।

অনুরোধে ব্যবহার হয় `temperature=0`, 150-টোকেন আউটপুট সীমা, 120-সেকেন্ড টাইমআউট এবং
কোনো স্বয়ংক্রিয় পুনঃচেষ্টা নয়। `max_tokens` অনুরোধ ফিল্ডটি ইচ্ছাকৃতভাবে ব্যবহার করা হয়েছে: এটি
Foundry Local REST কন্ট্রাক্টে সমর্থিত, যদিও OpenAI Java নতুন ক্লাউড মডেলগুলোর জন্য
এই ফিল্ডটিকে অবচিত ঘোষণা করেছে। মডেলের পরিচয় কনফিগারেশন বা
আবিষ্কার থেকে আসে, মডেল নিজের সম্পর্কে কী দাবি করে তা থেকে নয়।

## লাইভ যাচাইকরণ

স্থানীয় সার্ভার চালু রেখে ঐচ্ছিক লাইভ পরীক্ষা-সহ সব পরীক্ষা চালান।
এন্ডপয়েন্টের পোর্টটি আপনার সার্ভারে দেখানো পোর্ট দিয়ে বদলান। PowerShell-এ ডটযুক্ত
Maven প্রপার্টিগুলো উদ্ধৃতিচিহ্নের মধ্যে রাখুন:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

লাইভ পরীক্ষাটি চালায় `Application.main`, “ফ্রান্সের রাজধানী প্যারিস”—এই তথ্য দেয়,
শহরটির নাম জানতে চায় এবং তৈরি হওয়া প্রকৃত লেখাটি
`Paris`—এটি নিশ্চিত করে। এটি শুধু HTTP স্ট্যাটাস সফল কি না নয়, অর্থবহ ফল পরীক্ষা করে।

এটি একটি ইন্টিগ্রেশন পরীক্ষা, নির্ভুলতার বেঞ্চমার্ক নয়। যাচাইয়ের সময় এই
0.5B মডেল আলাদা “2 + 2” প্রম্পটের উত্তর দিয়েছিল `3` Java এবং সরাসরি
REST—দুই মাধ্যমেই। স্বাধীনভাবে যাচাই না করে গাণিতিক বা তথ্যগত নির্ভুলতার জন্য এর ওপর নির্ভর করবেন না;
গণনার জন্য নির্ধারিত সরঞ্জাম ব্যবহার করুন।

## সমস্যা সমাধান

| লক্ষণ | যাচাই করুন |
| --- | --- |
| সংযোগ প্রত্যাখ্যাত | প্রস্তুত বার্তার জন্য অপেক্ষা করুন; দেখানো পোর্ট ও `/v1` পাথ ব্যবহার করুন। |
| একাধিক মডেল বিজ্ঞাপিত হয়েছে | সেট করুন `FOUNDRY_LOCAL_MODEL` লোড করা মডেলের সঠিক ID-তে। |
| মডেল অনুপস্থিত | ব্যবহার করুন `--list`, অথবা `--download`. |
| দিয়ে ডাউনলোডের স্পষ্ট অনুমতি দিন | ছোট CPU মডেল ব্যবহার করুন। ক্যাশ করা GPU মডেলেরও নিজস্ব প্রোভাইডার দরকার। |
| CLI এখনও `initializing` | পড়ুন `foundry server logs --lines 80`; ডেমন থামিয়ে SDK সহায়কটি ব্যবহার করুন। |
| NuGet TLS/ডাউনলোড ব্যর্থতা | নেটওয়ার্ক অ্যাক্সেস ঠিক করুন অথবা ওপরের যাচাইকৃত Windows x64 বিকল্পটি ব্যবহার করুন। TLS নিষ্ক্রিয় করবেন না। |
| পোর্ট ব্যবহৃত | ব্যবহার করুন `--port 0` এবং Java-তে দেখানো এন্ডপয়েন্ট কনফিগার করুন। |
| কোনো পছন্দ নেই বা লেখা ফাঁকা | অ্যাপটি ইচ্ছাকৃতভাবে ব্যর্থ হয়; মডেল ও রানটাইম লগ পরীক্ষা করুন। |

## সোর্স ও তথ্যসূত্র

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): একবার চালানোর Spring Boot রানার।
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): টাইপ-নির্ধারিত আবিষ্কার ও স্থানীয় চ্যাট কমপ্লিশন।
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): HTTP কন্ট্রাক্ট, রানার ও লাইভ পরীক্ষা।
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): ক্যাশ করা মডেল নির্বাচন ও পরিষ্কার করার সুবিধাসহ অফিশিয়াল SDK REST সার্ভার।
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): যাচাইকৃত Windows x64 নেটিভ-রানটাইম বিকল্প।
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), এবং [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): কনফিগারেশন ও নির্ভরতা।
- [Foundry Local REST ইন্টিগ্রেশন](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Foundry Local 2.0.1 রিলিজ ও মাইগ্রেশন নোট](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [অধ্যায় 04: ব্যবহারিক নমুনা](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**অস্বীকৃতি**:
এই নথিটি AI অনুবাদ পরিষেবা [Co-op Translator](https://github.com/Azure/co-op-translator) ব্যবহার করে অনূদিত হয়েছে। যদিও আমরা শুদ্ধতার জন্য চেষ্টা করি, অনুগ্রহ করে মনে রাখবেন যে স্বয়ংক্রিয় অনুবাদে ত্রুটি বা অসঙ্গতি থাকতে পারে। মূল নথিটি তার স্বভাষায় কর্তৃত্বপূর্ণ উৎস হিসেবে বিবেচিত হওয়া উচিত। গুরুত্বপূর্ণ তথ্যের জন্য পেশাদার মানব অনুবাদ সুপারিশ করা হয়। এই অনুবাদের ব্যবহারে প্রয়োজনীয় ভুল বোঝাবুঝি বা ভুল ব্যাখ্যার জন্য আমরা দায়বদ্ধ নই।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->