# Self-Balancing Robot (ESP32)

Proyek akhir (Final Project) **Praktikum Sistem Mikroprosesor dan Sistem Tertanam**, Departemen Teknik Komputer, Institut Teknologi Sepuluh Nopember (ITS).

- **Nama:** Ilan Hawwari Prasojo
- **NRP:** 5024241039

Repository ini dibuat untuk mencatat proses pembuatan robot *self-balancing* beroda dua dari awal sampai bisa berdiri dan menyeimbangkan diri secara stabil. Semua progres mulai dari daftar komponen, rumus perhitungan, penjelasan algoritma, kode ESP32, desain 3D, sampai foto prototipe fisik akan didokumentasikan bertahap dan ditampilkan langsung di halaman ini.

## Daftar Isi

- [Struktur Repository](#struktur-repository)
- [Alat dan Bahan](#alat-dan-bahan)
- [Rumus dan Dasar Perhitungan](#rumus-dan-dasar-perhitungan)
- [Algoritma Sistem](#algoritma-sistem)
- [Implementasi Kode](#implementasi-kode)
- [Dokumentasi Model 3D dan Prototipe](#dokumentasi-model-3d-dan-prototipe)
- [Referensi](#referensi)

## Struktur Repository

| Folder | Isi | Status |
| :--- | :--- | :--- |
| [`Algorithm/`](./Algorithm) | Alur kerja sistem, flowchart, dan catatan tuning kontrol | Belum diisi |
| [`Code/`](./Code) | Source code ESP32 (pembacaan sensor, filter, PID, dan motor) | Belum diisi |
| [`Image/`](./Image) | Render model 3D, layout rangkaian, dan foto prototipe asli | Belum diisi |
| [`References/`](./References) | Datasheet komponen, jurnal, dan bacaan pendukung | Belum diisi |

## Alat dan Bahan

Berikut komponen utama yang dipakai dalam perakitan robot:

| No | Komponen | Fungsi pada Sistem |
| :-: | :--- | :--- |
| 1 | **ESP32** | Mikrokontroler utama untuk membaca IMU, menghitung filter sudut serta kontrol PID, dan membangkitkan sinyal PWM ke motor driver. |
| 2 | **MPU-6050** | Sensor IMU 6-axis (akselerometer 3 sumbu dan giroskop 3 sumbu) melalui bus I2C untuk membaca kemiringan dan kecepatan sudut robot. |
| 3 | **Driver Motor L298N** | Driver dual H-Bridge untuk mengatur arah putaran dan kecepatan kedua motor DC berdasarkan sinyal arah dan PWM dari ESP32. |
| 4 | **Motor DC (2 buah)** | Aktuator penggerak kiri dan kanan yang menghasilkan torsi penyeimbang saat robot mulai condong ke depan atau ke belakang. |
| 5 | **Roda (2 buah)** | Terpasang pada poros masing-masing motor DC sebagai tumpuan gerak maju dan mundur robot. |
| 6 | **PCB Dot Matrix (Perfboard)** | Papan rangkaian tempat menyolder jalur daya dan sinyal antar modul supaya koneksi lebih kuat dan tidak gampang lepas saat robot bergetar. |
| 7 | **Modul Step-Down (Buck Converter)** | Penurun tegangan dari baterai ke level tegangan yang aman untuk menyuplai ESP32 dan sensor. |
| 8 | **Saklar (Switch On/Off)** | Saklar daya utama untuk memutus dan menyambungkan suplai baterai ke seluruh rangkaian. |

*Catatan: spesifikasi sumber baterai, pembagian pin GPIO ESP32, dan skematik final akan ditambahkan setelah tahap perakitan selesai.*

## Rumus dan Dasar Perhitungan

Supaya robot bisa tetap tegak, sistem perlu tahu berapa sudut kemiringannya saat ini secepat mungkin, lalu menggerakkan roda ke arah kemiringan tersebut untuk menjaga titik berat tetap berada di atas poros roda.

### 1. Estimasi Sudut dari Akselerometer (MPU-6050)

Akselerometer membaca komponen percepatan gravitasi pada tiga sumbu ($a_x, a_y, a_z$). Dari data tersebut, sudut kemiringan statis (*pitch*) $\theta_{\text{acc}}$ dalam satuan derajat dihitung dengan fungsi $\operatorname{atan2}$:

$$\theta_{\text{acc}} = \operatorname{atan2}\left(a_x, \sqrt{a_y^2 + a_z^2}\right) \times \frac{180}{\pi}$$

*(Penentuan sumbu $a_x, a_y, a_z$ nanti disesuaikan dengan orientasi pemasangan modul MPU-6050 di badan robot.)*

Data akselerometer tidak mengalami pergeseran jangka panjang karena selalu mengacu ke arah gravitasi, tetapi hasilnya gampang terganggu oleh getaran motor dan percepatan gerak maju-mundur robot.

### 2. Perubahan Sudut dari Giroskop (MPU-6050)

Giroskop mengukur kecepatan sudut ($\omega = \dot{\theta}$) dalam satuan $^\circ/\text{s}$ setelah data mentah dikurangi *offset* kalibrasi dan dibagi faktor sensitivitas sensor (misalnya $131\ \text{LSB}/(^\circ/\text{s})$ pada rentang $\pm 250^\circ/\text{s}$):

$$\omega = \frac{\text{gyro}_{\text{raw}} - \text{gyro}_{\text{offset}}}{131}$$

Perubahan sudutnya diintegrasikan tiap selang waktu pencuplikan $\Delta t$:

$$\theta_{\text{gyro}}(t) = \theta(t - \Delta t) + \omega \cdot \Delta t$$

Giroskop sangat responsif untuk gerakan mendadak dan kebal terhadap getaran linier, tetapi hasil integrasinya perlahan akan melenceng (*drift*) kalau dipakai sendirian dalam waktu lama.
