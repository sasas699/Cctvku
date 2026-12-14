# SatuKamera

Satu aplikasi Android untuk melihat semua kamera CCTV Wi-Fi — **iCSee / XMEye, V380 Pro, EYESEC / Tuya** — dalam satu layar (grid 1, 4, atau 9 kamera).

## Fitur
- **Pindai Jaringan**: mencari kamera otomatis di Wi-Fi rumah (ONVIF + port khas tiap merek).
- **Deteksi Otomatis** alamat stream: lewat ONVIF, lalu mencoba pola RTSP khas iCSee, V380, dan Tuya.
- Grid 1 / 4 / 9 kamera, beberapa halaman, sambung ulang otomatis kalau terputus.
- Layar penuh: suara, foto (tersimpan ke Galeri › Pictures/SatuKamera), rekam video, ganti kualitas HD/ringan.
- Gerak kamera (PTZ ▲▼◀▶) untuk kamera putar yang mendukung ONVIF.

## Baru: Akun & Kartu Memori
- **Akun (menu atas)** — sambungkan akun **EYESEC / Tuya / Smart Life** lewat Tuya Cloud. Semua kamera di akun
  otomatis tampil di dashboard dan bisa dibuka dari luar rumah.
- **Kartu memori & rekaman** (tekan lama kamera, atau tombol 💾 di layar penuh):
  - **iCSee / XMEye**: info kartu, mode rekam (selalu / saat ada gerakan / mati), format kartu,
    daftar rekaman per tanggal, unduh & putar di HP.
  - **EYESEC / Tuya**: info kartu, mode rekam, format kartu. Putar ulang rekaman lewat aplikasi EYESEC/Smart Life.
  - **V380**: tombol buka aplikasi V380 Pro untuk putar ulang.
- **Buka di aplikasi asli** untuk tiap kamera.

### Menyambungkan akun EYESEC / Tuya
1. Pindahkan kamera dari aplikasi EYESEC ke aplikasi **Smart Life** (akun EYESEC tidak bisa dipakai aplikasi lain).
2. Daftar gratis di platform.tuya.com → Cloud → Create Cloud Project (Development Method: Smart Home).
3. Tab Service API → tambahkan **IoT Video Live Stream**.
4. Tab Devices → **Link Tuya App Account** → pindai QR dengan Smart Life.
5. Di SatuKamera → **Akun** → isi Access ID & Access Secret → **Sambungkan & Ambil Kamera**.

## Cara pakai
1. HP harus tersambung ke **Wi-Fi yang sama** dengan kamera.
2. Buka SatuKamera → **Pindai** → ketuk kamera yang ditemukan.
3. Isi nama, pengguna (biasanya `admin`) dan sandi kamera → **Deteksi Otomatis** → **Simpan**.

## Persiapan per merek
**iCSee / XMEye** — biasanya langsung bisa. Pengguna `admin`, sandi kosong atau sandi yang dibuat di aplikasi iCSee.

**V380 Pro** — banyak model mematikan RTSP dari pabrik. Cara mengaktifkan:
1. Di aplikasi V380 Pro, atur sandi perangkat kamera.
2. Buat file teks bernama `ceshi.ini` di kartu SD (kosong, tanpa folder) berisi:
   ```
   [CONST_PARAM]
   rtsp = 1
   ```
   (Jika tidak berhasil, coba isi `rtsp_enable = 1`.)
3. Masukkan kartu SD ke kamera, nyalakan ulang kamera, lalu tekan Deteksi Otomatis.
Tidak semua model V380 mendukung RTSP/ONVIF.

**EYESEC / Tuya** — aplikasi EYESEC memakai cloud Tuya. Kamera hanya bisa dibuka di SatuKamera jika
modelnya punya pengaturan **ONVIF** (buka kamera di aplikasi EYESEC → pengaturan → ONVIF → aktifkan & buat sandi).
Kalau menu itu tidak ada, kamera tersebut hanya bisa dibuka lewat aplikasi EYESEC.

## Batasan penting
- SatuKamera terhubung **langsung lewat jaringan lokal** (RTSP/ONVIF). Akses dari luar rumah (lewat cloud
  iCSee / V380 / EYESEC) tidak bisa, karena protokol cloud mereka tertutup. Untuk melihat dari luar rumah,
  pakai VPN ke jaringan rumah (mis. Tailscale/WireGuard di router) atau port forwarding.
- Rekaman video tersimpan di `Android/data/com.satukamera.app/files/Movies/Rekaman/`.

## Build
APK dibangun otomatis oleh GitHub Actions (`.github/workflows/build.yml`) setiap kali `SatuKamera.zip` diunggah ke repo.
Unduh di tab **Actions** → build terbaru → **SatuKamera-apk**.
