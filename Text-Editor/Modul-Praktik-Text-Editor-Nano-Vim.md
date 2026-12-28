# MODUL PRAKTIK LINUX
## Text Editor Terminal: GNU Nano dan Vim

**Tujuan:** Mahasiswa mampu membuat, membuka, mengubah, mencari, menyalin, menyimpan, dan menutup file teks melalui terminal Ubuntu.

### 1. Pengenalan
Text editor digunakan untuk membuat atau mengubah file teks, termasuk file konfigurasi Linux. **Nano** bersifat langsung-ketik: tombol yang ditekan menjadi teks, sedangkan shortcut memakai Ctrl/Alt. **Vim** bersifat *modal*: fungsi tombol berubah sesuai mode. Nano cocok untuk mulai mengedit; Vim menyediakan navigasi dan penyuntingan berbasis perintah yang efisien.

| Editor | Karakteristik | Cara mulai mengetik |
|---|---|---|
| Nano | Modeless; langsung mengetik | Langsung ketik teks |
| Vim | Modal; memiliki beberapa mode | Tekan `i` untuk Insert mode |

### 2. Persiapan dan instalasi
Buka Terminal, lalu jalankan satu per satu:

```bash
sudo apt update
sudo apt install -y nano vim
mkdir -p ~/praktik-editor
cd ~/praktik-editor
pwd
```

**Keterangan:** `apt update` memperbarui indeks paket; `apt install` memasang Nano dan Vim; `mkdir -p` membuat folder latihan jika belum ada; `cd` berpindah ke folder tersebut; `pwd` memastikan lokasi kerja. Latihan dilakukan di folder Home agar tidak mengubah konfigurasi sistem.

### 3. Praktik GNU Nano

**A. Membuat dan menyimpan file**

```bash
nano catatan-nano.txt
```

Setelah editor terbuka, ketik teks berikut (gunakan nama sendiri):

```text
Nama: Nama Mahasiswa
Materi: Text Editor Linux
Editor: GNU Nano
Status: Latihan pertama
```

Simpan dan keluar dengan urutan berikut:

1. Tekan `Ctrl + O` (**Write Out** = simpan).
2. Tekan `Enter` untuk menyetujui nama file.
3. Tekan `Ctrl + X` untuk keluar.
4. Di terminal, jalankan `cat catatan-nano.txt` untuk memeriksa isi file.

**B. Shortcut penting Nano**

| Tombol | Fungsi |
|---|---|
| `Ctrl + O`, lalu `Enter` | Simpan file dengan nama yang ditampilkan |
| `Ctrl + X` | Keluar; Nano akan bertanya jika ada perubahan belum disimpan |
| `Ctrl + W` | Mencari teks; ketik kata lalu `Enter` |
| `Ctrl + \` | Mencari dan mengganti teks; ikuti prompt di bagian bawah |
| `Ctrl + K` | Memotong baris; jika ada teks yang ditandai, memotong pilihan itu |
| `Ctrl + U` | Menempelkan isi cutbuffer |
| `Ctrl + G` | Membuka bantuan shortcut Nano |
| `Ctrl + C` | Menampilkan posisi kursor (baris/kolom) |
| `Ctrl + _` | Melompat ke nomor baris/kolom tertentu |
| `Alt + U` / `Alt + E` | Undo / redo (bergantung versi dan konfigurasi) |
| `Ctrl + A` / `Ctrl + E` | Pindah ke awal / akhir baris |
| `Ctrl + Y` / `Ctrl + V` | Gulir satu halaman ke atas / bawah |

**C. Pilih, salin, dan tempel teks**

1. Buka file: `nano catatan-nano.txt`.
2. Letakkan kursor di awal teks yang akan dipilih.
3. Tekan `Alt + A` (atau `Ctrl + 6`) untuk mulai menandai (*set mark*).
4. Gerakkan kursor dengan tombol panah sampai seluruh teks terpilih.
5. Tekan `Alt + 6` untuk menyalin, atau `Ctrl + K` untuk memotong.
6. Pindahkan kursor ke lokasi tujuan, lalu tekan `Ctrl + U` untuk menempel.

**Catatan tombol:** `Alt` mewakili tombol Meta (`M-`) pada dokumentasi Nano. Jika kombinasi Alt tidak terbaca terminal, tekan `Esc` sekali, lepaskan, lalu tekan tombol berikutnya (misalnya `Esc`, lalu `6`). Untuk shortcut Ctrl, tahan `Ctrl` sambil menekan tombolnya.

**D. Mencari dan mengganti teks**

1. Tekan `Ctrl + W`, masukkan kata yang dicari, lalu `Enter`.
2. Untuk mengganti, tekan `Ctrl + \`.
3. Masukkan teks lama, tekan `Enter`; masukkan teks baru, tekan `Enter`.
4. Jawab prompt: `Y` untuk mengganti kemunculan ini, `N` untuk melewati, `A` untuk mengganti semua kemunculan, atau `Ctrl + C` untuk membatalkan sesi penggantian.
5. Simpan dengan `Ctrl + O`, `Enter`, lalu keluar dengan `Ctrl + X`.

### 4. Praktik Vim

**A. Membuka, mengetik, menyimpan, dan keluar**

```bash
vim catatan-vim.txt
```

Vim dibuka dalam **Normal mode**. Ikuti urutan ini:

1. Tekan `i` untuk masuk ke **Insert mode**.
2. Ketik teks berikut:

```text
Nama: Nama Mahasiswa
Materi: Text Editor Linux
Editor: Vim
Status: Latihan pertama
```

3. Tekan `Esc` untuk kembali ke **Normal mode**.
4. Ketik `:w`, lalu `Enter` untuk menyimpan (*write*).
5. Ketik `:q`, lalu `Enter` untuk keluar (*quit*).
6. Periksa hasilnya dengan `cat catatan-vim.txt`.

**Perintah keluar yang wajib dikuasai:**

| Perintah | Fungsi |
|---|---|
| `:w` | Simpan perubahan |
| `:q` | Keluar jika tidak ada perubahan yang belum disimpan |
| `:wq` | Simpan lalu keluar |
| `:q!` | Keluar tanpa menyimpan perubahan terakhir |
| `:e nama-file` | Membuka file lain dari dalam Vim |

**B. Mode Vim**

| Mode | Fungsi | Cara masuk |
|---|---|---|
| Normal | Navigasi dan menjalankan perintah | `Esc` |
| Insert | Mengetik atau mengubah teks | `i`, `a`, `o`, dan variasinya |
| Visual | Memilih teks sebelum diubah/disalin | `v`, `V`, atau `Ctrl + V` |
| Command-line | Menjalankan perintah yang diawali titik dua | `:` dari Normal mode |

**Ingat:** Jika tombol yang ditekan justru menjalankan perintah dan bukan menulis huruf, kemungkinan Vim sedang berada di Normal mode. Tekan `i` untuk mengetik; tekan `Esc` sebelum menjalankan perintah Normal atau `:`.

**C. Navigasi** *(jalankan dari Normal mode)*

| Tombol | Fungsi |
|---|---|
| `h` `j` `k` `l` | Kiri, bawah, atas, kanan (tombol panah juga bisa) |
| `w` / `b` / `e` | Awal kata berikutnya / awal kata sebelumnya / akhir kata |
| `0` / `^` / `$` | Kolom pertama / karakter non-spasi pertama / akhir baris |
| `gg` / `G` | Awal file / akhir file |
| `:20` atau `20G` | Lompat ke baris 20 |
| `H` / `M` / `L` | Posisi kursor di bagian atas / tengah / bawah layar |
| `Ctrl + F` / `Ctrl + B` | Gulir satu layar ke bawah / ke atas |
| `Ctrl + D` / `Ctrl + U` | Gulir setengah layar ke bawah / ke atas |

**D. Operator Vim: nama, fungsi, dan cara menggunakannya** *(Normal mode)*

Operator adalah perintah tindakan. Pada umumnya, operator digabungkan dengan *motion* (gerakan/objek teks) untuk menentukan bagian teks yang akan diproses. Polanya adalah **operator + motion**. Contoh: `dw` = `d` (Delete) + `w` (Word), yaitu menghapus kata ke depan.

| Operator | Nama | Fungsi | Contoh penggunaan |
|---|---|---|---|
| `d` | **Delete** | Menghapus teks yang ditentukan oleh motion | `dw` hapus kata ke depan; `dd` hapus satu baris |
| `c` | **Change** | Menghapus teks yang dipilih lalu masuk ke Insert mode untuk menggantinya | `ciw` ganti kata tempat kursor berada; `cc` ganti isi satu baris |
| `y` | **Yank** | Menyalin teks ke register Vim (tidak menghapus teks asal) | `yw` salin kata ke depan; `yy` salin satu baris |
| `>` | **Shift Right / Indent** | Menambah indentasi ke kanan | `>>` tambah indentasi satu baris; `>}` indentasi sampai batas paragraf berikutnya |
| `<` | **Shift Left / Outdent** | Mengurangi indentasi ke kiri | `<<` kurangi indentasi satu baris; `<}` kurangi indentasi sampai batas paragraf berikutnya |

**Cara membaca kombinasi operator + motion:**
- `w` = bergerak ke awal kata berikutnya; `b` = ke awal kata sebelumnya; `iw` = kata di bawah kursor; `}` = sampai batas paragraf berikutnya.
- `d` + `w` menjadi `dw` (hapus kata ke depan); `c` + `iw` menjadi `ciw` (ganti kata utuh); `y` + `w` menjadi `yw` (salin kata ke depan).
- Operator yang ditekan dua kali berlaku pada satu baris: `dd` (hapus), `cc` (ganti), `yy` (salin), `>>` (tambah indentasi), dan `<<` (kurangi indentasi).
- Setelah `ciw`, ketik teks pengganti lalu tekan `Esc` untuk kembali ke Normal mode.

| Tombol | Fungsi |
|---|---|
| `i` / `a` | Mengetik sebelum / sesudah kursor |
| `I` / `A` | Mengetik pada awal teks / akhir baris |
| `o` / `O` | Membuat baris baru di bawah / di atas baris aktif |
| `x` / `X` | Menghapus karakter di bawah / di kiri kursor |
| `dd` / `D` | Menghapus satu baris / sisa baris dari posisi kursor |
| `dw` / `diw` | Menghapus dari kursor ke batas kata berikutnya / menghapus kata tempat kursor berada |
| `yy` / `yw` | Menyalin satu baris / kata ke depan (*yank*) |
| `p` / `P` | Menempel setelah / sebelum posisi atau baris saat ini |
| `u` / `Ctrl + R` | Undo / redo |
| `.` | Mengulang perubahan terakhir |

**Contoh ubah satu kata:** arahkan kursor ke sebuah kata, ketik `ciw`, ketik kata pengganti, lalu tekan `Esc`. `ciw` berarti *change inner word*: mengganti kata utuh tempat kursor berada.

**E. Visual mode (seleksi)**

1. Tekan `v` untuk memilih karakter, `V` untuk memilih baris, atau `Ctrl + V` untuk memilih blok kolom.
2. Gerakkan kursor untuk memperluas pilihan.
3. Tekan `y` untuk menyalin atau `d` untuk menghapus/memotong.
4. Tekan `p` untuk menempelkan hasilnya.
5. Tekan `Esc` untuk kembali ke Normal mode.

**F. Cari dan ganti teks**

| Perintah | Fungsi |
|---|---|
| `/kata` lalu `Enter` | Cari `kata` ke arah bawah |
| `?kata` lalu `Enter` | Cari `kata` ke arah atas |
| `n` / `N` | Hasil berikutnya / arah pencarian sebaliknya |
| `*` / `#` | Cari kata di bawah kursor ke depan / ke belakang |
| `:%s/lama/baru/g` | Ganti semua `lama` menjadi `baru` dalam seluruh file |
| `:%s/lama/baru/gc` | Ganti semua, tetapi minta konfirmasi untuk setiap kemunculan |

### 5. Pengaturan Vim yang berguna

Perintah berikut diketik dari Normal mode dengan diawali `:`. Pengaturan ini berlaku untuk sesi Vim yang sedang berjalan:

| Perintah | Fungsi |
|---|---|
| `:set number` | Tampilkan nomor baris |
| `:set nonumber` | Sembunyikan nomor baris |
| `:set relativenumber` | Tampilkan nomor baris relatif terhadap posisi kursor |
| `:set norelativenumber` | Matikan nomor baris relatif |
| `:set cursorline` | Sorot baris tempat kursor berada |
| `:syntax on` | Aktifkan pewarnaan sintaks jika filetype didukung |
| `:help` | Buka dokumentasi bantuan Vim |

Agar nomor baris dan pewarnaan sintaks aktif setiap kali Vim dibuka, edit file konfigurasi pengguna:

```bash
nano ~/.vimrc
```

Tambahkan baris berikut, simpan (`Ctrl + O`, `Enter`), lalu keluar (`Ctrl + X`):

```vim
set number
syntax on
```

### 6. Latihan mandiri

**Tugas Nano**
1. Buat `biodata.txt` di folder `~/praktik-editor`.
2. Isi nama, kelas, dan tujuan belajar Linux.
3. Simpan, keluar, lalu tampilkan dengan `cat biodata.txt`.
4. Buka ulang, cari satu kata, ganti kata tersebut, lalu simpan.
5. Pilih satu baris, salin, dan tempel di bagian bawah.

**Tugas Vim**
1. Buat `biodata-vim.txt` di folder yang sama.
2. Isi data yang sama menggunakan Insert mode.
3. Simpan dan keluar dengan `:wq`.
4. Buka ulang, ubah satu kata memakai `ciw`, lalu hapus satu baris memakai `dd`.
5. Undo perubahan dengan `u`, lalu simpan dan keluar.

**Verifikasi akhir:**

```bash
ls -l
cat biodata.txt
cat biodata-vim.txt
```

`ls -l` memastikan file dibuat; `cat` memastikan isi yang tersimpan sesuai hasil latihan.

### 7. Jika mengalami kendala

| Masalah | Solusi |
|---|---|
| Tidak bisa mengetik huruf di Vim | Tekan `i` untuk masuk Insert mode |
| Bingung cara keluar dari Vim | Tekan `Esc`, ketik `:q!`, lalu `Enter` (perubahan yang belum disimpan dibuang) |
| Ingin menyimpan lalu keluar dari Vim | Tekan `Esc`, ketik `:wq`, lalu `Enter` |
| Vim menolak `:q` karena file berubah | Gunakan `:wq` untuk simpan, atau `:q!` untuk membuang perubahan |
| Shortcut Alt di Nano tidak terbaca | Gunakan `Esc` sekali, lalu tekan tombol shortcut (misalnya `Esc` lalu `6`) |
| File latihan tidak ditemukan | Pastikan berada di folder latihan dengan `pwd`, lalu lihat daftar file dengan `ls -l` |
| Muncul `Permission denied` saat mengubah file sistem | File sistem memerlukan hak administrator; gunakan `sudo` hanya untuk file yang memang perlu diubah dan pahami dampaknya |

### 8. Ringkasan konsep
- **Nano:** langsung mengetik; shortcut utama `Ctrl + O` (simpan), `Ctrl + X` (keluar), `Ctrl + W` (cari), `Ctrl + K` (potong), `Ctrl + U` (tempel).
- **Vim:** pahami mode terlebih dahulu; `i` untuk mengetik, `Esc` untuk kembali ke Normal mode, `:wq` untuk simpan dan keluar, `:q!` untuk keluar tanpa menyimpan.
- Selalu latihan di folder pribadi sebelum mengedit file konfigurasi sistem.

### Referensi dokumentasi resmi
1. GNU Nano Manual: https://www.nano-editor.org/manual.html
2. Vim User Manual - The First Steps: https://vimhelp.org/usr_02.txt.html
3. Vim Quick Reference: https://vimhelp.org/quickref.txt.html
4. Vim Reference Manual – Motions and Operators: https://vimhelp.org/motion.txt.html
5. Bantuan langsung di Vim: jalankan `:help` atau `:help nama-perintah`.
6. Tutorial interaktif Vim: jalankan `vimtutor` dari Terminal.
