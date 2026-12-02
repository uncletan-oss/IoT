# IoT

## Lab Rangkai Arduino

Simulator Arduino berbasis web untuk belajar merakit komponen di breadboard, menulis kode Arduino (C/C++), dan menjalankannya langsung di browser. Tidak perlu instalasi atau server: semuanya ada dalam satu file statis, [`arduino-simulator/index.html`](arduino-simulator/index.html).

### Fitur

- 67 komponen di 7 kategori, termasuk NeoPixel (strip & cincin), 7-segment 4 digit TM1637, matriks LED 8×8 MAX7219, keypad 4×4, joystick, motor stepper 28BYJ-48, kunci solenoid, pompa, motor getar, sensor detak jantung, hujan, ketinggian air, UV, MQ-135, NTC, Sharp IR, Hall, reed pintu, modul catu daya MB102, dan breadboard mini. Pustaka Adafruit_NeoPixel, TM1637Display, LedControl, dan Stepper ikut didukung.
- Breadboard dengan sambungan seperti aslinya (kolom a–e, f–j, dan rel + / −). Arahkan kursor ke pin untuk melihat semua titik yang tersambung.
- Kode Arduino asli dengan Serial Monitor, serta dukungan `Servo`, `LiquidCrystal_I2C`, `DHT`, `tone`, `pulseIn`, dan `millis`.
- Tampilan 3D interaktif (Three.js): putar, geser, dan zoom rangkaian; LED menyala bercahaya, tombol 3D bisa ditekan, dan LCD/7-segment ikut hidup saat simulasi berjalan.
- Suara buzzer lewat Web Audio, serta gulir mouse di atas sensor untuk mengubah nilainya saat simulasi berjalan.
- Pemeriksa rangkaian: LED tanpa resistor, korsleting, modul belum dapat daya, dan pin mengambang.
- 29 contoh proyek. Tiga berlabel *Komponen baru* / *Alat bantu harian*: monitor detak jantung dengan cincin NeoPixel, pintu pintar (keypad + kunci solenoid + matriks LED), dan jemuran otomatis anti hujan (sensor hujan + UV + stepper). Dua berlabel *Inklusif*: rumah ramah tunarungu (bunyi jadi cahaya, getaran, dan tulisan) dan papan bicara untuk tuna wicara (12 kalimat + mode darurat). Satu *Alat bantu harian*: penjaga kompor lupa dimatikan (servo memutar kenop gas). Sepuluh berlabel *Out of the box*: ETLE mini (ukur kecepatan, deteksi terobos merah, catatan e-tilang), lift 3 lantai dengan algoritma SCAN, pemancar-penerima kode Morse dua arah, timer Pomodoro dengan jarum servo, penghitung pengunjung dua arah (sensor IR) dengan batas kapasitas, theremin ultrasonik (musik tanpa sentuhan), kunci ketukan rahasia, penjaga mata anak (aturan 20-20-20), game refleks, dan tanaman yang bisa curhat. Empat lainnya berlabel *Ide baru*:
  - Zebra cross cerdas untuk lansia
  - Persimpangan adaptif + prioritas ambulans
  - Peringatan dini banjir + pintu air
  - Brankas kombinasi dengan dial putar
  - Lampu lalu lintas + tombol penyeberang, persimpangan pintar 2 arah, sensor parkir, lampu tidur otomatis, palang parkir, penghitung 7-segment, monitor suhu + kipas, alarm PIR, dan LED berkedip.

Simulasi memakai model logika sederhana (HIGH, LOW, PWM, tegangan modul), bukan perhitungan arus yang presisi. Cocok untuk belajar merakit dan memprogram. Tetap uji rangkaian di perangkat asli sebelum dipakai sungguhan.

### Menjalankan secara lokal

Buka `arduino-simulator/index.html` langsung di browser, atau jalankan server statis:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000/
```

### Publikasi dengan GitHub Pages

1. Buka **Settings → Pages** di repositori ini.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Setelah beberapa menit, simulator tersedia di `https://uncletan-oss.github.io/IoT/` (halaman utama langsung membuka simulator).

File `.nojekyll` sudah disertakan agar GitHub Pages menyajikan file apa adanya.
