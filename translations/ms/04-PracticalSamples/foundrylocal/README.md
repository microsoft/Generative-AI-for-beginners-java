# Tutorial Foundry Local Spring Boot

Jalankan model bahasa kecil pada mesin anda sendiri dan panggil titik akhir
REST yang serasi dengan OpenAI daripada aplikasi konsol Java. Tiada penggunaan Azure, log masuk Azure,
kunci API awan atau inferens awan digunakan. **GPT-5.6 Luna hanya tersedia di Azure; jangan
konfigurasikannya sebagai model Foundry Local.**

## Versi dan prasyarat

| Komponen | Versi |
| --- | --- |
| Java | 21 atau lebih baharu |
| Maven | 3.6.3 atau lebih baharu |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (pelayan REST setempat) | 2.0.1 |
| Node.js (pelayan REST setempat) | 20 atau lebih baharu |
| Foundry Local CLI (pilihan, keluaran berasingan) | 0.10.3 pratonton |

Spring Boot mengurus versi Spring Framework, Jackson, JUnit dan pemalam Maven.
Contoh ini menggunakan OpenAI Java SDK secara langsung, bukan Spring AI. Sifat pencapaian Spring AI lama yang tidak digunakan
serta repositorinya telah dialih keluar.

Model permulaan yang disyorkan ialah **Qwen 2.5 0.5B**, varian CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (kira-kira 822 MB dalam katalog).
Model ini tidak memerlukan penyedia pelaksanaan GPU. Model kecil lain yang disokong dan telah dicache
boleh dipilih secara jelas. Pemasangan model dan masa jalan memerlukan akses rangkaian;
gesaan dan inferens kekal setempat. Foundry Local mungkin masih mengeluarkan diagnostik masa jalan yang minimum
walaupun telemetri yang tidak penting telah dinyahdayakan.

Jalankan arahan berikut daripada direktori sampel ini.

## Bina dan uji Java

```powershell
mvn clean verify
```

Ujian kontrak HTTP memulakan pelayan gelung balik sementara dan menguji
OpenAI Java SDK yang sebenar. Ujian ini meliputi pensirian permintaan, penemuan model, pemilihan model secara jelas, senarai model yang kabur atau cacat, kegagalan HTTP, respons kosong,
URL setempat sahaja dan penyebaran kegagalan baris arahan. Ujian ini tidak memerlukan model atau
akses rangkaian selain pemasangan kebergantungan Maven. Ujian langsung adalah pilihan.
Ujian langsung adalah pilihan.

## Mulakan model setempat

### Disyorkan: pelayan SDK yang dipinkan

Tiada Foundry Local Java SDK asli. Pembantu Node.js yang ringkas mengehos pelayan REST
SDK rasmi; aplikasi dan permintaan sembang kekal dalam Java.

Pasang kebergantungan masa jalan yang dipinkan:

```powershell
npm ci
```

Jika Windows x64 tidak dapat mencapai NuGet semasa pemasangan asli SDK, gunakan kaedah sandaran yang disediakan.
Kaedah ini memuat turun arkib masa jalan GitHub rasmi yang sepadan, mengesahkan
digest SHA-256 keluaran, dan meletakkan DLL-nya di sebelah tambahan asli. Kaedah ini tidak
menyahdayakan pengesahan TLS, memerlukan keizinan pentadbir atau mengubah suai kod sumber SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Senaraikan model yang sudah dicache pada mesin ini:

```powershell
npm run start:foundry -- --list
```

Pada kali pertama dijalankan, benarkan muat turun model CPU kecil secara jelas:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Pada larian seterusnya, abaikan `--download` untuk mewajibkan penggunaan model yang dicache:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Pembantu ini mengutamakan model dicache yang sepadan, menerima alias atau ID varian yang tepat,
dan menolak model yang tiada melainkan `--download` dibekalkan. Pembantu ini hanya mendaftarkan penyedia pelaksanaan
model yang dipilih apabila diperlukan. Varian GPU yang dicache mungkin
masih memerlukan pakej penyedia pelaksanaan dan pemacu yang serasi.

Jika port 5273 sedang digunakan, berikan `--port 0` untuk port yang tersedia. Pembantu akan memaparkan
`FOUNDRY_LOCAL_BASE_URL`, `FOUNDRY_LOCAL_MODEL` ID yang tepat serta PID apabila sedia.
Gunakan titik akhir yang dipaparkan dalam Java. Biarkan terminal ini terbuka semasa menjalankan Java;
**Ctrl+C** menghentikan pelayan REST dan melepaskan model.

Cache lalai ialah `~/.foundry/cache/models`. Tetapkan `FOUNDRY_LOCAL_CACHE_DIR` untuk menggunakan cache sedia ada yang
berbeza. Log dan keadaan pembantu ditulis di bawah direktori sampel ini.
`target/foundry-local` Hentikan pembantu sebelum menjalankan `mvn clean`.

### Pilihan: Foundry Local CLI

CLI dan SDK mempunyai keluaran berasingan: CLI **0.10.3** menyertakan SDK **1.2.4**;
pembantu di atas menggunakan SDK **2.0.1**. Memasang CLI terkini tidak memasang
SDK bahasa terkini. Lihat [nota keluaran CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Pada Windows, gunakan arahan pemasangan untuk pengguna semasa jika CLI tiada:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Atau naik taraf pemasangan sedia ada:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x menggantikan arahan lama `foundry service` dengan arahan `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` memerlukan model yang telah dimuat turun. Semak `foundry model --help` untuk
arahan muat turun. Gunakan titik akhir sebenar daripada output status; jika tidak, CLI
menggunakan port yang ditetapkan secara automatik. Jangan mulakan CLI dan pembantu SDK
pada port yang sama. Setelah selesai:

```powershell
foundry server stop
```

## Jalankan aplikasi Java

Dalam terminal kedua, tetapkan titik akhir dan ID model tepat yang dipaparkan oleh pelayan anda:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Atau jalankan aplikasi yang telah dipakejkan:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Titik masuk Java tunggal ialah `com.example.Application`. Ia memaparkan titik akhir yang dipilih,
ID model sebenar, gesaan dan respons yang dijana, kemudian menutup konteks Spring
serta klien HTTP. Inferens yang gagal atau teks respons yang tiada akan menyebabkan
keluar dengan status gagal, bukannya pemegang tempat yang kelihatan seperti kejayaan.

### Konfigurasi

| Pemboleh ubah persekitaran | Lalai | Tujuan |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Titik akhir HTTP gelung balik, termasuk `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Kosong | ID model tepat; jika tidak, pilih model tunggal yang diiklankan |
| `FOUNDRY_LOCAL_PROMPT` | Soalan satu ayat tentang model setempat | Gesaan yang dihantar oleh pelaksana konsol |

Argumen Spring yang setara ialah `--foundry.local.base-url=...`,
`--foundry.local.model=...`, dan `--foundry.local.prompt=...`.
Hanya titik akhir HTTP gelung balik diterima. Titik akhir awan/jauh,
kelayakan terbenam, rentetan pertanyaan dan laluan tanpa `/v1` ditolak.

Tetapan model kosong hanya berfungsi apabila `/v1/models` mengiklankan tepat satu model.
Model yang diiklankan tidak semestinya telah dimuatkan. Jika beberapa model diiklankan,
tetapkan ID tepat model yang dimuatkan dan bukannya bergantung pada susunan katalog.

Permintaan menggunakan `temperature=0`, had output 150 token, tamat masa 120 saat dan
tiada percubaan semula automatik. Medan permintaan `max_tokens` itu disengajakan: medan ini
disokong oleh kontrak REST Foundry Local, walaupun OpenAI Java menandakan
medan tersebut sebagai lapuk untuk model awan yang lebih baharu. Identiti model diperoleh daripada konfigurasi atau
penemuan, bukan daripada dakwaan model itu sendiri tentang identitinya.

## Pengesahan langsung

Dengan pelayan setempat sedang berjalan, jalankan semua ujian termasuk ujian langsung pilihan.
Gantikan port titik akhir dengan nilai yang dipaparkan oleh pelayan anda. Letakkan sifat Maven bertitik
dalam tanda petik dalam PowerShell:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Ujian langsung memanggil `Application.main`, memberikan fakta "Ibu negara
Perancis ialah Paris," meminta nama bandar itu, dan mengesahkan bahawa teks sebenar yang dijana ialah
`Paris`. Ujian ini menyemak hasil semantik, bukan sekadar status HTTP yang berjaya.

Ini ialah pemeriksaan penyepaduan, bukannya penanda aras ketepatan. Semasa pengesahan, model
0.5B ini menjawab gesaan berasingan "2 + 2" dengan `3` melalui Java dan REST
secara langsung. Jangan bergantung padanya untuk pengiraan atau ketepatan fakta tanpa
pengesahan bebas; gunakan alat deterministik untuk pengiraan.

## Penyelesaian masalah

| Gejala | Semakan |
| --- | --- |
| Sambungan ditolak | Tunggu mesej sedia; gunakan port dan `/v1` laluan yang dipaparkan. |
| Beberapa model diiklankan | Tetapkan `FOUNDRY_LOCAL_MODEL` kepada ID tepat model yang dimuatkan. |
| Model tiada | Gunakan `--list`, atau benarkan muat turun secara jelas dengan `--download`. |
| Penyedia GPU gagal atau tersekat | Gunakan model CPU kecil. Model GPU yang dicache masih memerlukan penyedianya. |
| CLI masih `initializing` | Baca `foundry server logs --lines 80`; hentikan daemon dan gunakan pembantu SDK. |
| TLS NuGet/kegagalan muat turun | Baiki akses rangkaian atau gunakan kaedah sandaran Windows x64 yang disahkan di atas. Jangan nyahdayakan TLS. |
| Port sedang digunakan | Gunakan `--port 0` dan konfigurasikan Java dengan titik akhir yang dipaparkan. |
| Tiada pilihan atau teks kosong | Aplikasi sengaja gagal; periksa log model dan masa jalan. |

## Sumber dan rujukan

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): pelaksana Spring Boot sekali jalan.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): penemuan bertip dan pelengkapan sembang setempat.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): ujian kontrak HTTP, pelaksana dan ujian langsung.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): pelayan REST SDK rasmi dengan pemilihan model dicache dan pembersihan.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): kaedah sandaran masa jalan asli Windows x64 yang disahkan.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), dan [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): konfigurasi dan kebergantungan.
- [Penyepaduan REST Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Keluaran Foundry Local 2.0.1 dan nota migrasi](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Bab 04: Sampel praktikal](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->