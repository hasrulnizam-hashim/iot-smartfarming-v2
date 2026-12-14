# ZERO TO IoT HERO

**FROM PROMPT TO PROTOTYPE**  
AI-Powered Smart Farming Using Vibe Coding

**NOTA PELAJAR · V2.0B-T · Transistor Edition**  
TVETMARA Petaling Jaya | 6 jam | Beginner / Zero Basic | 35 peserta

![Gambaran keseluruhan projek](../assets/system-overview.svg)

> **Misi anda:** bina sistem penyiraman tanaman yang membaca kelembapan tanah, menunjukkan data pada OLED, mengawal pam secara automatik dan menghantar telemetry ke dashboard. AI membantu menulis coding; anda bertanggungjawab menguji hasilnya.

Nama: ____________________________  
Student ID: ____________  Kumpulan: ____________  Tarikh: ____________

**Status bahan:** reka bentuk untuk commissioning oleh trainer, belum lulus pengujian fizikal. Lab 4 dan 5 menggunakan litar transistor, bukan sambungan terus GPIO ke relay. Jika trainer belum meluluskan hardware, gunakan Wokwi atau demonstrasi tanpa pam.

## Peta pembelajaran

| Tahap | Hasil projek |
|---|---|
| Lab 1 | Program ESP32 pertama |
| Lab 2 | Soil moisture reading dan calibration |
| Lab 3 | Paparan OLED |
| Lab 4 | Automatic irrigation |
| Lab 5 | IoT monitoring dengan MQTT |
| Lab 6 | Innovation challenge |
| Lab 7 | Industrial IoT exposure |

# 01 · Kenali elektronik, IoT dan AI

**Input → Process → Output.** Sensor ialah input: ia mengesan perubahan tanah. ESP32 ialah process: membaca dan membuat keputusan. OLED, relay dan pam ialah output. IoT menambah komunikasi rangkaian agar data boleh dipantau dari peranti lain.

| Istilah | Maksud mudah |
|---|---|
| Voltage (V) | Beza keupayaan elektrik yang membolehkan arus mengalir |
| Current (A) | Kadar aliran cas elektrik |
| GND | Titik rujukan elektrik dan laluan pulang arus |
| GPIO | Pin input atau output yang dikawal program |
| ADC | Menukar signal analog kepada nilai digital |
| I2C | Komunikasi dua signal SDA dan SCL antara peranti |
| Relay | Suis elektrik yang membuka atau menutup litar beban |
| Transistor | Komponen elektronik yang boleh bertindak sebagai suis |
| MQTT | Protokol publish/subscribe untuk pertukaran mesej IoT |

## Apa itu Vibe Coding?

![Proses Vibe Coding](../assets/vibe-cycle.svg)

Gunakan AI untuk menghasilkan kod daripada arahan bahasa biasa. Jangan berhenti selepas kod berjaya dihasilkan: semak GPIO, library, bekalan, keselamatan dan bukti bahawa fungsi yang diminta benar-benar berlaku.

**PICAS — formula membina prompt**

| Huruf | Maksud | Contoh |
|---|---|---|
| P | Problem | Tanah tanaman terlalu kering |
| I | Input | Sensor analog pada GPIO34 |
| C | Condition | Moisture <35% |
| A | Action | Pam ON maksimum 3 saat nominal |
| S | Specification | ESP32, library, wiring dan safety lock |

> **Peraturan:** jangan berikan kata laluan sebenar kepada AI. Minta AI menerangkan kod, bukan sekadar memberi kod. Simpan versi setiap lab.

# 02 · Hardware dan keselamatan

| Personal kit (seorang) | Fungsi |
|---|---|
| ESP32 NodeMCU Type-C 30-pin + expansion board 30-pin | Controller dan sambungan S-V-G |
| Capacitive soil moisture sensor | Mengukur perubahan kelembapan relatif |
| OLED 0.96 inci 128×64 I2C | Paparan status |
| Relay 5V SRD-05VDC-SL-C | Suis kuasa pam |
| Mini submersible pump 3–5V + tiub 1 m | Menyalurkan air |
| Jumper F/F, M/F, USB Type-C | Sambungan dan upload |
| Adapter 5V 2A | Kuasa relay dan pam (sahkan arus sebenar) |

**Hardware sebenar:** rujuk unit expansion board dan relay yang dibekalkan oleh pengajar.

*Foto hardware yang dibekalkan oleh pengajar. Label relay: GND, IN1, VCC. Terminal NO–COM–NC mengikut orientasi foto asal.*

## Standard sambungan

| Signal | Pin ESP32 | Bekalan |
|---|---|---|
| Soil sensor AOUT | D34 / GPIO34 | 3.3V |
| OLED SDA / SCL | D21 / D22 | 3.3V |
| Transistor base melalui 1kΩ | D26 / GPIO26 | Interface relay 5V |

> **SAFETY GATE:** putuskan kuasa sebelum wiring. Tetapkan jumper expansion board V ke 3.3V dan trainer mesti mengukur rail S-V-G serta I2C. Relay tidak serasi dengan signal GPIO 3.3V secara terus. Jangan gunakan DC barrel jack board dengan adapter 5V. ESP32 menggunakan USB laptop; relay dan pam menggunakan adapter 5V yang berasingan. Kongsi GND, bukan rail +5V. Jangan kendalikan 240VAC.

# 03 · Persediaan Arduino IDE dan Wokwi

## Hardware workflow

1. Trainer menyediakan Arduino IDE, board package ESP32, driver CH340 jika perlu, Adafruit GFX, Adafruit SSD1306 dan PubSubClient.
2. Sambungkan ESP32 melalui USB data cable. Pilih board ESP32 klasik yang sesuai dan COM port sebenar.
3. Buka sketch baru. Salin coding yang dijana AI. Gunakan **Verify** untuk compile dan **Upload** untuk memindahkan program.
4. Buka Serial Monitor dengan baud rate 115200. Simpan sketch dalam folder mengikut nombor lab.
5. Jika upload gagal, catat error penuh, semak kabel dan port, kemudian minta bantuan AI atau trainer. Jangan mengubah pin secara rawak.

## Simulation workflow

1. Buka [Wokwi ESP32 Simulator](https://wokwi.com/projects/new/esp32).
2. Pilih folder simulasi yang dibekalkan trainer. Salin `sketch.ino`, `diagram.json` dan library daripada lab berkaitan.
3. Start Simulation; uji input dan output. Ambil screenshot sebagai bukti.

**Perbezaan penting:** potentiometer dalam Wokwi menggantikan sensor tanah; relay maya menunjukkan arahan output, bukan aliran air. Simulasi lama menggunakan relay maya Active LOW, manakala hardware V2.0B-T menggunakan GPIO26 HIGH = ON melalui transistor. Jangan upload sketch simulasi kepada kit sebenar.

| Komponen software | Kegunaan |
|---|---|
| Arduino IDE | Edit, compile, upload |
| Serial Monitor | Lihat mesej dan bacaan |
| Wokwi | Uji konsep tanpa perkakasan |
| AI assistant | Generate, explain, debug coding |
| Node-RED Dashboard 2.0 | Papar telemetry IoT |

**Cadangan masa:** 5–10 minit simulasi dalam tempoh lab, bukan tambahan masa. Gunakan Wokwi sebagai alternatif jika hardware belum diluluskan.

# 04 · Lab 1 — My First ESP32 Program

**35 minit · Beginner · Output pertama**

**Matlamat:** menghasilkan program pertama dan melihat mesej setiap 1 saat pada Serial Monitor. Tiada sensor atau relay diperlukan.

## Langkah praktikal

1. Sambungkan ESP32 dengan USB data cable.
2. Masukkan prompt di bawah ke AI. Minta coding penuh dan penerangan.
3. Verify, Upload dan buka Serial Monitor pada 115200 baud.
4. Ubah mesej kepada nama atau Student ID. Tambah kaunter meningkat.

## AI prompt 01

> Saya pelajar beginner. Saya menggunakan ESP32 klasik 30-pin dan Arduino IDE. Buat coding lengkap yang mencetak `Hello Smart Farming!` pada Serial Monitor setiap 1 saat dengan baud rate 115200. Terangkan cara pilih board, COM port, compile, upload dan uji. Berikan kod penuh dalam bahasa mudah.

**Expected output:**

```text
Hello Smart Farming!
Hello Smart Farming!
Hello Smart Farming!
```

| Konsep coding | Fungsi |
|---|---|
| `setup()` | Berjalan sekali selepas startup |
| `loop()` | Berulang selama board beroperasi |
| `Serial.begin(115200)` | Menetapkan komunikasi serial |
| `Serial.println()` | Memaparkan satu baris mesej |

**Mini challenge:** tambah nombor kiraan, nama kumpulan dan mesej projek anda. Minta AI menerangkan perbezaan antara `setup()` dan `loop()`.

**Bukti:** screenshot Serial Monitor, fail `.ino`, prompt asal dan prompt pembaikan. Simulasi Lab 1: gunakan Wokwi dan prompt di atas..

# 05 · Lab 2 — Smart Soil Moisture Sensor

**45 minit · Beginner · Analog input**

Sensor capacitive memberikan signal analog. GPIO34 ialah pin ADC1 ESP32 klasik; pilihan ini membolehkan pembacaan sensor bersama Wi-Fi. Kod rujukan menggunakan ADC 12-bit (0–4095).

| Soil sensor | Expansion board | Warna cadangan |
|---|---|---|
| VCC | 3.3V (rail V selepas diukur) | Merah |
| GND | GND / G | Hitam |
| AOUT | D34 / S | Hijau |

**Langkah:** matikan kuasa → sambung sensor → baca raw setiap saat → catat lima bacaan tanah kering dan lima bacaan tanah basah → masukkan purata sebagai `DRY_RAW` dan `WET_RAW` → uji tanah sederhana lembap. Jangan basahkan bahagian elektronik sensor.

## AI prompt 02

> Upgrade Lab 1. Soil moisture sensor VCC 3.3V, GND dan AOUT GPIO34. Paparkan raw ADC 12-bit setiap 1 saat. Selepas saya beri nilai DRY_RAW dan WET_RAW sebenar, kira moisture relatif 0–100% dengan formula 100*(raw-dry)/(wet-dry), hadkan julat. Calibration tidak sah: CALIBRATE. Status DRY <35%, NORMAL 35–69%, WET ≥70%. Terangkan langkah calibration dan berikan coding penuh.

| Keadaan | Lima bacaan raw | Purata | % |
|---|---|---|---|
| Kering | | | |
| Lembap | | | |
| Basah | | | |

![Skala moisture](../assets/moisture-scale.svg)

Contoh sahaja: dry=3000, wet=1200, raw=2100 → 50%. Nilai sebenar mesti diukur. Ini bukan ukuran volumetric water content (VWC). Dalam reference code, beza calibration sekurang-kurangnya 100 count dan pemeriksaan raw berhampiran rail digunakan sebagai semakan asas, bukan diagnosis lengkap.

**Bukti:** jadual calibration, screenshot Serial Monitor. Simulasi Lab 2: gunakan Wokwi dan prompt di atas..

# 06 · Lab 3 — Smart OLED Display

**40 minit · Basic · I2C dan interface pengguna**

OLED membolehkan status sistem dilihat tanpa laptop. Kekalkan sensor Lab 2; hanya tambah display.

| OLED | ESP32 / expansion board | Warna |
|---|---|---|
| VCC | 3.3V (sahkan I2C VCC) | Merah |
| GND | GND | Hitam |
| SDA | GPIO21 / D21 | Biru |
| SCL | GPIO22 / D22 | Kuning |

![Peta sambungan sensor dan OLED](../assets/sensor-wiring.svg)

**Contoh paparan**

```text
┌─────────────────────┐
│ SMART FARM          │
│                     │
│        48%          │
│ NORMAL              │
│ ████████░░░░░░░░    │
└─────────────────────┘
```

## AI prompt 03

> Upgrade Lab 2 tanpa menukar GPIO atau calibration. Tambah OLED SSD1306 0.96 inci 128×64 I2C, SDA GPIO21, SCL GPIO22, VCC 3.3V dan GND. Gunakan library Adafruit GFX dan Adafruit SSD1306. Mulakan alamat 0x3C; jika gagal, terangkan I2C scanner dan kemungkinan 0x3D. Paparkan SMART FARM, moisture %, status dan progress bar. Kekalkan Serial Monitor dan berikan coding lengkap.

**Semakan:** pasang library, upload, bandingkan OLED dengan Serial Monitor. Jika OLED kosong, semak urutan pin, bekalan, alamat dan kabel. Gunakan I2C scanner dengan bantuan trainer.

**Mini challenge:** reka paparan sendiri tanpa mengubah fungsi sensor. **Bukti:** foto OLED, screenshot dan fail `.ino`. Simulasi Lab 3: gunakan Wokwi dan prompt di atas..

# 07A · Lab 4 — Transistor NPN

**45 minit keseluruhan Lab 4 · Intermediate · Litar kawalan**

Relay sebenar menggunakan coil 5V. Pengujian pengguna menunjukkan signal 3.3V tidak boleh mengendalikannya dengan baik. Trigger Active LOW/HIGH dan floating state masih belum disahkan. **Trainer memilih satu litar selepas ujian 0V dan 5V, bukan berdasarkan tekaan.**

## Litar A — Jika relay Active LOW

![Litar NPN Active LOW](../assets/relay-active-low.svg)

Q1 ialah NPN 2N3904. GPIO26 melalui 1kΩ ke base; 10kΩ base ke GND; emitter ke common GND; collector ke IN1; pull-up 2.2kΩ dari IN1 ke +5V.

| GPIO26 | Q1 | IN1 | Relay |
|---|---|---|---|
| LOW | OFF | HIGH | OFF |
| HIGH | ON | LOW | ON |

> **Nota keselamatan:** litar A hanya untuk relay yang disahkan Active LOW. Trainer menguji input, arus, boot/reset dan keadaan OFF dengan pam dicabut sebelum penggunaan.

**Semak kefahaman:** Mengapakah GPIO26 HIGH menyebabkan IN1 LOW? Apakah fungsi resistor 10kΩ pada base?

# 07B · Lab 4 — Transistor NPN + PNP

## Litar B — Jika relay Active HIGH

![Litar NPN dan PNP Active HIGH](../assets/relay-active-high.svg)

Q1 ialah 2N3904 NPN dan Q2 ialah 2N3906 PNP. Pada GPIO26 LOW, kedua-dua transistor OFF; IN1 ditarik LOW. Pada HIGH, kedua-duanya ON dan IN1 menghampiri 5V. R1=1kΩ, R2/R4=10kΩ, R3/R5=2.2kΩ. Emitter Q2 ke +5V, collector ke IN1; R4 antara base-emitter, R3 ke collector Q1, R5 IN1 ke GND.

**Semak kefahaman:** Apabila GPIO26 LOW, mengapakah IN1 perlu ditarik ke GND?

> **Untuk trainer sahaja:** semak pin E/B/C daripada datasheet transistor sebenar; gunakan 100nF pada bekalan relay. Nilai resistor ialah cadangan permulaan (sasaran arus input modul ≤5mA). Litar mesti lulus ujian input, boot/reset dan power sequencing. Pam dicabut. Rujuk wiring reference daripada trainer..

# 08 · Lab 4 — Automatic Plant Watering

![Laluan kuasa pam](../assets/pump-power.svg)

| Terminal | Sambungan |
|---|---|
| NO (kiri) | Pump + |
| COM (tengah) | Adapter +5V melalui fuse/switch |
| NC (kanan) | Tidak disambung |
| Pump − | Adapter GND |
| Flyback diode | Cathode (jalur) ke pump +, anode ke pump − |

Gunakan diode dan fuse mengikut rating pam dan wayar. Pam bukan dibekalkan daripada GPIO. Dengan trainer, sambung pam hanya selepas interface diluluskan; pam mesti tenggelam dalam air dan elektronik jauh daripada tumpahan.

![Kitaran penyiraman](../assets/pump-timing.svg)

## AI prompt 04

> Upgrade Lab 3 dengan GPIO26 melalui resistor 1kΩ ke transistor NPN Q1 2N3904; jangan sambung terus ke IN1. Trainer memilih litar A/B yang diluluskan. GPIO26 LOW=OFF, HIGH=ON. Gunakan `ARM=false` dan `INTERFACE_VERIFIED=false` lalai, calibration -1 sehingga diisi, startup 2s, threshold 35%, pulse maksimum 3s nominal, cooldown 30s, maksimum 3 percubaan, invalid sensor atau gagal mencapai sasaran: CHECK SYSTEM/OFF sehingga reset selepas semakan. Gunakan millis(), kekalkan OLED dan Serial Monitor. Terangkan wiring, test cases dan pengujian dengan pam dicabut. Berikan coding lengkap.

**Uji:** mula dalam keadaan disarmed → trainer sahkan calibration dan interface → uji relay tanpa pam → hanya selepas lulus, uji pam dalam air → uji tanah kering, normal dan lock. Jangan ubah safety flags untuk mengatasi masalah.

**Had sistem:** command ON bukan feedback air sebenar. Tiada sensor aras air atau flow sensor; jangan tinggalkan pam tanpa pengawasan. Simulasi Lab 4: gunakan Wokwi dan prompt di atas..

# 09 · Lab 5 — IoT Monitoring Dashboard

**55 minit · Intermediate · Wi-Fi, MQTT dan Node-RED**

![MQTT architecture](../assets/mqtt-flow.svg)

**Publish** bermaksud menghantar mesej kepada broker; **subscribe** bermaksud menerima mesej daripada topic. Setiap pelajar menggunakan Student ID unik: `student01` hingga `student35`.

| Parameter | Contoh |
|---|---|
| Broker IP | Diberikan trainer (bukan alamat rekaan) |
| MQTT port | 1883 (LAN latihan, tidak encrypted) |
| Topic | `smartfarm/student01/data` |
| Interval | 5 saat |
| Payload | JSON |

```json
{"student_id":"student01","moisture":28,
 "soil_status":"DRY","pump_command":"ON",
 "system_state":"WATERING"}
```

Jika bacaan invalid, `moisture` ialah `null`. Dashboard memaparkan perintah pam, bukan pengesahan fizikal.

## AI prompt 05

> Upgrade Lab 4 tanpa menukar safety logic dan GPIO. Tambah WiFi.h dan PubSubClient, placeholder credentials dan Student ID unik. Publish JSON student_id, moisture (null jika invalid), soil_status, pump_command, system_state setiap 5s ke smartfarm/studentXX/data. Gunakan unique client ID, FreeRTOS task berasingan dan queue telemetry supaya reconnect tidak menghalang kawalan pam. Kekalkan flags false secara lalai. Berikan kod lengkap dan ujian Wi-Fi loss dengan trainer.

**Aktiviti:** isi konfigurasi secara setempat, upload, pilih ID sendiri pada dashboard trainer; uji data diterima dan putuskan Wi-Fi secara terkawal. Sistem tempatan mesti terus beroperasi. Jangan dedahkan credentials kepada AI atau GitHub.

**Bukti:** screenshot dashboard dan catatan ujian offline. Simulasi Lab 5: gunakan Wokwi dan prompt di atas. (MQTT sebenar dinyahaktif secara lalai; Serial Monitor menunjukkan JSON).

# 10 · Lab 6 — Smart Farming Innovation Challenge

**45 minit · Application · Reka bentuk dan penyelesaian masalah**

Seorang pekebun sering terlupa menyiram tanaman. Sistem sedia ada perlu ditambah baik tanpa menjejaskan keselamatan. Pilih satu cabaran, gunakan PICAS, buat perubahan kecil dan buktikan ia berfungsi.

| Cabaran | Idea | Bukti |
|---|---|---|
| A — Smart Chili | Profil threshold penyiraman | Uji 35% berbanding 40% |
| B — Water Saving | Kira tempoh arahan pam ON | Catat masa sebelum/selepas |
| C — Holiday Plant Care | Kekalkan local automation apabila offline | Uji disconnect/reconnect (diawasi) |
| D — Smart UI | Paparan OLED lebih mudah difahami | Foto paparan baharu |
| E — Agriculture Analysis | Banding data moisture sebelum/selepas siram | Jadual atau graf |

**Prompt builder**

> Masalah saya: ______. Input: ______. Condition: ______. Action: ______. Specification: ESP32 30-pin, pin kekal, safety flags dan had pam tidak berubah. Upgrade kod Lab 5 dengan satu fungsi ini. Berikan kod lengkap, perubahan yang dibuat dan dua test cases. Jangan tambah kawalan pam jauh atau memintas safety lock.

| Rekod | Catatan pelajar |
|---|---|
| Cabaran dipilih | |
| Fungsi baharu | |
| Prompt yang digunakan | |
| Ujian 1 (expected / actual) | |
| Ujian 2 (expected / actual) | |
| Penambahbaikan selepas ujian | |

**Bukti:** satu demo fungsi yang boleh diulang. Jika masa terhad, pilih paparan OLED. Simulasi Lab 6: gunakan Wokwi dan prompt di atas..

# 11 · Lab 7 — Industrial IoT Exposure

**35 minit termasuk post-test dan semakan bukti · Trainer-led demo**

![Architecture industrial](../assets/industrial-flow.svg)

| Peralatan industri dikongsi | Fungsi |
|---|---|
| Dragino LPS8v2 (1) | Gateway LoRaWAN AS923 |
| Dragino RS485-LN (3) | Membaca peralatan Modbus dan menghantar melalui LoRaWAN |
| IRIV PiControl CM5 (1) | Hos aplikasi, MQTT dan Node-RED |
| Waveshare 8DI + 8DO (3) | Input/output digital Modbus RTU |
| TTL-to-RS485 (3) | Penyesuai signal UART kepada RS485 |

**Tiga demonstrasi:** A — ESP32 melalui TTL-to-RS485 kepada Modbus I/O; B — Modbus I/O kepada RS485-LN dan gateway LoRaWAN; C — paparan telemetry di IRIV CM5. Setiap demo menggunakan konfigurasi sebenar yang disediakan trainer. Jangan sambungkan dua Modbus master pada bus yang sama.

| Teknologi | Kegunaan |
|---|---|
| Wi-Fi/MQTT | Local IP network dan telemetry |
| RS485/Modbus RTU | Komunikasi peralatan berwayar |
| LoRaWAN | Mesej radio jarak lebih jauh dan kadar data rendah |

## AI prompt 07

> Terangkan beza Wi-Fi/MQTT, Modbus RTU dan LoRaWAN kepada beginner menggunakan smart farming. Lukis laluan data, jelaskan peranan gateway, network server dan broker. Jangan mereka register map; rujuk manual model sebenar.

**Refleksi:** mengapa sensor di kebun jauh mungkin menggunakan LoRaWAN, manakala ESP32 dalam makmal menggunakan Wi-Fi? Apakah fungsi gateway dan broker yang berbeza?

# 12 · Evidence sheet & troubleshooting

| Test case | Expected | Actual / lulus? |
|---|---|---|
| Reset / belum ARM | Pam OFF | |
| Tanah kering | ON ≤3s nominal, OFF ≥30s | |
| Tanah normal/basah | Pam OFF | |
| Tiga percubaan, masih kering | CHECK SYSTEM / OFF | |
| Calibration/bacaan invalid | Pam OFF | |
| Wi-Fi putus | Local control terus berjalan | |
| MQTT kembali | Data ID sendiri diterima | |

## Jika sistem tidak berfungsi

| Masalah | Tindakan atau prompt pembaikan |
|---|---|
| Compile error | Salin error, minta AI jelaskan punca dan beri kod penuh yang dibetulkan. |
| Sensor 0% sepanjang masa | Semak rail 3.3V, GND, raw, pin dan calibration. |
| OLED blank | Semak SDA/SCL, library dan alamat I2C. |
| Relay tidak berfungsi | Putuskan pam; minta trainer semak trigger, transistor dan bekalan. |
| Pam tidak berhenti | Putuskan bekalan pam segera; trainer semak litar dan logic. |
| Dashboard tiada data | Semak Wi-Fi, IP, credentials, topic dan Student ID. |

## Exit ticket

1. Apakah peranan sensor, ESP32, transistor, relay dan pam?
2. Apakah perbezaan antara local automation dan IoT?
3. Apakah prompt yang paling membantu anda?
4. Apakah satu risiko wiring yang dijana AI?
5. Lakarkan dua laluan data: ESP32 → dashboard dan Modbus → LoRaWAN → dashboard.

**Hantar:** fail `.ino`, prompt dan follow-up prompt, screenshot/foto, rekod calibration, test cases, demo, refleksi dan post-test. Semua bukti mesti menunjukkan hasil anda sendiri.