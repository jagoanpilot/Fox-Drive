# 🏍️ FOX R EV Dashboard

Digital dashboard untuk motor listrik **Polytron Fox R**, dirancang dengan tampilan modern bergaya OEM dan dapat digunakan sebagai dashboard/speedometer digital pada perangkat **Android** (smartphone & tablet).

Dashboard ini menggabungkan tampilan informasi kendaraan, data baterai, RPM, temperatur, daya listrik, trip, navigasi peta, serta berbagai mode tampilan yang dapat disesuaikan melalui menu Settings.

Didukung dua jalur komunikasi ke kendaraan:

* **BLE langsung** ke modul Votol / controller
* **WiFi + ESP32 bridge** (access point `VOTOL_Wifi` @ `192.168.4.1`)

# ⬇️ Download

Buka halaman **[Releases](https://github.com/jagoanpilot/Fox-Drive/releases)** pada repositori ini dan unduh APK terbaru.

---

# 🏍️ Main Dashboard (Page 1)

* Digital speedometer hingga **999 km/h**
* RPM motor hingga **1400 RPM**
* Status mode: **P / N / C / D / S / R**
* Brake indicator
* Battery State of Charge (SOC)
* Battery / Motor / Controller temperature
* Voltage, Current, Power
* Energy consumption & regenerative braking information
* EST. RANGE (estimasi jarak tempuh)
* AVAILABLE CAPACITY (kapasitas baterai, Ah)
* Trip distance & Odometer

---

# 🔋 Battery Information (Page 2)

Dashboard menampilkan informasi baterai secara real-time:

* Battery SOC, voltage, current, power
* Battery capacity (sisa & kapasitas penuh)
* Battery temperature
* Minimum / Maximum / Average cell voltage
* Cell voltage difference (delta)
* Battery SOH & cycle count
* Individu tegangan sel **CELL 01 … CELL 23**

> Dashboard dirancang agar data kapasitas baterai dapat dipakai bersama oleh
> beberapa bagian UI (halaman utama dan informasi baterai), dan dapat
> disesuaikan untuk battery pack dengan jumlah cell yang berbeda.

---

# 🔗 JK-BMS Manual Connection (BLE Langsung dari HP) ✨

Dashboard dapat menghubungkan Android **langsung ke JK-BMS** tanpa perantara
ESP32 — melalui tombol **＋** di halaman BATTERY:

* Scan perangkat JK-BMS di sekitar (daftar nama, MAC, RSSI)
* Connect / disconnect manual + auto-reconnect saat koneksi putus
* Support protokol **JK02 biner** (request `0x96` / `0x97`, frame 300 byte)
  dengan fallback ASCII — sama seperti ESP32 bridge
* Chip status BATTERY INFO berubah ✓ saat data mengalir
* **Mode tamu**: tanpa modul Votol, JK-BMS menjadi sumber data utama dashboard
  (kecepatan dari GPS HP)

## ⚡ Dual-Pack: Kapasitas & Jarak Tempuh Bertambah ✨

Data JK-BMS langsung **ditambahkan** ke data baterai ori (bukan menggantikan):

* `EST. RANGE` = estimasi baterai ori + estimasi JK-BMS (satu angka gabungan)
* `AVAILABLE CAPACITY` = `(sisa ori + sisa JK) / (full ori + full JK)`
* Saat JK-BMS putus, nilai otomatis kembali ke baterai ori saja — tanpa
  tampilan yang "bergantian" antar sumber

Halaman BATTERY INFO mendapat section baru **🔌 JK-BMS LANGSUNG** di bawah
grid sel baterai ori, menampilkan data terpisah dari BMS kedua:

* Pack voltage, arus (A), SOC, sisa Ah, kapasitas penuh (Ah), estimasi jarak versi JK
* Cycle count, SOH, suhu T1/T2
* Model + versi hardware/firmware asli BMS
* Min / max / avg / delta tegangan sel
* Tegangan hingga **24 sel** individual

---

# 📶 JK-BMS MAC Change (Terverifikasi End-to-End) ✨

Mengubah MAC address JK-BMS langsung dari menu Settings:

* Via **WiFi modul** — `POST /jk_mac` ke ESP32 bridge dengan polling status
  `queued → testing → saved / failed`
* Via **BLE command** `JKMAC:` dengan ACK dari modul sebagai verifikasi
* **Rollback otomatis** ke MAC lama jika percobaan gagal 3×
* **Antrean offline** di aplikasi bila HP tidak sedang terhubung ke modul
  (dikirim ulang saat koneksi tersedia)
* Sinkron balik MAC aktif dari NVS modul setelah WiFi tersambung

---

# 📡 ESP32 Bridge Integration ✨

Aplikasi dapat koneksi ke access point **`VOTOL_Wifi`** (ESP32, `192.168.4.1`)
dan mengambil data via HTTP + WebSocket (`/ws`):

* Snapshot JK-BMS dari ESP32 (`d.jk`) ditampilkan real-time di dashboard
* **OTA firmware update** modul langsung dari aplikasi (`/update`)
* **RTC time sync** otomatis ke modul (`/settime`)
* Endpoint `/jk_mac` untuk alur ganti MAC BMS

Contoh arsitektur:

```
Motor / Controller
        │
        │ CAN Bus
        ▼
      ESP32 ──── JK-BMS (BLE)
        │
        │ BLE langsung / WiFi hotspot
        ▼
   Android / Tablet
        │
        ▼
  FOX R Dashboard
```

Dashboard HTML/WebView berfungsi sebagai antarmuka pengguna, sedangkan ESP32
menangani komunikasi dengan kendaraan.

---

# ⚡ Power Monitoring

Menampilkan penggunaan daya kendaraan secara real-time:

* **Power OUT** — daya yang digunakan motor/controller ketika kendaraan berjalan
* **Power IN** — daya yang masuk ke baterai ketika charging / regen

Status:

| Kondisi | Status |
|---|---|
| Tidak ada konsumsi/pengisian signifikan | `STANDBY` |
| Kendaraan menggunakan energi | `POWER` |
| Arus masuk ke baterai | `CHARGING` |

---

# 📊 RPM Display

RPM menggunakan skala **0 – 1400 RPM** dengan indikator visual bertahap
(tick bar + animasi flash saat redline):

```
0     200     400     600     800     1000    1200    1400
|------|-------|-------|-------|--------|--------|--------|
```

---

# 🌡️ Temperature Display

Informasi temperatur ditampilkan terpisah agar mudah dibaca, dengan ukuran lebih
kecil dibanding speed/RPM sehingga hierarki informasi tetap jelas:

```
MOTOR        45°C
CONTROLLER   38°C
BATTERY      32°C
```

---

# 🗺️ Navigation & Map (Page 3)

* Halaman peta **OpenStreetMap** dengan posisi real-time dari GPS
* Perencanaan rute dengan **OSRM** — dapat memilih **multi-rute** sebelum
  navigasi (banner pra-rute)
* Chip kecepatan peta: dari modul saat terhubung, dari GPS HP saat mode tamu

---

# 🧭 Modes & Settings

* **Mode orientasi** — layout khusus portrait / landscape (disarankan landscape
  saat dipasang di kendaraan)
* Menu Settings untuk kalibrasi, tampilan, MAC JK-BMS, time sync, dan OTA
* Widget melayang (floating) untuk informasi charging
* Theme / warna dashboard responsif

---

# 📱 Responsive Design & Supported Display

Layout HTML/CSS responsif untuk:

* Smartphone Android
* Tablet Android

Untuk penggunaan pada kendaraan, disarankan menggunakan layar **landscape**.

---

# 🔄 Alur Data

Data kendaraan (Speed, RPM, Voltage, Current, Power, SOC, Temperature, Cell
Voltage, Trip, Odometer) dapat diperbarui dari sumber:

```
ESP32 ──┬── CAN Bus (Votol/controller)
        ├── BLE (JK-BMS)
        └── WiFi ──► Dashboard (HTTP/WebSocket)

HP Android ── BLE ──► Modul Votol / JK-BMS (langsung)
```

---

# 🛠️ Build (Android APK)

```bash
gradlew assembleDebug
```

* Project Android Studio (Gradle) — modul `app/`
* UI sepenuhnya di `app/src/main/assets/index.html` (WebView + JS bridge
  `window.FoxR`)
* Native bridge: `app/src/main/java/id/fox/drive/MainActivity.java`
  (BLE client Votol & JK-BMS, WiFi/HTTP ke ESP32, GPS, OTA)

---

# 📷 Preview

![FOX R Dashboard](dashboard-main.png)
![FOX R Cell Info](dashboard-cell.png)

---

# ⚠️ Disclaimer

Project ini merupakan project dashboard/interface dan **bukan perangkat
keselamatan kendaraan**.

Pastikan data dari CAN Bus, BMS, controller, sensor, dan perangkat lain telah
diverifikasi sebelum digunakan untuk kebutuhan berkendara.

Jangan menggunakan informasi dashboard sebagai satu-satunya sumber untuk
menentukan kondisi keselamatan baterai, motor, controller, atau kendaraan.

---

# 👨‍💻 Project

**FOX R EV Dashboard** — dashboard monitoring dan visualisasi data kendaraan
listrik dengan fokus pada:

Speed • RPM • Battery • Power • Temperature • Trip • Odometer •
Cell Information • JK-BMS Dual Pack • Navigation • Dashboard UI
