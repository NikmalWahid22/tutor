# Panduan Proyek Firewall Linux (Kelompok 9): Langkah 1-6

**Topik:** Implementasi Firewall dan Keamanan Jaringan Linux (UFW pada Debian di VirtualBox)

| Komponen | Keterangan |
|---|---|
| Sistem operasi VM | Debian GNU/Linux 13 (trixie), versi 13.8 |
| Virtualisasi | Oracle VirtualBox |
| Firewall | UFW |
| Penguji | Laptop Windows (PowerShell) |

---

## Baca ini dulu

### 1. Nilai contoh (ganti sesuai punyamu)

Semua perintah di bawah memakai nilai dari VM pertama. Kalau punyamu beda, ganti.

| Nilai | Contoh di panduan | Cara cek |
|---|---|---|
| Username VM | `nkmllone` | `whoami` di VM |
| IP VM (Host-only) | `192.168.56.101` | `ip -br a` di VM, lihat interface Host-only |
| Nama interface Host-only | `enp0s8` | `ip -br a` (huruf `s` lalu angka **nol**, bukan huruf O) |
| IP laptop | `192.168.56.1` | `echo $SSH_CLIENT` setelah SSH dari laptop (angka pertama), atau `ipconfig` di Windows |

IP VM didapat lewat DHCP, jadi bisa berubah. Cek lagi dengan `ip -br a` setiap mulai mengerjakan.

### 2. Tanda terminal

Dua terminal dipakai bergantian. Kalau salah tempat, hasilnya menyesatkan.

| Tanda | Artinya | Ciri prompt |
|---|---|---|
| **[VM]** | Jendela VM Debian di VirtualBox, atau sesi SSH ke VM | `nkmllone@debiantest:~$` atau `root@debiantest:~#` |
| **[PS]** | PowerShell Windows di laptop | `PS C:\Users\...>` |

Aturan penting:
- `sudo`, `ufw`, `systemctl`, `apt` hanya jalan di **[VM]**. Di PowerShell, `sudo` bukan milik Debian dan akan ditolak.
- Tes firewall harus dari **[PS]**. Kalau `ssh` atau `curl` dijalankan dari dalam VM ke IP-nya sendiri, lalu lintasnya lewat loopback, dan loopback tidak diblokir UFW. Hasilnya selalu "berhasil" dan tidak membuktikan apa-apa.
- Perintah yang mengubah aturan SSH (langkah 5D) dijalankan dari **jendela VM di VirtualBox**, bukan lewat SSH, supaya tidak terkunci.

### 3. Label error

- **Dialami**: benar-benar terjadi saat pengerjaan pertama. Boleh ditulis sebagai troubleshooting di laporan.
- **Kemungkinan**: belum terjadi, hanya untuk jaga-jaga. Jangan ditulis seolah pernah terjadi.

### 4. Layanan tambahan di VM contoh

VM contoh sudah punya DNS/BIND (port 53) dan proxy Squid (port 3128) dari praktikum lain. Kalau VM kamu tidak punya, lewati tes port 3128 dan hapus `squid` dari perintah `systemctl is-active`.

### 5. Skenario

**Laptop Windows (penguji)** → jaringan Host-only → **VM Debian (server + UFW)**

| Port | Layanan | Aturan |
|---|---|---|
| 22/tcp | SSH | Diizinkan hanya dari IP laptop |
| 80/tcp | Web server Apache | Diizinkan |
| 8080/tcp | Web uji Python | Ditolak (dengan log) |
| Port masuk lainnya | - | Ditolak (default deny) |

---

## Langkah 1: Siapkan VM dan jaringan

### Perintah dan pengaturan

1. Matikan VM sampai statusnya **Powered Off**, lalu buat snapshot: pilih tab **Snapshots**, klik **Current State**, klik **Take**, nama `sebelum-firewall`.
2. **Settings > Network**:
   - Adapter 1: Enable, **NAT** (internet)
   - Adapter 2: Enable, **Host-only Adapter** (pengujian)
3. Nyalakan VM, lalu cek **[VM]**:
```bash
cat /etc/os-release
ip -br a
```
4. Kalau interface Host-only masih `DOWN` **[VM]**:
```bash
sudo -i
nano /etc/network/interfaces.d/enp0s8
```
Kalau `sudo -i` tidak bisa tapi root punya password, pakai `su -`.

Isi file (angka **nol**, bukan huruf O):
```
allow-hotplug enp0s8
iface enp0s8 inet dhcp
```
Simpan dengan `Ctrl+O`, `Enter`, `Ctrl+X`, lalu:
```bash
ifup enp0s8
ip -br a
```
5. Tes dari laptop **[PS]**:
```powershell
ping 192.168.56.101
```

**Hasil yang diharapkan:** interface Host-only `UP` dengan IP `192.168.56.x`, dan ping `Reply` dengan 0% loss.

### Error dan solusi

| Status | Error / gejala | Penyebab | Solusi |
|---|---|---|---|
| Dialami | Tombol **Take** abu-abu | Yang dipilih snapshot lama, bukan kondisi sekarang | Buka panah `>`, pilih **Current State** |
| Dialami | Interface Host-only `DOWN` | Belum dikonfigurasi | Buat file konfigurasi, lalu `ifup` |
| Dialami | `su: Authentication failure` | Debian diinstal tanpa memakai akun root | Pakai `sudo -i` dengan password user |
| Dialami | Bingung nama interface pakai O atau 0 | Font konsol mirip | Pakai angka nol |
| Kemungkinan | Nama Host-only Adapter kosong | Jaringan Host-only belum dibuat | **File > Tools > Network Manager > Create** |
| Kemungkinan | Pengaturan jaringan tidak bisa diubah | VM masih menyala atau tersimpan (Saved) | Nyalakan VM, lalu matikan secara normal |
| Kemungkinan | `ifup: unknown interface` | Salah ketik, atau folder konfigurasi tidak dibaca | Cek isi file, dan pastikan `/etc/network/interfaces` memuat `source /etc/network/interfaces.d/*` |
| Kemungkinan | Ping `Request timed out` | Adapter 2 belum Host-only, atau IP VM berubah | Cek Adapter 2 dan `ip -br a` |

---

## Langkah 2: Pasang layanan uji

### Perintah **[VM]**

```bash
sudo -i
apt update
apt install -y openssh-server apache2 python3 curl
systemctl enable --now ssh apache2
systemctl is-active ssh apache2
```
Catatan: saat pengerjaan pertama, yang dipasang awalnya Nginx. Ternyata Apache sudah ada di VM dan memakai port 80, jadi Apache yang dipakai.

Web uji port 8080 (jalankan satu per satu):
```bash
mkdir -p /srv/uji
echo "Web uji port 8080" > /srv/uji/index.html
systemd-run --unit=uji8080 --uid=nobody /usr/bin/python3 -m http.server 8080 --directory /srv/uji
ss -tlnp
```

**Hasil yang diharapkan:** `is-active` menampilkan `active`, dan `ss -tlnp` menampilkan port `22`, `80`, `8080` berstatus `LISTEN`.

**Penting:** `uji8080` hilang setelah VM di-restart. Jalankan lagi perintah `systemd-run`.

### Error dan solusi

| Status | Error / gejala | Penyebab | Solusi |
|---|---|---|---|
| Dialami | `Job for nginx.service failed`, `Address already in use` | Port 80 sudah dipakai Apache | `systemctl disable nginx`, pakai Apache |
| Dialami | Prompt berubah jadi `>` | Tanda kutip belum ditutup | `Ctrl+C`, ketik ulang |
| Kemungkinan | `Temporary failure resolving` saat `apt update` | Internet atau DNS VM bermasalah | Cek Adapter 1 (NAT) dan `ping -c 3 deb.debian.org` |
| Kemungkinan | `apt` meminta CD-ROM | Sumber paket masih mengarah ke media instalasi | Beri `#` pada baris `deb cdrom:` di `/etc/apt/sources.list` |
| Kemungkinan | `Could not get lock` | Ada proses `apt` lain | Tunggu sampai selesai, jangan hapus file lock |
| Kemungkinan | `uji8080.service` sudah ada | Layanan masih jalan atau pernah gagal | `systemctl stop uji8080` atau `systemctl reset-failed uji8080`, lalu ulangi |
| Kemungkinan | Port 8080 tidak muncul | Layanan gagal jalan | `journalctl -u uji8080 -n 20 --no-pager` |

---

## Langkah 3: Uji sebelum firewall

### Perintah **[PS]**

```powershell
ping 192.168.56.101
curl.exe -I -m 5 http://192.168.56.101
curl.exe -I -m 5 http://192.168.56.101:8080
curl.exe -I -m 5 http://192.168.56.101:3128
ssh nkmllone@192.168.56.101
```
Setelah login SSH, jalankan di sesi SSH itu, lalu keluar:
```bash
echo $SSH_CLIENT
exit
```
Angka pertama dari `$SSH_CLIENT` adalah IP laptop.

### Hasil yang didapat (VM contoh)

| Tes | Layanan | Hasil sebelum firewall | Status |
|---|---|---|---|
| Ping | ICMP | 4/4 diterima, 0% loss | Terhubung |
| Port 22 | SSH | Berhasil login dari `192.168.56.1` | Terbuka |
| Port 80 | Apache 2.4.71 | `200 OK` | Terbuka |
| Port 8080 | Python HTTP 3.13.5 | `200 OK` | Terbuka |
| Port 3128 | Squid 6.13 | `400 Bad Request` (ada balasan) | Terbuka |

### Error dan solusi

| Status | Error / gejala | Penyebab | Solusi |
|---|---|---|---|
| Dialami | `parameter name 'm' is ambiguous` | Di PowerShell, `curl` adalah alias `Invoke-WebRequest` | Pakai `curl.exe` |
| Dialami | `Could not resolve host: 192.168.56.101.8080` | Titik sebelum nomor port | Pakai titik dua `:8080` |
| Kemungkinan | `Connection refused` | Layanan tidak jalan | Cek `ss -tlnp` di VM |
| Kemungkinan | `Request timed out` atau `Connection timed out` | IP salah atau interface mati | Cek `ip -br a` dan Adapter 2 |
| Kemungkinan | SSH `Permission denied` | Username atau password salah | Login sebagai user biasa, bukan root |
| Kemungkinan | `REMOTE HOST IDENTIFICATION HAS CHANGED` | Kunci SSH di IP itu berubah (misalnya VM diganti) | Pastikan penyebabnya, lalu `ssh-keygen -R 192.168.56.101` |

---

## Langkah 4: Pasang dan atur UFW

### Perintah **[VM]**

```bash
sudo -i
apt update
apt install -y ufw
ufw status
ufw default deny incoming
ufw default allow outgoing
ufw allow from 192.168.56.1 to any port 22 proto tcp comment 'SSH hanya dari laptop'
ufw allow 80/tcp comment 'Web Apache'
ufw deny log 8080/tcp comment 'Web uji ditutup'
ufw enable
ufw status verbose
```
Saat ditanya `Proceed with operation (y|n)?`, ketik `y`.

Urutannya penting: aturan SSH dimasukkan **sebelum** `ufw enable`, supaya akses SSH tidak terkunci.

### Hasil yang didapat

Ringkasan output (baris komentar digabung). Untuk bukti laporan, pakai screenshot asli.

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                Action     From
22/tcp            ALLOW IN   192.168.56.1     # SSH hanya dari laptop
80/tcp            ALLOW IN   Anywhere         # Web Apache
8080/tcp          DENY IN    Anywhere         (log) # Web uji ditutup
80/tcp (v6)       ALLOW IN   Anywhere (v6)    # Web Apache
8080/tcp (v6)     DENY IN    Anywhere (v6)    (log) # Web uji ditutup
```

**Risiko:** mengaktifkan firewall tanpa aturan SSH bisa memutus akses remote. **Mitigasi:** tambahkan aturan SSH lebih dulu, dan siapkan akses lewat jendela VM di VirtualBox. Kalau terkunci, di jendela VM jalankan `sudo ufw disable`.

### Error dan solusi

| Status | Error / gejala | Penyebab | Solusi |
|---|---|---|---|
| Kemungkinan | `ufw: command not found` | Belum terpasang, atau bukan root | `sudo -i`, lalu `apt install -y ufw` |
| Kemungkinan | `You need to be root` | Tanpa hak admin | Pakai `sudo` |
| Kemungkinan | `Invalid syntax` atau `Wrong number of arguments` | Salah ketik perintah | Cek ejaan dan tanda kutip |
| Kemungkinan | SSH putus atau tidak bisa login | Aturan SSH salah atau IP laptop berubah | Dari jendela VM: `sudo ufw disable`, lalu perbaiki aturan |
| Kemungkinan | Ada aturan yang salah | Salah port atau aksi | `ufw status numbered`, lalu `ufw delete NOMOR` (nomor bergeser setelah dihapus) |
| Kemungkinan | DNS (`53`) atau Squid (`3128`) tidak bisa diakses | Efek normal `default deny incoming` | Biarkan untuk proyek ini. Untuk praktikum lain: `sudo ufw disable` |

### Menonaktifkan sementara

```bash
sudo ufw disable
sudo ufw enable
```
Baris pertama mematikan, baris kedua mengaktifkan lagi. Aturan tetap tersimpan.

---

## Langkah 5: Uji sesudah firewall

Jangan restart VM sebelum langkah ini selesai, supaya web uji 8080 tetap jalan.

### 5A. Pastikan layanan masih jalan **[VM]**

```bash
sudo ufw status
systemctl is-active ssh apache2 uji8080 squid
```
UFW harus `Status: active`, dan semua layanan harus `active`. Ini penting: kalau port 8080 nanti tidak bisa diakses padahal layanannya hidup, berarti **firewall yang memblokir**.

Kalau `uji8080` tidak aktif:
```bash
sudo systemd-run --unit=uji8080 --uid=nobody /usr/bin/python3 -m http.server 8080 --directory /srv/uji
```

### 5B. Tes dari laptop **[PS]**

```powershell
ping 192.168.56.101
curl.exe -I -m 5 http://192.168.56.101
curl.exe -I -m 5 http://192.168.56.101:8080
curl.exe -I -m 5 http://192.168.56.101:3128
ssh nkmllone@192.168.56.101
```

| Tes | Hasil yang diharapkan | Alasan |
|---|---|---|
| Ping | `Reply` | UFW secara bawaan mengizinkan ping |
| Port 80 | `200 OK` | Diizinkan |
| Port 8080 | `curl: (28)` timeout | Ditolak oleh aturan `deny` |
| Port 3128 | `curl: (28)` timeout | Kena `default deny` |
| SSH | Bisa login | IP laptop diizinkan |

Timeout di sini **bukan error**, justru itu buktinya. `deny` membuang paket tanpa membalas.

### 5C. Cek log firewall **[VM]**

```bash
sudo journalctl -k | grep "UFW BLOCK" | grep -E "DPT=(8080|3128)" | tail -n 6
```
Cari `SRC=` (IP laptop) dan `DPT=` (port tujuan yang diblokir). Kalau layar terlalu sempit dan baris kepotong, pakai versi ringkas:
```bash
sudo journalctl -k | grep "UFW BLOCK" | grep -E "DPT=(8080|3128)" | tail -n 6 | sed -E 's/^(\w+ +[0-9]+ [0-9:]+).*(SRC=[0-9.]+) (DST=[0-9.]+).*(DPT=[0-9]+).*/\1 \2 \3 \4/'
```

### 5D. Tes tambahan: SSH ditolak dari IP yang tidak diizinkan

Tujuannya membuktikan **least privilege**: SSH hanya terbuka untuk satu IP.

1. **[VM]** Keluar dari semua sesi SSH, lalu login di **jendela VM VirtualBox**. Hapus aturan SSH sementara:
   ```bash
   sudo ufw delete allow from 192.168.56.1 to any port 22 proto tcp
   sudo ufw status
   ```
   Baris `22/tcp` harus hilang.
2. **[PS]** Tes dari laptop:
   ```powershell
   ssh -o ConnectTimeout=5 nkmllone@192.168.56.101
   ```
   Hasil yang diharapkan: `Connection timed out`, tanpa diminta password.
3. **[VM]** Cek log:
   ```bash
   sudo journalctl -k | grep "UFW BLOCK" | grep "DPT=22" | tail -n 3
   ```
   Harus ada baris `[UFW BLOCK]` dengan `DPT=22` dan `SRC=` IP laptop.
4. **[VM]** **Kembalikan aturan SSH. Jangan dilewat.**
   ```bash
   sudo ufw allow from 192.168.56.1 to any port 22 proto tcp comment 'SSH hanya dari laptop'
   sudo ufw status
   ```
   Urutan baris di `ufw status` bisa berubah, fungsinya sama.
5. **[PS]** Tes lagi `ssh nkmllone@192.168.56.101`. Harus bisa login. Setelah masuk, ketik `exit`.

### Hasil yang didapat (VM contoh)

| Tes | Sebelum UFW | Sesudah UFW | Penjelasan |
|---|---|---|---|
| Ping | Reply | Reply, 0% loss | ICMP diizinkan bawaan UFW |
| Port 80 (Apache) | `200 OK` | `200 OK` | Diizinkan |
| Port 8080 (Python) | `200 OK` | Timeout | Layanan hidup, diblokir `deny` |
| Port 3128 (Squid) | Ada balasan | Timeout | Kena `default deny` |
| SSH (22) dari laptop | Login | Login | IP laptop diizinkan |
| SSH (22), aturan dihapus | - | Timeout, log `UFW BLOCK` `DPT=22` | Tanpa izin, kena `default deny` |

### Error dan solusi

| Status | Error / gejala | Penyebab | Solusi |
|---|---|---|---|
| Dialami | `Sudo is disabled on this machine` | `sudo` dijalankan di PowerShell Windows | Perintah `sudo`, `ufw`, `systemctl` dijalankan di **[VM]** |
| Dialami | `sysmtemctl : The term ... is not recognized` | Salah ketik | Yang benar `systemctl` |
| Dialami | `curl: option -m: expected a proper numerical parameter` | Angka detik setelah `-m` ketinggalan | `curl.exe -I -m 5 http://...` |
| Dialami | `ERROR: Invalid token 'any'` saat `ufw delete` | Urutan kata salah (`any to port`) | Yang benar `from IP to any port 22 proto tcp` |
| Dialami | `grep: tail: No such file or directory` | Tanda `\|` sebelum `tail` ketinggalan | Tambahkan `\|` |
| Dialami | Tes SSH "berhasil" padahal aturan sudah dihapus, `Last login ... from 192.168.56.101` | `ssh` dijalankan dari dalam VM, lalu lintas lewat loopback | Jalankan tes dari **[PS]** |
| Kemungkinan | Tidak ada baris `UFW BLOCK` di log | Logging mati, atau belum ada percobaan akses | `sudo ufw logging low`, ulangi tes dari laptop |
| Kemungkinan | Port 8080 masih `200 OK` setelah firewall | UFW tidak aktif atau aturan `deny` belum ada | Cek `sudo ufw status verbose` |
| Kemungkinan | `uji8080` tidak aktif setelah VM restart | Layanan sementara hilang saat restart | Jalankan lagi `systemd-run` (5A) |
| Kemungkinan | SSH tidak bisa login setelah aturan dikembalikan | IP laptop berbeda dari yang ditulis di aturan | Cek IP laptop (`ipconfig`), sesuaikan aturan |
| Kemungkinan | Salah menghapus aturan lain | Salah nomor atau salah perintah | `sudo ufw status numbered`, lalu tambahkan lagi aturan yang terhapus |

---

## Langkah 6: Analisis least privilege dan dampak aturan

Langkah ini berupa analisis tertulis. Tidak ada perintah baru di VM. Bahannya adalah hasil tes di Langkah 3 dan 5.

### Penerapan least privilege

| Aturan / pengaturan | Prinsip | Bukti dari pengujian |
|---|---|---|
| `default deny incoming` | Semua tertutup kecuali diizinkan | Port 3128 (Squid) timeout padahal layanannya `active` |
| SSH hanya dari IP laptop | Akses dibatasi sumbernya | Aturan dihapus, SSH dari laptop timeout, lalu diizinkan lagi setelah dikembalikan |
| Port 80 dibuka | Hanya yang memang perlu dilayani | `200 OK` sebelum dan sesudah firewall |
| `deny log 8080/tcp` | Port uji ditutup dan dicatat | Log `[UFW BLOCK]` dengan `DPT=8080` |
| Web uji jalan sebagai `nobody` | Hak akses proses seminimal mungkin | Dijalankan dengan `--uid=nobody` |

### Dampak aturan

| Dampak | Penjelasan |
|---|---|
| Layanan hidup tidak berarti terjangkau | `ss -tlnp` menunjukkan 8080 dan 3128 `LISTEN`, tapi dari luar timeout |
| `deny` terasa seperti timeout | Paket dibuang tanpa balasan. `reject` akan membalas penolakan dengan cepat |
| Ada efek ke layanan lain | DNS (`53`) dan Squid (`3128`) ikut tertutup dari luar. Untuk praktikum lain, matikan sementara dengan `ufw disable` |
| Loopback tidak diblokir | SSH dari VM ke IP-nya sendiri tetap tersambung, karena lalu lintas lokal dibiarkan |

### Hubungan dengan konsep sistem operasi

- UFW adalah antarmuka yang disederhanakan untuk filter paket di kernel Linux (netfilter, lewat iptables/nftables). Paket diperiksa di kernel **sebelum** sampai ke proses di user space seperti `sshd` atau `apache2`.
- Layanan dan firewall adalah dua hal terpisah: `systemctl` mengatur proses berjalan atau tidak, UFW mengatur siapa yang boleh mencapainya.
- Pemisahan hak akses proses (`nobody`) dan pembatasan akses jaringan (UFW) adalah dua lapis penerapan least privilege.

### Keterbatasan (untuk bab Pembahasan)

- `deny 8080` sebenarnya tumpang tindih dengan `default deny`. Gunanya menambah **pencatatan log** dan **dokumentasi**.
- Koneksi keluar masih `allow` demi kemudahan `apt` dan update. Versi yang lebih ketat menolak keluar juga.
- Port 80 terbuka untuk semua alamat (`Anywhere`) karena web server memang harus bisa diakses.
- Pembatasan berdasarkan IP bergantung pada IP laptop yang stabil.
- Pengujian hanya dari satu mesin (laptop) di jaringan lab Host-only, jadi belum mencakup serangan atau skenario jaringan yang lebih luas.

---

## Langkah 7 (menyusul): Laporan dan berkas pendukung

Daftar yang perlu disiapkan, sesuai penugasan:

- [ ] Laporan PDF, 10-15 halaman (di luar sampul, daftar isi, lampiran, daftar pustaka), A4, Times New Roman 12, spasi 1,15, margin 2,5 cm
- [ ] Diagram topologi dan alur pengujian (dibuat sendiri)
- [ ] Bukti: screenshot terminal sebelum dan sesudah, log
- [ ] Berkas pendukung: daftar perintah/script, konfigurasi, README
- [ ] Minimal 5 sumber rujukan, semua dirujuk di dalam naskah
- [ ] Refleksi individu tiap anggota dan pembagian tugas
- [ ] Presentasi dan demo langsung, plus skenario cadangan
