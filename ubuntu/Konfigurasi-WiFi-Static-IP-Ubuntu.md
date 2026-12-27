# Modul Praktik: Konfigurasi Wi-Fi dan Static IP di Ubuntu

**Tujuan:** Menghubungkan Ubuntu ke jaringan Wi-Fi dan mengubah IP dari DHCP menjadi Static IP melalui terminal.

## 1. Cek perangkat jaringan

```bash
nmcli device status
```
Keterangan: Menampilkan perangkat jaringan, status koneksi, dan nama interface Wi-Fi (contoh: `wlp2s0`).

## 2. Scan jaringan Wi-Fi

```bash
nmcli device wifi list
```
Keterangan: Menampilkan SSID Wi-Fi yang tersedia di sekitar perangkat.

## 3. Hubungkan ke Wi-Fi

```bash
nmcli device wifi connect "Nama_WiFi" password "Password_WiFi"
```
Keterangan: `connect` menghubungkan ke SSID yang ditentukan. Ganti `Nama_WiFi` dan `Password_WiFi` sesuai jaringan.

## 4. Cek koneksi aktif

```bash
nmcli connection show --active
```
Keterangan: Menampilkan profil jaringan yang sedang aktif. Catat nama profil Wi-Fi.

## 5. Atur Static IP

Contoh:
- IP Address: `192.168.1.50/24`
- Gateway: `192.168.1.1`
- DNS: `192.168.1.1` dan `1.1.1.1`

```bash
sudo nmcli connection modify "Nama_WiFi" \
ipv4.method manual \
ipv4.addresses "192.168.1.50/24" \
ipv4.gateway "192.168.1.1" \
ipv4.dns "192.168.1.1 1.1.1.1"
```

Keterangan:
- `connection modify`: Mengubah pengaturan profil koneksi.
- `ipv4.method manual`: Menggunakan IP manual (Static IP).
- `ipv4.addresses`: Mengatur IP address dan prefix subnet.
- `ipv4.gateway`: Menentukan gateway/router.
- `ipv4.dns`: Menentukan server DNS.

**Penting:** Sesuaikan nama profil, IP, dan gateway dengan jaringan yang digunakan. Pastikan IP belum digunakan perangkat lain.

## 6. Terapkan konfigurasi

```bash
sudo nmcli connection up "Nama_WiFi"
```
Keterangan: Mengaktifkan ulang profil agar konfigurasi baru diterapkan. Wi-Fi dapat terputus sesaat.

## 7. Verifikasi

```bash
ip addr
ip route
ping -c 4 8.8.8.8
```

Keterangan:
- `ip addr`: Memeriksa IP address interface.
- `ip route`: Memeriksa routing dan default gateway.
- `ping -c 4`: Menguji koneksi sebanyak 4 kali.

## 8. Kembalikan ke DHCP

```bash
sudo nmcli connection modify "Nama_WiFi" ipv4.method auto
sudo nmcli connection up "Nama_WiFi"
```
Keterangan: Mengembalikan IPv4 ke DHCP agar IP diperoleh otomatis dari router.

---

**Catatan:** `nmcli` adalah tool terminal untuk mengelola koneksi jaringan melalui NetworkManager.
