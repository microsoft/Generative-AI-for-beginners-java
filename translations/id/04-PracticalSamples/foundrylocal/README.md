# Tutorial Spring Boot Foundry Local

Jalankan model bahasa kecil di komputer Anda sendiri dan panggil endpoint
REST yang kompatibel dengan OpenAI dari aplikasi konsol Java. Tidak ada deployment Azure, login Azure,
kunci API cloud, atau inferensi cloud yang digunakan. **GPT-5.6 Luna hanya tersedia di Azure; jangan
mengonfigurasikannya sebagai model Foundry Local.**

## Versi dan prasyarat

| Komponen | Versi |
| --- | --- |
| Java | 21 atau lebih baru |
| Maven | 3.6.3 atau lebih baru |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (server REST lokal) | 2.0.1 |
| Node.js (server REST lokal) | 20 atau lebih baru |
| Foundry Local CLI (rilis terpisah yang opsional) | pratinjau 0.10.3 |

Spring Boot mengelola versi Spring Framework, Jackson, JUnit, dan plugin Maven.
Contoh ini menggunakan OpenAI Java SDK secara langsung, bukan Spring AI. Properti
milestone Spring AI dan repositori lama yang tidak digunakan telah dihapus.

Model starter yang direkomendasikan adalah **Qwen 2.5 0.5B**, varian CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (sekitar 822 MB dalam katalog).
Model ini tidak mengharuskan penggunaan penyedia eksekusi GPU. Model kecil lain yang didukung dan telah disimpan dalam cache
dapat dipilih secara eksplisit. Instalasi model dan runtime memerlukan akses jaringan;
prompt dan inferensi tetap lokal. Foundry Local mungkin tetap mengeluarkan diagnostik runtime minimal
meskipun telemetri nonesensial dinonaktifkan.

Jalankan perintah berikut dari direktori contoh ini.

## Bangun dan uji Java

```powershell
mvn clean verify
```

Pengujian kontrak HTTP memulai server loopback sementara dan menguji
OpenAI Java SDK yang sebenarnya. Pengujian ini mencakup serialisasi permintaan, penemuan model, pemilihan model secara eksplisit,
daftar model yang ambigu atau cacat, kegagalan HTTP, respons kosong, URL lokal saja,
dan propagasi kegagalan baris perintah. Pengujian tidak memerlukan model atau
akses jaringan selain untuk menginstal dependensi Maven. Pengujian langsung bersifat opsional.

## Mulai model lokal

### Disarankan: server SDK yang versinya dikunci

Tidak ada SDK Java Foundry Local native. Helper Node.js kecil ini menyediakan
server REST SDK resmi; aplikasi dan permintaan chat tetap menggunakan Java.

Instal dependensi runtime yang versinya dikunci:

```powershell
npm ci
```

Jika Windows x64 tidak dapat mengakses NuGet selama instalasi native SDK, gunakan
fallback yang disediakan. Fallback ini mengunduh arsip runtime GitHub resmi yang sesuai, memeriksa
digest SHA-256 rilis tersebut, dan menempatkan DLL-nya di samping addon native. Fallback ini tidak
menonaktifkan validasi TLS, memerlukan hak istimewa, atau mengubah kode sumber SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Tampilkan daftar model yang sudah tersimpan dalam cache di komputer ini:

```powershell
npm run start:foundry -- --list
```

Pada penggunaan pertama, izinkan pengunduhan model CPU kecil secara eksplisit:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Pada penggunaan berikutnya, hilangkan `--download` agar hanya model yang tersimpan dalam cache yang digunakan:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Helper ini mengutamakan model tersimpan dalam cache yang cocok, menerima alias atau ID varian yang tepat,
dan menolak model yang tidak ditemukan kecuali `--download` disertakan. Helper hanya mendaftarkan
penyedia eksekusi model terpilih jika diperlukan. Varian GPU yang tersimpan dalam cache mungkin
tetap memerlukan paket penyedia eksekusi dan driver yang kompatibel.

Jika port 5273 sedang digunakan, berikan `--port 0` untuk menggunakan port yang tersedia. Saat siap, helper akan mencetak
`FOUNDRY_LOCAL_BASE_URL`, `FOUNDRY_LOCAL_MODEL` ID yang tepat, dan PID-nya.
Gunakan endpoint yang dicetak di Java. Biarkan terminal ini tetap terbuka saat menjalankan Java;
**Ctrl+C** menghentikan server REST dan membebaskan model.

Cache default berada di `~/.foundry/cache/models`. Tetapkan `FOUNDRY_LOCAL_CACHE_DIR` untuk menggunakan cache lain yang
sudah ada. Log dan status helper ditulis di direktori contoh ini. Hentikan helper sebelum menjalankan
`target/foundry-local` jalankan `mvn clean`.

### Opsional: Foundry Local CLI

CLI dan SDK memiliki rilis terpisah: CLI **0.10.3** menyertakan SDK **1.2.4**;
helper di atas menggunakan SDK **2.0.1**. Menginstal CLI terbaru tidak memasang SDK bahasa
terbaru. Lihat [catatan rilis CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Di Windows, gunakan perintah instalasi untuk pengguna saat ini jika CLI belum tersedia:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Atau perbarui instalasi yang sudah ada:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x menggantikan perintah lama `foundry service` dengan `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` memerlukan model yang sudah diunduh. Periksa `foundry model --help` untuk melihat perintah
pengunduhan. Gunakan endpoint sebenarnya dari keluaran status; jika tidak, CLI
menggunakan port yang ditetapkan secara otomatis. Jangan jalankan CLI dan helper SDK
pada port yang sama. Setelah selesai:

```powershell
foundry server stop
```

## Jalankan aplikasi Java

Di terminal kedua, tetapkan endpoint dan ID model persis seperti yang dicetak oleh server Anda:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Atau jalankan aplikasi yang telah dipaketkan:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Satu-satunya entry point Java adalah `com.example.Application`. Program ini mencetak endpoint yang dipilih,
ID model sebenarnya, prompt, dan respons yang dihasilkan, lalu menutup konteks Spring
serta klien HTTP-nya. Inferensi yang gagal atau teks respons yang tidak tersedia akan menghasilkan
status keluar gagal, bukan placeholder yang tampak seperti keberhasilan.

### Konfigurasi

| Variabel lingkungan | Default | Tujuan |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Endpoint HTTP loopback, termasuk `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Kosong | ID model persis; jika tidak, pilih satu-satunya model yang diumumkan |
| `FOUNDRY_LOCAL_PROMPT` | Pertanyaan satu kalimat tentang model lokal | Prompt yang dikirim oleh runner konsol |

Argumen Spring yang setara adalah `--foundry.local.base-url=...`,
`--foundry.local.model=...`, dan `--foundry.local.prompt=...`.
Hanya endpoint HTTP loopback yang diterima. Endpoint cloud/jarak jauh, kredensial tertanam,
string kueri, dan path tanpa `/v1` akan ditolak.

Pengaturan model kosong hanya berfungsi jika `/v1/models` mengumumkan tepat satu model.
Model yang diumumkan belum tentu sudah dimuat. Jika beberapa model diumumkan,
tetapkan ID persis model yang dimuat alih-alih mengandalkan urutan katalog.

Permintaan menggunakan `temperature=0`, batas keluaran 150 token, batas waktu 120 detik, dan
tanpa percobaan ulang otomatis. Kolom permintaan `max_tokens` disengaja: kolom ini
didukung oleh kontrak REST Foundry Local, meskipun OpenAI Java sudah tidak merekomendasikan
kolom tersebut untuk model cloud yang lebih baru. Identitas model berasal dari konfigurasi atau
penemuan, bukan dari klaim model tentang dirinya sendiri.

## Validasi langsung

Dengan server lokal berjalan, jalankan semua pengujian, termasuk pengujian langsung opsional.
Ganti port endpoint dengan nilai yang dicetak oleh server Anda. Beri tanda kutip pada properti Maven bertitik
di PowerShell:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Pengujian langsung memanggil `Application.main`, memberikan fakta "Ibu kota
Prancis adalah Paris," menanyakan nama kotanya, dan memastikan teks yang dihasilkan benar-benar
`Paris`. Pengujian ini memeriksa hasil semantik, bukan sekadar status HTTP yang berhasil.

Ini adalah pemeriksaan integrasi, bukan tolok ukur akurasi. Saat validasi, model
0.5B ini menjawab prompt terpisah "2 + 2" dengan `3` melalui Java maupun REST
secara langsung. Jangan mengandalkannya untuk aritmetika atau akurasi faktual tanpa
verifikasi independen; gunakan alat deterministik untuk perhitungan.

## Pemecahan masalah

| Gejala | Pemeriksaan |
| --- | --- |
| Koneksi ditolak | Tunggu pesan siap; gunakan port dan `/v1` path yang dicetak. |
| Beberapa model diumumkan | Tetapkan `FOUNDRY_LOCAL_MODEL` ke ID persis model yang dimuat. |
| Model tidak ditemukan | Gunakan `--list`, atau izinkan pengunduhan secara eksplisit dengan `--download`. |
| Penyedia GPU gagal atau macet | Gunakan model CPU kecil. Model GPU yang tersimpan dalam cache tetap memerlukan penyedianya. |
| CLI masih `initializing` | Baca `foundry server logs --lines 80`; hentikan daemon dan gunakan helper SDK. |
| TLS NuGet/pengunduhan gagal | Perbaiki akses jaringan atau gunakan fallback Windows x64 terverifikasi di atas. Jangan nonaktifkan TLS. |
| Port sedang digunakan | Gunakan `--port 0` dan konfigurasikan Java dengan endpoint yang dicetak. |
| Tidak ada pilihan atau teks kosong | Aplikasi sengaja gagal; periksa log model dan runtime. |

## Sumber dan referensi

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): runner Spring Boot sekali jalan.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): penemuan bertipe dan penyelesaian chat lokal.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): kontrak HTTP, runner, dan pengujian langsung.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): server REST SDK resmi dengan pemilihan model dalam cache dan pembersihan.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): fallback runtime native Windows x64 terverifikasi.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), dan [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): konfigurasi dan dependensi.
- [Integrasi REST Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Rilis Foundry Local 2.0.1 dan catatan migrasi](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Bab 04: Contoh praktis](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->