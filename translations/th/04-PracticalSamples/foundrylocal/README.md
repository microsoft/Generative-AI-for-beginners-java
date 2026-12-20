# บทแนะนำ Foundry Local Spring Boot

เรียกใช้โมเดลภาษาขนาดเล็กบนเครื่องของคุณเอง และเรียกใช้
REST endpoint ที่เข้ากันได้กับ OpenAI จากแอปพลิเคชันคอนโซล Java โดยไม่ต้องปรับใช้บน Azure ไม่ต้องลงชื่อเข้าใช้ Azure
ไม่ใช้คีย์ API บนคลาวด์หรือการอนุมานบนคลาวด์ **GPT-5.6 Luna ใช้ได้เฉพาะบน Azure; อย่า
กำหนดค่าให้เป็นโมเดลของ Foundry Local.**

## เวอร์ชันและข้อกำหนดเบื้องต้น

| คอมโพเนนต์ | เวอร์ชัน |
| --- | --- |
| Java | 21 ขึ้นไป |
| Maven | 3.6.3 ขึ้นไป |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (เซิร์ฟเวอร์ REST ในเครื่อง) | 2.0.1 |
| Node.js (เซิร์ฟเวอร์ REST ในเครื่อง) | 20 ขึ้นไป |
| Foundry Local CLI (เป็นตัวเลือกและเผยแพร่แยกต่างหาก) | พรีวิว 0.10.3 |

Spring Boot จัดการเวอร์ชันของ Spring Framework, Jackson, JUnit และปลั๊กอิน Maven
ตัวอย่างนี้ใช้ OpenAI Java SDK โดยตรง ไม่ได้ใช้ Spring AI โดยได้นำพร็อพเพอร์ตี milestone และ
repository ของ Spring AI ที่ไม่ได้ใช้งานออกแล้ว

โมเดลเริ่มต้นที่แนะนำคือ **Qwen 2.5 0.5B**, รุ่น CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (ประมาณ 822 MB ในแค็ตตาล็อก).
จึงไม่จำเป็นต้องใช้ตัวให้บริการการประมวลผล GPU สามารถเลือกโมเดลขนาดเล็กอื่นที่รองรับและแคชไว้
ได้อย่างชัดเจน การติดตั้งโมเดลและรันไทม์ต้องใช้การเข้าถึงเครือข่าย แต่
พรอมต์และการอนุมานจะอยู่ในเครื่อง Foundry Local อาจยังส่งข้อมูลวินิจฉัยรันไทม์ขั้นต่ำ
แม้ปิดการวัดและส่งข้อมูลทางไกลที่ไม่จำเป็นแล้วก็ตาม

เรียกใช้คำสั่งต่อไปนี้จากไดเรกทอรีตัวอย่างนี้

## สร้างและทดสอบ Java

```powershell
mvn clean verify
```

การทดสอบสัญญา HTTP จะเริ่มเซิร์ฟเวอร์แบบ loopback ชั่วคราวและทดสอบ
OpenAI Java SDK จริง โดยครอบคลุมการแปลงคำขอเป็นซีเรียลไลซ์ การค้นหาโมเดล การเลือกโมเดล
อย่างชัดเจน รายการโมเดลที่กำกวมหรือมีรูปแบบไม่ถูกต้อง ข้อผิดพลาด HTTP คำตอบว่างเปล่า
URL ที่ใช้ได้เฉพาะในเครื่อง และการส่งต่อข้อผิดพลาดของบรรทัดคำสั่ง โดยไม่ต้องใช้โมเดลหรือ
เข้าถึงเครือข่ายนอกเหนือจากการติดตั้ง dependency ของ Maven การทดสอบจริงต้องเลือกเปิดใช้

## เริ่มโมเดลในเครื่อง

### แนะนำ: เซิร์ฟเวอร์ SDK ที่ระบุเวอร์ชันตายตัว

ไม่มี Java SDK แบบเนทีฟสำหรับ Foundry Local ตัวช่วย Node.js ขนาดเล็กจะโฮสต์
เซิร์ฟเวอร์ REST ของ SDK อย่างเป็นทางการ ส่วนแอปพลิเคชันและคำขอแชทยังคงเป็น Java

ติดตั้ง dependency ของรันไทม์ตามเวอร์ชันที่ระบุไว้

```powershell
npm ci
```

หาก Windows x64 เข้าถึง NuGet ไม่ได้ระหว่างการติดตั้งส่วนเนทีฟของ SDK ให้ใช้ตัวสำรองที่ให้มา
สคริปต์นี้จะดาวน์โหลดไฟล์เก็บถาวรรันไทม์อย่างเป็นทางการจาก GitHub ที่ตรงกัน ตรวจสอบ
ค่าแฮช SHA-256 ของรีลีส และวาง DLL ไว้ข้างส่วนเสริมเนทีฟ โดยจะไม่
ปิดการตรวจสอบ TLS ไม่ต้องใช้สิทธิ์ระดับผู้ดูแล และไม่แก้ไขซอร์สของ SDK

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

แสดงรายการโมเดลที่แคชไว้แล้วในเครื่องนี้

```powershell
npm run start:foundry -- --list
```

เมื่อเรียกใช้ครั้งแรก ให้ยินยอมดาวน์โหลดโมเดล CPU ขนาดเล็กอย่างชัดเจน

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

เมื่อเรียกใช้ครั้งถัดไป ให้ละ `--download` ไว้เพื่อบังคับให้ใช้โมเดลที่แคชไว้แล้ว

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

ตัวช่วยจะเลือกโมเดลที่ตรงกันจากแคชก่อน รองรับชื่อแทนหรือ ID ของตัวแปรที่ตรงกันทุกประการ
และจะปฏิเสธหากไม่มีโมเดล เว้นแต่จะระบุ `--download` ไว้ โดยจะลงทะเบียนเฉพาะตัวให้บริการการประมวลผลของ
โมเดลที่เลือก เมื่อจำเป็น โมเดล GPU ที่แคชไว้ยังอาจต้องใช้แพ็กเกจตัวให้บริการการประมวลผลและไดรเวอร์ที่เข้ากันได้
อยู่ด้วย

หากมีการใช้งานพอร์ต 5273 อยู่ ให้ระบุ `--port 0` เพื่อใช้พอร์ตที่ว่าง ตัวช่วยจะแสดง
`FOUNDRY_LOCAL_BASE_URL`พร้อมกับ `FOUNDRY_LOCAL_MODEL` ID ที่ตรงกันทุกประการและ PID เมื่อพร้อมใช้งาน
ใช้ endpoint ที่แสดงใน Java เปิดเทอร์มินัลนี้ทิ้งไว้ขณะเรียกใช้ Java
**Ctrl+C** จะหยุดเซิร์ฟเวอร์ REST และปล่อยโมเดลออก

แคชเริ่มต้นอยู่ที่ `~/.foundry/cache/models`กำหนด `FOUNDRY_LOCAL_CACHE_DIR` เพื่อใช้แคชที่มีอยู่แล้ว
อีกแห่งหนึ่ง บันทึกและสถานะของตัวช่วยจะเขียนไว้ในไดเรกทอรีของตัวอย่างนี้ หยุดตัวช่วยก่อนเรียกใช้
`target/foundry-local` แอปพลิเคชัน `mvn clean`.

### ตัวเลือก: Foundry Local CLI

CLI และ SDK มีรีลีสแยกจากกัน โดย CLI **0.10.3** มาพร้อมกับ SDK **1.2.4**;
ส่วนตัวช่วยด้านบนใช้ SDK **2.0.1**. การติดตั้ง CLI เวอร์ชันล่าสุดไม่ได้ติดตั้ง
SDK ภาษารุ่นล่าสุด ดู [บันทึกประจำรีลีสของ CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

บน Windows ให้ใช้คำสั่งติดตั้งสำหรับผู้ใช้ปัจจุบัน หากยังไม่มี CLI

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

หรืออัปเกรดการติดตั้งที่มีอยู่

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x แทนที่คำสั่งเก่า `foundry service` ด้วย `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` ต้องมีโมเดลที่ดาวน์โหลดไว้แล้ว ตรวจสอบ `foundry model --help` สำหรับ
คำสั่งดาวน์โหลด ใช้ endpoint จริงจากผลลัพธ์สถานะ มิฉะนั้น CLI จะ
กำหนดพอร์ตให้อัตโนมัติตามค่าเริ่มต้น อย่าเริ่ม CLI และตัวช่วย SDK บนพอร์ตเดียวกัน
เมื่อใช้งานเสร็จแล้ว

```powershell
foundry server stop
```

## เรียกใช้แอปพลิเคชัน Java

ในเทอร์มินัลที่สอง ให้ตั้งค่า endpoint และ ID โมเดลที่ตรงกันทุกประการ ซึ่งเซิร์ฟเวอร์แสดงไว้

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

หรือเรียกใช้แอปพลิเคชันที่แพ็กเกจไว้แล้ว

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

จุดเข้าใช้งาน Java เพียงจุดเดียวคือ `com.example.Application`โดยจะแสดง
endpoint ที่เลือก ID โมเดลจริง พรอมต์ และคำตอบที่สร้างขึ้น จากนั้นปิดบริบท Spring
และ HTTP client หากการอนุมานล้มเหลวหรือไม่มีข้อความตอบกลับ โปรแกรมจะออกจากการทำงานด้วย
สถานะล้มเหลว แทนการแสดงข้อความตัวแทนที่ดูเหมือนสำเร็จ

### การกำหนดค่า

| ตัวแปรสภาพแวดล้อม | ค่าเริ่มต้น | วัตถุประสงค์ |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | HTTP endpoint แบบ loopback ซึ่งรวมถึง `/v1` |
| `FOUNDRY_LOCAL_MODEL` | ว่างเปล่า | ID โมเดลที่ตรงกันทุกประการ มิฉะนั้นจะเลือกโมเดลที่ประกาศไว้เพียงโมเดลเดียว |
| `FOUNDRY_LOCAL_PROMPT` | คำถามหนึ่งประโยคเกี่ยวกับโมเดลในเครื่อง | พรอมต์ที่ส่งโดยตัวเรียกใช้จากคอนโซล |

อาร์กิวเมนต์ Spring ที่เทียบเท่ากันคือ `--foundry.local.base-url=...`,
`--foundry.local.model=...`และ `--foundry.local.prompt=...`.
ยอมรับเฉพาะ HTTP endpoint แบบ loopback เท่านั้น โดยจะปฏิเสธ/endpoint บนคลาวด์ระยะไกล ข้อมูลประจำตัวที่ฝังไว้
สตริงคำค้น และเส้นทางที่ไม่มี `/v1` อยู่ด้วย

การตั้งค่าโมเดลว่างเปล่าจะใช้ได้ก็ต่อเมื่อ `/v1/models` ประกาศโมเดลไว้เพียงโมเดลเดียวเท่านั้น
โมเดลที่ประกาศไว้ไม่ได้หมายความว่าจะโหลดแล้วเสมอไป หากมีการประกาศหลายโมเดล
ให้ตั้งค่า ID ที่โหลดไว้ให้ตรงกันทุกประการ แทนการอาศัยลำดับในแค็ตตาล็อก

คำขอใช้ `temperature=0`จำกัดผลลัพธ์ไว้ 150 โทเค็น ตั้งเวลารอ 120 วินาที และ
ไม่มีการลองใหม่อัตโนมัติ ฟิลด์คำขอ `max_tokens` นี้ตั้งใจให้เป็นเช่นนั้น โดย
สัญญา REST ของ Foundry Local รองรับฟิลด์นี้ แม้ OpenAI Java จะเลิกใช้ฟิลด์
ดังกล่าวสำหรับโมเดลคลาวด์รุ่นใหม่ การระบุโมเดลมาจากการกำหนดค่าหรือการค้นหา
ไม่ใช่จากคำกล่าวอ้างของโมเดลเกี่ยวกับตัวมันเอง

## การตรวจสอบการทำงานจริง

เมื่อเซิร์ฟเวอร์ในเครื่องกำลังทำงาน ให้เรียกใช้การทดสอบทั้งหมด รวมถึงการทดสอบจริงที่เลือกเปิดใช้
แทนที่พอร์ตของ endpoint ด้วยค่าที่เซิร์ฟเวอร์แสดง ใส่เครื่องหมายอัญประกาศให้พร็อพเพอร์ตี
Maven ที่มีจุดคั่นใน PowerShell

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

การทดสอบจริงเรียกใช้ `Application.main`ระบุข้อเท็จจริงว่า "เมืองหลวงของ
ฝรั่งเศสคือปารีส" ขอให้ตอบชื่อเมือง แล้วตรวจสอบว่าข้อความที่สร้างขึ้นจริง
`Paris`ตรงตามที่คาด โดยตรวจสอบผลลัพธ์เชิงความหมาย ไม่ใช่เพียงสถานะ HTTP ที่สำเร็จ

นี่คือการตรวจสอบการผสานรวม ไม่ใช่การทดสอบวัดความแม่นยำ ระหว่างการตรวจสอบ
โมเดล 0.5B นี้ตอบพรอมต์ "2 + 2" แยกต่างหากด้วย `3` ผ่านทั้ง Java และ
REST โดยตรง อย่าพึ่งพาโมเดลนี้ในการคำนวณหรือความถูกต้องของข้อเท็จจริงโดยไม่มี
การตรวจสอบจากแหล่งอื่น ใช้เครื่องมือที่ให้ผลแน่นอนสำหรับการคำนวณ

## การแก้ไขปัญหา

| อาการ | สิ่งที่ควรตรวจสอบ |
| --- | --- |
| ปฏิเสธการเชื่อมต่อ | รอข้อความพร้อมใช้งาน ใช้พอร์ตที่แสดงและ `/v1` เส้นทาง |
| มีการประกาศหลายโมเดล | กำหนด `FOUNDRY_LOCAL_MODEL` ให้เป็น ID ที่ตรงกันทุกประการของโมเดลที่โหลดไว้ |
| ไม่พบโมเดล | ใช้ `--list`หรืออนุญาตให้ดาวน์โหลดอย่างชัดเจนด้วย `--download`. |
| ตัวให้บริการ GPU ล้มเหลวหรือค้าง | ใช้โมเดล CPU ขนาดเล็ก โมเดล GPU ที่แคชไว้ยังต้องมีตัวให้บริการที่เกี่ยวข้อง |
| CLI ยังคงทำงานอยู่ `initializing` | อ่าน `foundry server logs --lines 80`หยุด daemon แล้วใช้ตัวช่วย SDK |
| TLS ของ NuGet/ดาวน์โหลดล้มเหลว | แก้ไขการเข้าถึงเครือข่ายหรือใช้ตัวสำรอง Windows x64 ที่ตรวจสอบแล้วด้านบน อย่าปิด TLS |
| พอร์ตถูกใช้งานอยู่ | ใช้ `--port 0` และกำหนดค่า Java ด้วย endpoint ที่แสดง |
| ไม่มีตัวเลือกหรือข้อความว่างเปล่า | แอปจะล้มเหลวโดยตั้งใจ ให้ตรวจสอบบันทึกของโมเดลและรันไทม์ |

## ซอร์สและเอกสารอ้างอิง

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): ตัวเรียกใช้ Spring Boot แบบครั้งเดียว
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): การค้นหาแบบมีชนิดข้อมูลและการเติมข้อความแชทในเครื่อง
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): การทดสอบสัญญา HTTP ตัวเรียกใช้ และการทดสอบจริง
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): เซิร์ฟเวอร์ REST ของ SDK อย่างเป็นทางการ พร้อมการเลือกโมเดลที่แคชไว้และการล้างข้อมูล
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): ตัวสำรองรันไทม์เนทีฟ Windows x64 ที่ผ่านการตรวจสอบ
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), และ [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): การกำหนดค่าและ dependency
- [การผสานรวม REST ของ Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [รีลีส Foundry Local 2.0.1 และบันทึกการย้ายข้อมูล](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [บทที่ 04: ตัวอย่างเชิงปฏิบัติ](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ปฏิเสธความรับผิดชอบ**:
เอกสารนี้ได้รับการแปลโดยใช้บริการแปลภาษา AI [Co-op Translator](https://github.com/Azure/co-op-translator) ขณะที่เราพยายามให้ความถูกต้อง โปรดทราบว่าการแปลโดยอัตโนมัติอาจมีข้อผิดพลาดหรือความไม่ถูกต้อง เอกสารต้นฉบับในภาษาต้นทางควรถูกพิจารณาเป็นแหล่งข้อมูลที่เชื่อถือได้ สำหรับข้อมูลที่สำคัญ แนะนำให้ใช้การแปลโดยมนุษย์มืออาชีพ เราไม่รับผิดชอบต่อความเข้าใจผิดหรือการตีความที่ผิดพลาดที่เกิดขึ้นจากการใช้การแปลนี้
<!-- CO-OP TRANSLATOR DISCLAIMER END -->