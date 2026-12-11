# Self-Balancing Robot (ESP32)

Proyek akhir (Final Project) **Praktikum Sistem Mikroprosesor dan Sistem Tertanam**, Departemen Teknik Komputer, Institut Teknologi Sepuluh Nopember (ITS).

Anggota Kelompok:
| No | Nama | NRP |
| :-: | :--- | :--- |
| 1 | Ilan Hawwari Prasojo | 5024241039 |
| 2 | Dhafin Ardra Madany | 5024241054 |
| 3 | Ihsan Maulana Harjanto | 5024241090  |
  
Repository ini dibuat untuk mencatat proses pembuatan robot *self-balancing* beroda dua dari awal sampai bisa berdiri dan menyeimbangkan diri secara stabil. Semua progres mulai dari daftar komponen, rumus perhitungan, penjelasan algoritma, kode ESP32, desain 3D, sampai foto prototipe fisik akan didokumentasikan bertahap dan ditampilkan langsung di halaman ini.


## Latar Belakang dan Tujuan

### Latar Belakang

Robot beroda dua tidak stabil secara alami. Titik beratnya berada di atas poros roda, sehingga robot berperilaku seperti **pendulum terbalik** (*inverted pendulum*). Ketika badan robot miring sedikit saja dari posisi tegak, gravitasi menarik robot jatuh ke arah kemiringan itu, dan jatuhnya makin cepat seiring bertambahnya sudut. Sistem ini termasuk sistem *open-loop unstable*: tanpa kendali aktif, robot pasti jatuh.

Agar tetap tegak, roda harus digerakkan ke arah miring supaya titik tumpu kembali berada di bawah pusat massa. Koreksi ini harus cepat dan terus-menerus, jadi dibutuhkan sistem kendali umpan balik tertutup (*closed-loop*): sensor membaca sudut kemiringan, mikrokontroler menghitung koreksi, lalu motor menggerakkan roda.

Pada proyek ini, sudut kemiringan dibaca oleh **MPU-6050** (akselerometer dan giroskop) dan digabung dengan *Complementary Filter* untuk meredam *noise* dan *drift*. **ESP32** menjalankan kontrol **PID** pada loop yang cepat dan menghasilkan sinyal PWM untuk **driver L298N** yang menggerakkan dua motor DC.

Beberapa kendala fisik membuat masalah ini tidak sederhana. Gearbox motor DC punya *deadzone* dan *backlash*, driver L298N menimbulkan *drop* tegangan, dan posisi titik berat serta getaran rangka memengaruhi pembacaan sensor. Karena itu proses *tuning* dan penyesuaian mekanik menjadi bagian utama pengerjaan proyek ini.

### Tujuan

1. Merancang dan merakit robot *self-balancing* beroda dua dengan ESP32, MPU-6050, driver L298N, dan dua motor DC.
2. Mengimplementasikan estimasi sudut dengan *Complementary Filter* dan kontrol PID agar robot dapat berdiri dan menyeimbangkan diri.
3. Melakukan *tuning* parameter (Kp, Ki, Kd, filter, dan kompensasi *deadzone*) sampai robot stabil.

### Target Performa

| Parameter | Target |
| :--- | :--- |
| Berdiri seimbang di tempat | Minimal 60 detik tanpa jatuh |
| Jarak tempuh maju | Minimal 3 meter dalam satu lintasan tanpa jatuh |
| Kecepatan berjalan maju | Sekitar 0,15 sampai 0,25 m/s (diukur dari jarak dibagi waktu tempuh) |
| Batas aman kemiringan | Motor dimatikan jika kemiringan melebihi 35° (sebagai pengaman) |

*Catatan: angka target di atas adalah acuan awal. Hasil sebenarnya dibandingkan dengan target ini pada bagian Hasil Pengujian.*

## Struktur Repository

| Folder | Isi | Status |
| :--- | :--- | :--- |
| [`Algorithm/`](./Algorithm) | Alur kerja sistem, flowchart, dan catatan tuning kontrol | Belum diisi |
| [`Code/`](./Code) | Source code ESP32 (pembacaan sensor, filter, PID, dan motor) | Belum diisi |
| [`Image/`](./Image) | Desain 3D rangka, skematik rangkaian, dan blok diagram sistem | Terisi |
| [`References/`](./References) | Datasheet komponen, jurnal, dan bacaan pendukung | Belum diisi |

## Alat dan Bahan

Berikut komponen utama yang dipakai dalam perakitan robot:

| No | Komponen | Fungsi pada Sistem | Harga |
| :-: | :--- | :--- | :-- |
| 1 | **ESP32** | Mikrokontroler utama untuk membaca IMU, menghitung filter sudut serta kontrol PID, dan membangkitkan sinyal PWM ke motor driver. | Rp.87.000 |
| 2 | **MPU-6050** | Sensor IMU 6-axis (akselerometer 3 sumbu dan giroskop 3 sumbu) melalui bus I2C untuk membaca kemiringan dan kecepatan sudut robot. | Rp.31.000 |
| 3 | **Driver Motor L298N** | Driver dual H-Bridge untuk mengatur arah putaran dan kecepatan kedua motor DC berdasarkan sinyal arah dan PWM dari ESP32. | Rp.26.000 |
| 4 | **Motor DC (2 buah)** | Aktuator penggerak kiri dan kanan yang menghasilkan torsi penyeimbang saat robot mulai condong ke depan atau ke belakang. | Rp.20.000 |
| 5 | **Roda (2 buah)** | Terpasang pada poros masing-masing motor DC sebagai tumpuan gerak maju dan mundur robot. | Rp.13.000 |
| 6 | **PCB Dot Matrix (Perfboard)** | Papan rangkaian tempat menyolder jalur daya dan sinyal antar modul supaya koneksi lebih kuat dan tidak gampang lepas saat robot bergetar. | Rp.13.000 |
| 7 | **Modul Step-Down (Buck Converter)** | Penurun tegangan dari baterai ke level tegangan yang aman untuk menyuplai ESP32 dan sensor. | Rp.12.500 |
| 8 | **Saklar (Switch On/Off)** | Saklar daya utama untuk memutus dan menyambungkan suplai baterai ke seluruh rangkaian. | Free |
| 9 | **Baterai 18650 Li-Ion 3.7v** | Sebagai daya utama robot | Rp.27.000 |

*Catatan: spesifikasi sumber baterai, pembagian pin GPIO ESP32, dan skematik final akan ditambahkan setelah tahap perakitan selesai.*

## Rumus dan Dasar Perhitungan

Supaya robot bisa tetap tegak, sistem perlu tahu berapa sudut kemiringannya saat ini secepat mungkin, lalu menggerakkan roda ke arah kemiringan tersebut untuk menjaga titik berat tetap berada di atas poros roda.

### 1. Estimasi Sudut dari Akselerometer (MPU-6050)

Akselerometer membaca komponen percepatan gravitasi pada tiga sumbu ($a_x, a_y, a_z$). Dari data tersebut, sudut kemiringan statis (*pitch*) $\theta_{\text{acc}}$ dalam satuan derajat dihitung dengan fungsi \mathrm{atan2}:

$$\theta_{\text{acc}} = \mathrm{atan2}(a_y,a_z)\times\frac{180}{\pi}$$

*(Penentuan sumbu $a_x, a_y, a_z$ nanti disesuaikan dengan orientasi pemasangan modul MPU-6050 di badan robot.)*

Data akselerometer tidak mengalami pergeseran jangka panjang karena selalu mengacu ke arah gravitasi, tetapi hasilnya gampang terganggu oleh getaran motor dan percepatan gerak maju-mundur robot.

### 2. Perubahan Sudut dari Giroskop (MPU-6050)

Giroskop mengukur kecepatan sudut ($\omega = \dot{\theta}$) dalam satuan $^\circ/\text{s}$ setelah data mentah dikurangi *offset* kalibrasi dan dibagi faktor sensitivitas sensor (misalnya $131\ \text{LSB}/(^\circ/\text{s})$ pada rentang $\pm 250^\circ/\text{s}$):

$$\omega = \frac{\text{gyro}_{\text{raw}} - \text{gyro}_{\text{offset}}}{131}$$

Perubahan sudutnya diintegrasikan tiap selang waktu pencuplikan $\Delta t$:

$$\theta_{\text{gyro}}(t) = \theta(t - \Delta t) + \omega \cdot \Delta t$$

Giroskop sangat responsif untuk gerakan mendadak dan kebal terhadap getaran linier, tetapi hasil integrasinya perlahan akan melenceng (*drift*) kalau dipakai sendirian dalam waktu lama.

### 3. Penggabungan Sensor (*Complementary Filter*)

Untuk menutupi kekurangan masing-masing sensor, keluaran giroskop dan akselerometer digabung menggunakan *Complementary Filter*:

$$\theta(t) = \alpha \cdot \bigl(\theta(t - \Delta t) + \omega \cdot \Delta t\bigr) + (1 - \alpha) \cdot \theta_{\text{acc}}(t)$$

Keterangan:
- $\theta(t)$: estimasi sudut kemiringan robot saat ini (derajat).
- $\Delta t$: waktu siklus loop kendali (detik).
- $\alpha$: bobot kepercayaan terhadap giroskop, umumnya bernilai antara $0{,}96$ sampai $0{,}98$ dengan hubungan terhadap konstanta waktu $\tau$:

$$\alpha = \frac{\tau}{\tau + \Delta t}$$

Nilai $\alpha$ yang mendekati $1$ membuat sistem lebih percaya ke giroskop untuk respons cepat jangka pendek, sambil tetap dikoreksi perlahan oleh akselerometer sebesar $(1 - \alpha)$ supaya tidak mengalami *drift*. Sebagai pembanding saat pengujian nanti, 1D Kalman Filter juga bisa dicoba apabila noise getaran motor cukup besar.

### 4. Model Sederhana Pendulum Terbalik (*Inverted Pendulum*)

Secara mekanis, robot beroda dua berperilaku seperti pendulum terbalik yang bertumpu pada poros roda. Saat badan robot miring sebesar sudut $\theta$ (dalam radian) dari posisi tegak, gaya gravitasi menimbulkan torsi yang menarik robot jatuh:

$$(I + m l^2)\ddot{\theta} - m g l \sin\theta = -m l \ddot{x} \cos\theta$$

Untuk sudut kecil ($\sin\theta \approx \theta$ dan $\cos\theta \approx 1$), persamaannya dapat dilinierkan menjadi:

$$(I + m l^2)\ddot{\theta} - m g l\,\theta = -m l \ddot{x}$$

Keterangan:
- $m$: massa badan robot (kg)
- $l$: jarak pusat massa robot ke poros roda (m)
- $I$: momen inersia badan robot terhadap pusat massanya ($\text{kg}\cdot\text{m}^2$)
- $g$: percepatan gravitasi ($9{,}81\ \text{m/s}^2$)
- $\ddot{x}$: percepatan linier roda (m/s$^2$)

Dari persamaan ini terlihat bahwa jika robot miring ke depan ($\theta > 0$), roda harus segera dipercepat ke depan ($\ddot{x} > 0$) supaya titik tumpu kembali berada di bawah pusat massa.

### 5. Kontroler PID Diskret

Sinyal koreksi kecepatan motor dihitung berdasarkan selisih (*error*) antara sudut target (*setpoint* $\theta_{\text{ref}}$, yaitu titik seimbang mekanis robot di sekitar $0^\circ$) dan sudut estimasi $\theta(t)$:

$$e(t) = \theta_{\text{ref}} - \theta(t)$$

Nilai output PID pada setiap siklus $\Delta t$ dirumuskan sebagai:

$$u(t) = K_p \cdot e(t) + K_i \sum_{k=0}^{t} e(k)\,\Delta t + K_d \cdot \frac{e(t) - e(t - \Delta t)}{\Delta t}$$

Keterangan peran tiap suku:
- **$K_p$ (Proportional):** memberi dorongan awal sebanding dengan seberapa jauh robot miring dari titik tegak.
- **$K_i$ (Integral):** mengoreksi sisa kemiringan kecil yang terus terjadi (*steady-state error*), misalnya akibat titik berat rangka sedikit tidak simetris.
- **$K_d$ (Derivative):** meredam laju jatuh atau osilasi berlebih saat robot bergerak kembali menuju posisi tegak.

Dalam implementasinya ke driver L298N dan motor DC nanti, ada tiga penyesuaian praktis yang perlu diterapkan:
1. **Anti-windup:** membatasi nilai akumulasi integral agar tidak menumpuk berlebihan ketika motor sudah mentok atau robot tertahan.
2. **Kompensasi Deadzone (`PWM_MIN`):** karena adanya gesekan statis gearbox motor DC serta drop tegangan pada transistor L298N, sinyal PWM kecil sering kali belum cukup untuk memutar roda. Nilai $|u(t)|$ yang berada di atas batas toleransi diam akan dinaikkan mulai dari `PWM_MIN` dan dibatasi maksimal sesuai resolusi PWM ESP32 (misalnya `255` pada 8-bit).
3. **Batas Aman Kemiringan (*Fall Cutoff*):** jika $|\theta(t)|$ sudah melewati sudut jatuh tertentu (misalnya $> 40^\circ$), output motor diputus menjadi $0$ supaya roda tidak berputar terus saat robot tergeletak.

### Parameter Sistem Kontrol & Filter (Berdasarkan Kode Aktual)

* **Filter Sensor (MPU-6050):**
  * **Hardware DLPF:** Register `0x1A` diatur ke nilai `3` (bandwidth ~44 Hz) untuk meredam getaran mekanis frekuensi tinggi langsung dari chip IMU.
  * **Complementary Filter:** Koefisien `ALPHA = 0.998` dengan periode pencuplikan `LOOPMS = 2 ms` (500 Hz).
* **Parameter Akhir PID & Kompensasi:**
  * **Setpoint Sudut Keseimbangan (`TGT`):** `-0.8°`
  * **Kp / Ki / Kd:** `166.5` / `0.5` / `1.83` (dengan *low-pass filter* pada suku derivatif `DFILT = 6 ms`)
  * **Deadzone Motor (`MINL` / `MINR`):** PWM `51` (Kiri) dan `54` (Kanan), dengan batas maksimum `MAXL = 215` dan `MAXR = 218` pada frekuensi PWM `20 kHz`.
  * **Velocity Loop & Proteksi:** Penguat *trim* kecepatan otomatis `AUTOT = 2.5` (mencegah robot terus melaju/ramp RPM tanpa encoder), batas kemiringan jatuh `FALL_DEG = 35.0°`, dan pembatas laju perubahan output `OUT_SLEW = 8000/s`.

## Algoritma Sistem

Sistem memanfaatkan arsitektur **dual-core FreeRTOS** pada ESP32 agar komunikasi Wi-Fi/Web Server tidak mengganggu ketepatan waktu (*determinism*) loop kendali keseimbangan:
* **Core 1 (`controlTask`):** Berjalan secara *real-time* setiap `2 ms` (500 Hz) khusus untuk membaca I2C MPU-6050, menghitung filter sudut, menjalankan algoritma PID, kompensasi *velocity loop*, kontrol arah (*yaw*), dan membangkitkan sinyal PWM motor.
* **Core 0 (`loop`):** Menangani *Access Point* Wi-Fi (`kelompok9bsr` di `192.168.4.1`), menyajikan antarmuka web *tuning* dan grafik telemetri, komunikasi Serial, serta penyimpanan profil ke memori NVS (`Preferences`).

## Implementasi Kode

Program utama dijalankan pada ESP32 DevKitC menggunakan arsitektur *dual-core* FreeRTOS agar proses kendali keseimbangan berjalan secara *real-time* tanpa terganggu komunikasi Wi-Fi:

* **`readTilt()`:** Membaca 14-byte data mentah *accelerometer* dan *gyroscope* dari MPU-6050 via I2C (400 kHz), lalu menghitung sudut kemiringan statis (*pitch*) dan kecepatan sudut rotasi.
* **`calibrateGyro()`:** Mengambil 400 sampel saat robot diam tegak untuk menghitung nilai *offset* (*bias*) awal *gyroscope* agar pembacaan sudut tidak bergeser (*drift*).
* **`controlTask()` (Core 1, 500 Hz):** *Loop* kendali utama waktu nyata yang menggabungkan data sensor memakai *Complementary Filter* ($\alpha = 0,998$), mengoreksi pergeseran posisi dengan *velocity loop*, menghitung sinyal kendali **PID** ($K_p=166,5$, $K_i=0,5$, $K_d=1,83$), membatasi lonjakan *output* (*slew limiter*), serta memutus motor otomatis jika robot terjatuh ($> 35^\circ$).
* **`driveMotor()`:** Mengonversi keluaran PID menjadi sinyal arah dan PWM (20 kHz) ke driver L298N, sekaligus menambahkan kompensasi *deadzone* minimum motor kiri (`51`) dan kanan (`54`) dengan zona halus (*soft-start*).
* **`setupWeb()` & `loop()` (Core 0):** Menjalankan *Access Point* Wi-Fi (`kelompok9bsr` di `192.168.4.1`) untuk *tuning* parameter PID secara nirkabel, menampilkan grafik telemetri *real-time* (50 Hz), serta menyimpan profil setelan ke memori internal ESP32 (*Preferences*).

## Skematik Rangkaian dan Blok Diagram

### 1. Skematik Rangkaian (*Full Wiring Schematic*)

Rangkaian menggunakan sumber **2S 18650 (7,4–8,4 V)** yang diproteksi sekring **F1 (3A/5A)** menuju bus daya **L298N (`+12V`)** (dengan kapasitor filter **470 µF**) dan **Buck Converter LM2596** yang diturunkan ke **5,00 V** untuk menyuplai **ESP32 (`5V/VIN`)** serta logika **L298N (`+5V IN`)**. Seluruh jalur negatif dihubungkan pada satu titik **Star Ground** agar arus balik motor tidak mengganggu pembacaan sensor.

![Skematik Rangkaian Robot Self-Balancing](./Image/skemaembed.png)

Ringkasan koneksi pin utama:

| Modul | Pin | Terhubung ke | Keterangan |
| :--- | :--- | :--- | :--- |
| **MPU-6050** | `VCC`, `GND`, `SDA`, `SCL`, `INT` | `ESP32 3V3`, `Star GND`, `GPIO 21`, `GPIO 22`, `GPIO 19` | Bus I2C logika 3,3 V |
| **L298N** | `ENA`, `IN1`, `IN2` | `ESP32 GPIO 25`, `GPIO 26`, `GPIO 27` | Motor kiri (+ resistor *pull-down* 10 kΩ pada `ENA`) |
| **L298N** | `ENB`, `IN3`, `IN4` | `ESP32 GPIO 32`, `GPIO 33`, `GPIO 23` | Motor kanan (+ resistor *pull-down* 10 kΩ pada `ENB`) |
| **Motor TT (2×)** | Terminal Motor | `L298N OUT1–OUT2` (Kiri), `OUT3–OUT4` (Kanan) | Dipasang kapasitor `100 nF` paralel di pin motor |

### 2. Blok Diagram Sistem

Blok diagram berikut menggambarkan aliran daya (input/output suplai) serta umpan balik kendali tertutup antara sensor **MPU-6050**, **ESP32 DevKitC**, **L298N**, dan kedua **Motor TT**:

![Blok Diagram Sistem Robot Self-Balancing](./Image/blok_diagram_bw_embed.png)

## Dokumentasi Model 3D dan Prototipe

**Ini adalah video dokumentasi percobaan component dan wiring awal**

https://github.com/user-attachments/assets/0abb29a2-2ebc-4058-bc44-109c1c594b46

**Ini adalah pembuatan model 3D untuk rangka/case robot**

<img width="1466" height="952" alt="image" src="https://github.com/user-attachments/assets/69454307-437e-4269-b5ba-c7c8f020ec80" />

**Desain 3D Rangka Robot (3 Lantai):**

![Desain 3D Rangka Robot Self-Balancing](./Image/desain%203d%20miring.jpeg)

## Analisa Kendala
Kami asumsikan karena beban robot yang kurang terdistribusi dengan baik, robot menjadi terlalu berat untuk dapat dengan mudah distabilkan oleh roda, juga dengan menggunakan dua servo dengan tingkat kapasitas pwm yang berbeda membuat tuning menjadi cukup sulit karena harus benar benar menentukan titik dimana kedua roda bisa berjalan dan tiddak mendahului satu sama lain

## Video Dokumentasi
Kumpulan video percobaan dapat diakses di link bawah ini:
https://drive.google.com/drive/folders/1GUgiCgqsU1BV8UQ0wihcjyghMWK8t9xw?hl=ID
