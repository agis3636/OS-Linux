# Modul: Mengaktifkan Remote SSH untuk Root dan Mengganti Port 22 ke Port 55

**Sistem:** Ubuntu Server  
**Hasil yang dituju:** akun `root` dapat diakses melalui SSH pada port `55`, sedangkan SSH pada port `22` tidak lagi menerima koneksi.

## 1. Tujuan

1. Memeriksa apakah akun `root` sudah memiliki password.
2. Mengaktifkan login SSH untuk akun `root`.
3. Mengizinkan autentikasi password dan SSH key.
4. Mengubah port SSH dari `22` menjadi `55`.
5. Memastikan port `22` tidak lagi digunakan oleh SSH.

## 2. Periksa status password root

Password yang sudah tersimpan **tidak dapat ditampilkan atau dibaca**. Linux menyimpan verifikasi password dalam bentuk hash. Namun, status password dapat diperiksa:

```bash
sudo passwd -S root
```

Contoh hasil:

```text
root P 2026-12-30 0 99999 7 -1
```

Arti kode status:

| Kode | Arti |
|---|---|
| `P` | Password sudah tersedia dan tidak terkunci. |
| `L` | Password akun terkunci. |
| `NP` | Akun belum memiliki password. |

Jika status `P` dan password-nya diketahui, tidak perlu membuat password baru. Jika password lupa, terkunci, atau belum tersedia, atur ulang/buat password:

```bash
sudo passwd root
```

Masukkan password baru dua kali. Perintah ini tidak menampilkan password yang sedang digunakan.

## 3. Atur konfigurasi SSH

Buka file konfigurasi:

```bash
sudo nano /etc/ssh/sshd_config
```

Pastikan konfigurasi berikut aktif dan tidak diawali tanda `#`:

```ini
Port 55
PermitRootLogin yes
PasswordAuthentication yes
PubkeyAuthentication yes
```

Fungsi setiap parameter:

| Parameter | Fungsi |
|---|---|
| `Port 55` | Mengatur port yang digunakan daemon SSH menjadi `55`. |
| `PermitRootLogin yes` | Mengizinkan akun `root` login melalui SSH. |
| `PasswordAuthentication yes` | Mengizinkan autentikasi SSH menggunakan password. |
| `PubkeyAuthentication yes` | Mengizinkan autentikasi menggunakan SSH key. |

Simpan dengan `Ctrl+O`, tekan `Enter`, lalu `Ctrl+X`.

> Perhatikan kemungkinan ada pengaturan `Port` atau autentikasi lain di file konfigurasi tambahan `/etc/ssh/sshd_config.d/`. Nilai efektif dapat diperiksa pada langkah 5.

## 4. Validasi dan terapkan konfigurasi

Periksa sintaks konfigurasi:

```bash
sudo sshd -t
```

- Tidak ada output: pemeriksaan sintaks berhasil.
- Ada pesan error: perbaiki konfigurasi sebelum melanjutkan.

Muat ulang konfigurasi unit systemd:

```bash
sudo systemctl daemon-reload
```

**Fungsi:** meminta systemd memuat ulang definisi unit dan konfigurasi socket yang dihasilkan oleh generator systemd.

Restart socket SSH:

```bash
sudo systemctl restart ssh.socket
```

**Fungsi:** memulai ulang socket yang menerima koneksi SSH. Pada Ubuntu yang memakai socket activation, socket ini menentukan port yang dibuka untuk koneksi masuk.

Restart service SSH:

```bash
sudo systemctl restart ssh.service
```

**Fungsi:** memulai ulang daemon SSH agar berjalan menggunakan konfigurasi terbaru.

**Penting:** jangan tutup sesi SSH yang sedang digunakan. Buka terminal atau sesi baru untuk menguji koneksi port `55` sebelum menutup sesi lama.

## 5. Verifikasi konfigurasi dan port yang aktif

### A. Periksa konfigurasi efektif daemon SSH

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
```

Hasil yang diharapkan:

```text
port 55
permitrootlogin yes
passwordauthentication yes
pubkeyauthentication yes
```

**Fungsi:** menampilkan nilai konfigurasi efektif yang dibaca `sshd`. Perintah ini tidak membuktikan bahwa port tersebut benar-benar sedang listen.

### B. Periksa port pada socket systemd

```bash
sudo systemctl status ssh.socket
```

Pastikan bagian `Listen` menunjukkan port `55`, misalnya:

```text
Listen: 0.0.0.0:55 (Stream)
```

**Fungsi:** memastikan socket activation SSH menerima koneksi pada port `55`.

### C. Periksa port yang benar-benar listen

```bash
sudo ss -lntp | grep -E ':(22|55)\b'
```

**Fungsi:** melihat port TCP `22` dan `55` yang sedang membuka listener, beserta proses dan PID pemiliknya.

Target akhir: hanya listener SSH pada port `55` yang terlihat. Jika port `22` masih muncul, lanjutkan ke langkah 6.

## 6. Mengatasi port 22 yang masih bisa digunakan

Dalam pengujian, meskipun konfigurasi efektif menunjukkan `port 55` dan `ssh.socket` sudah listen pada port `55`, port `22` masih memiliki proses SSH yang aktif.

Pemeriksaan:

```bash
sudo ss -lntp | grep -E ':(22|55)\b'
```

Contoh kondisi yang ditemukan:

```text
LISTEN 0 128 0.0.0.0:55 0.0.0.0:* users:("sshd",pid=1547,fd=3)
LISTEN 0 4096 0.0.0.0:22 0.0.0.0:* users:("sshd",pid=1396,fd=3)
```

Artinya ada dua proses listener SSH: PID `1547` pada port `55` dan PID `1396` pada port `22`.

Periksa status service untuk memastikan apakah proses lama masih tertinggal:

```bash
sudo systemctl status ssh.service
```

Pada kasus ini, status service menunjukkan proses `1396` sebagai *left-over process* dari proses sebelumnya. Setelah dipastikan bahwa PID tersebut adalah listener SSH lama yang masih membuka port `22`, hentikan proses itu:

```bash
sudo kill 1396
```

**Catatan:** angka `1396` hanya PID dari contoh pemeriksaan. PID dapat berubah. Jangan menyalin angka tersebut begitu saja; gunakan PID port `22` yang benar-benar muncul di server dan pastikan prosesnya terlebih dahulu.

Periksa ulang:

```bash
sudo ss -lntp | grep -E ':(22|55)\b'
```

Target contoh:

```text
LISTEN 0 128 0.0.0.0:55 0.0.0.0:* users:("sshd",pid=1547,fd=3)
```

Jika tidak ada baris port `22` dan port `55` masih listen, listener SSH lokal sudah sesuai target.

## 7. Uji koneksi dari komputer client

Gunakan IP server yang benar.

### A. Uji login root melalui port 55

```bash
ssh -p 55 root@IP-SERVER
```

Contoh:

```bash
ssh -p 55 root@116.193.190.239
```

Masukkan password root ketika diminta.

### B. Uji login user biasa melalui port 55

```bash
ssh -p 55 agis@IP-SERVER
```

### C. Pastikan port 22 tidak bisa digunakan

Jalankan tanpa opsi `-p`:

```bash
ssh root@116.193.190.239
```

Tanpa `-p`, klien SSH otomatis mencoba port default `22`. Hasil yang diharapkan adalah koneksi ditolak atau gagal terhubung ke port `22`, misalnya:

```text
ssh: connect to host 116.193.190.239 port 22: Connection refused
```

Jika port `22` lokal sudah tidak listen tetapi dari internet port `22` masih bisa tersambung, periksa firewall atau NAT/port forwarding router. Bisa saja port eksternal `22` diteruskan ke port internal `55`.

## 8. Ringkasan hasil akhir

| Parameter | Kondisi yang diharapkan |
|---|---|
| SSH service | Aktif |
| SSH socket | Aktif dan listen pada port `55` |
| SSH port | `55` |
| Root login | Diizinkan |
| Password authentication | Diizinkan |
| Public key authentication | Diizinkan |
| Port `22` | Tidak memiliki listener SSH dan tidak dapat digunakan untuk login |
| Remote root | Berhasil melalui port `55` |

## 9. Catatan keamanan

Login SSH langsung sebagai `root` dengan password memberikan akses administratif penuh. Batasi akses port `55` melalui firewall hanya untuk IP tepercaya. Untuk server yang dapat diakses dari internet, lebih aman menggunakan SSH key dan menonaktifkan login root berbasis password setelah akses key teruji.
