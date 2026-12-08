# GARUDA Control - Dashboard Web Robot GARUDA

Dashboard kontrol robot **GARUDA** berbentuk satu file `index.html` (HTML + CSS + JavaScript). Dashboard dipakai di layar HP **landscape**, tanpa scroll, dengan tampilan mirip aplikasi BT Car Control. Dashboard mengirim perintah ke robot lewat **broker MQTT (EMQX Cloud, WebSocket TLS)** dan menampilkan status robot secara real time.

> Dashboard tidak berkomunikasi langsung dengan ESP32. Perintah dikirim ke server (broker MQTT), lalu robot menerima perintah dari server tersebut.

Dashboard ini dipasangkan dengan firmware robot GARUDA (ESP32 + MQTT + Firebase + WiFiManager).

---

## Fitur

- **Kontrol gerak** 8 arah lewat dua pad lingkaran (kiri: maju/mundur, kanan: kiri/kanan), kombinasi dua pad menghasilkan gerak diagonal.
- **Slider vertikal** untuk lengan (0-180) dan capit (20-90), bergerak mengikuti sudut yang dipilih.
- **Tombol kecepatan F1-F4** (4 mode) yang bisa disembunyikan.
- **Tombol STOP darurat** yang langsung menghentikan motor.
- **Panel status** di baris atas: suhu objek dan ambient (MLX90614), jam RTC robot, status microSD, dan indikator pengiriman hotspot ke Firebase.
- **Grafik suhu** 90 detik terakhir (1 titik per detik).
- **Indikator koneksi** (tombol bulat kanan atas) dengan status broker dan robot.
- **Kontrol keyboard** untuk laptop.
- **Password MQTT tidak ditulis di kode**, jadi aman dipublikasikan di GitHub.

---

## Cara Kerja

```
Dashboard (browser)  --wss:8084-->  Broker EMQX Cloud  <--MQTT TLS:8883--  Robot ESP32
        |                                  |
        |-- publish  garudaiot/<tim>/cmd --> robot subscribe
        |<- subscribe garudaiot/<tim>/status -- robot publish
```

| Arah | Topik | Isi |
|---|---|---|
| Dashboard ke robot | `TOPIK_DASAR/cmd` | Perintah teks 1-4 karakter (mis. `F`, `S`, `A120`) |
| Robot ke dashboard | `TOPIK_DASAR/status` | JSON status robot |

Dashboard memakai library **MQTT.js** (`mqtt@5.3.4`) yang dimuat dari CDN jsDelivr, jadi perangkat harus punya internet.

---

## Cara Pakai

1. Pastikan robot sudah menyala dan tersambung ke internet (lewat WiFiManager).
2. Buka halaman dashboard di browser HP, lalu putar HP ke **landscape**.
3. Saat pertama dibuka, muncul kotak **Koneksi robot (MQTT)**. Masukkan **password EMQX**, lalu tekan **Simpan & sambung**.
4. Password disimpan di browser perangkat itu saja (`localStorage`), jadi tidak perlu diketik ulang.
5. Tombol bulat di kanan atas berubah hijau dengan tanda centang bila broker dan robot sudah terhubung.

Jika password salah, kotak koneksi muncul lagi dan password yang tersimpan dihapus otomatis.

### Status tombol koneksi

| Tampilan | Arti |
|---|---|
| Merah, tanda x | Belum tersambung ke broker, atau robot belum mengirim status |
| Hijau, tanda centang | Broker tersambung dan status robot masuk (data terakhir kurang dari 3 detik) |

Tekan tombol koneksi kapan saja untuk melihat pesan status detail dan mengganti password.

---

## Kontrol

### Layar sentuh

| Kontrol | Fungsi |
|---|---|
| Pad kiri, setengah atas / bawah | Maju / mundur |
| Pad kanan, setengah kiri / kanan | Belok kiri / kanan |
| Dua pad ditekan bersamaan | Gerak diagonal |
| Slider kiri | Lengan |
| Slider kanan | Capit |
| F1 - F4 | Mode kecepatan (panah kecil di atasnya menyembunyikan baris ini) |
| STOP | Berhenti darurat |

### Keyboard

| Tombol | Fungsi |
|---|---|
| `W` / panah atas | Maju |
| `S` / panah bawah | Mundur |
| `A` / panah kiri | Kiri |
| `D` / panah kanan | Kanan |
| Spasi | Berhenti |
| `1` - `4` | Mode kecepatan F1-F4 |

Robot otomatis dihentikan bila jendela kehilangan fokus atau tab disembunyikan.

### Perintah yang dikirim ke robot

| Perintah | Aksi |
|---|---|
| `F` / `B` | Maju / mundur |
| `L` / `R` | Belok kiri / kanan di tempat |
| `H` | Maju sambil belok kiri |
| `G` | Maju sambil belok kanan |
| `J` | Mundur sambil belok kiri |
| `I` | Mundur sambil belok kanan |
| `S` | Berhenti |
| `1` - `4` | Mode kecepatan |
| `A<sudut>` | Sudut lengan (mis. `A120`) |
| `C<sudut>` | Sudut capit (mis. `C45`) |

Selama tombol gerak ditahan, perintah dikirim ulang tiap **200 ms** (heartbeat) supaya failsafe robot tidak menghentikan motor. Saat tombol dilepas, perintah `S` dikirim, lalu diulang sekali lagi setelah 120 ms untuk berjaga-jaga bila paket hilang. Slider dibatasi maksimal 1 kiriman tiap 80 ms agar broker tidak kebanjiran.

---

## Data Status dari Robot

Dashboard membaca JSON dari topik `status`:

| Field | Ditampilkan sebagai |
|---|---|
| `obj`, `amb` | Suhu objek dan ambient (chip suhu dan grafik), `--` bila `null` |
| `waktu` | Jam RTC (bagian jam saja) |
| `sd`, `sdn` | Status microSD dan jumlah data tersimpan |
| `hs`, `hsn` | Indikator hotspot Firebase |
| `lengan`, `capit` | Sudut servo saat ini (slider ikut menyesuaikan bila tidak sedang disentuh) |
| `lmin`, `lmax`, `cmin`, `cmax` | Batas slider, mengikuti batas di firmware |
| `fmode` | Tombol F1-F4 yang aktif |
| `ip` | IP robot (ditampilkan di panel koneksi) |

### Indikator hotspot

| Tampilan | Arti |
|---|---|
| Menunggu | Belum ada hotspot yang dikirim (suhu objek belum mencapai ambang di firmware) |
| Terkirim (hijau) x N | Jumlah pengiriman naik dalam 8 detik terakhir, N = total terkirim |
| Pernah terkirim x N | Pernah terkirim, tetapi saat ini tidak bertambah |
| Gagal kirim (merah) | Pengiriman terakhir ke Firebase gagal |

---

## Konfigurasi

Edit konstanta di bagian `PENGATURAN MQTT` pada `index.html`. Nilainya harus **sama dengan firmware robot**.

| Konstanta | Fungsi |
|---|---|
| `MQTT_URL` | Alamat WebSocket broker (`wss://...:8084/mqtt`) |
| `MQTT_USER` | Username MQTT |
| `TOPIK_DASAR` | Awalan topik; `/cmd` dan `/status` ditambahkan otomatis |
| `HB_MS` | Interval kirim ulang perintah gerak (default 200 ms) |
| `STALE_MS` | Batas waktu robot dianggap tidak mengirim status (default 3000 ms) |
| `BALIK_LENGAN` / `BALIK_CAPIT` | Membalik arah slider (default `true`). Ubah ke `false` bila slider terbalik |

Ukuran tampilan (lingkaran kendali, tombol, lebar slider) bisa diubah lewat variabel CSS `--d`, `--tb`, `--sw`, `--sh` di bagian paling atas `<style>`.

---

## Hosting di GitHub Pages

1. Upload `index.html` ke repo GitHub.
2. Buka **Settings > Pages**, pilih branch (mis. `main`) dan folder root, lalu simpan.
3. Buka alamat `https://<username>.github.io/<nama-repo>/` di HP.

Koneksi `wss://` membutuhkan halaman yang dibuka lewat **HTTPS**, dan GitHub Pages sudah memakai HTTPS.

---

## Struktur Repo

```
.
├── index.html     # Dashboard (HTML + CSS + JS dalam satu file)
└── README.md
```

> Sesuaikan dengan isi repo kamu, misalnya bila file dashboard bernama `dashboard.html`.

---

## Catatan Keamanan

- Password MQTT **tidak** ada di kode dan hanya tersimpan di `localStorage` browser masing-masing perangkat.
- Alamat broker, username, dan topik tetap terlihat di kode. Pakai topik yang sulit ditebak dan jangan bagikan password.
- Siapa pun yang memegang password bisa mengirim perintah ke robot. Ganti password di EMQX bila bocor.

## Lisensi

Tambahkan lisensi sesuai kebutuhan (mis. MIT).
