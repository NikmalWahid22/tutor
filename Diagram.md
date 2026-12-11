# DIAGRAM: SetorHijau

| Diagram | Format | Buka di |
|---|---|---|
| Flowchart, sequence | Mermaid | https://mermaid.live |
| Use case, activity | PlantUML | https://www.plantuml.com/plantuml |

Cara pakai: salin isi kotak kode (tanpa tanda ```), tempel di situs, lalu download PNG.

Diagram setoran dan penarikan menggambarkan rancangan di PRD. Fiturnya dibuat di Phase 2, jadi cocokkan lagi sebelum laporan dikumpulkan.

## 1. Flowchart sistem
```mermaid
flowchart TD
    A([Mulai]) --> B{Sudah punya akun?}
    B -- Tidak --> C[/Isi form daftar/]
    C --> D[Simpan akun sebagai nasabah]
    B -- Ya --> E[/Isi email dan password/]
    E --> F{Data benar?}
    F -- Tidak --> G[/Tampilkan pesan gagal/]
    G --> E
    F -- Ya --> H{Role admin?}
    D --> I
    H -- Tidak --> I[Dashboard nasabah]
    H -- Ya --> J[Dashboard admin]
    I --> K[/Pilih menu: setor, riwayat, tarik saldo/]
    J --> L[/Pilih menu: setoran, penarikan, harga, nasabah/]
    K --> M[Logout]
    L --> M
    M --> N([Selesai])
```

## 2. Use case diagram
```plantuml
@startuml
left to right direction
actor Nasabah
actor Admin
rectangle "SetorHijau" {
  usecase "Daftar" as U0
  usecase "Login / Logout" as U1
  usecase "Lihat dashboard saldo" as U2
  usecase "Lihat harga sampah" as U3
  usecase "Ajukan setoran" as U4
  usecase "Lihat riwayat" as U5
  usecase "Ajukan penarikan" as U6
  usecase "Lihat ringkasan" as U7
  usecase "Verifikasi setoran" as U8
  usecase "Proses penarikan" as U9
  usecase "Kelola jenis dan harga" as U10
  usecase "Lihat data nasabah" as U11
}
Nasabah -- U0
Nasabah -- U1
Nasabah -- U2
Nasabah -- U3
Nasabah -- U4
Nasabah -- U5
Nasabah -- U6
U1 -- Admin
U7 -- Admin
U8 -- Admin
U9 -- Admin
U10 -- Admin
U11 -- Admin
@enduml
```

## 3. Activity diagram

### 3.1 Setor sampah
```plantuml
@startuml
|Nasabah|
start
:Pilih jenis sampah;
:Isi perkiraan berat;
|Sistem|
:Tampilkan estimasi nilai;
|Nasabah|
:Ajukan setoran;
|Sistem|
:Simpan dengan status "menunggu";
|Nasabah|
:Bawa sampah ke bank sampah;
|Admin|
:Timbang dan periksa sampah;
if (Sampah diterima?) then (ya)
  :Isi berat asli dan verifikasi;
  |Sistem|
  :Hitung total = berat x harga;
  :Status "terverifikasi";
  :Saldo nasabah bertambah;
else (tidak)
  |Admin|
  :Tolak setoran;
  |Sistem|
  :Status "ditolak";
endif
|Nasabah|
:Lihat status di riwayat;
stop
@enduml
```

### 3.2 Tarik saldo
```plantuml
@startuml
|Nasabah|
start
:Isi nominal dan metode;
|Sistem|
:Cek minimal dan saldo tersedia;
if (Valid?) then (ya)
  :Simpan dengan status "menunggu";
  |Admin|
  :Periksa pengajuan;
  if (Disetujui?) then (ya)
    :Serahkan uang tunai / transfer;
    :Setujui penarikan;
    |Sistem|
    :Status "disetujui";
    :Saldo berkurang;
  else (tidak)
    |Admin|
    :Tolak penarikan;
    |Sistem|
    :Status "ditolak";
    :Saldo tersedia kembali;
  endif
else (tidak)
  |Sistem|
  :Tampilkan pesan error;
endif
|Nasabah|
:Lihat hasil;
stop
@enduml
```

## 4. Sequence diagram

Sequence diagram ditulis sebagai alur utama (jalur berhasil). Kasus gagal atau ditolak dicatat lewat Note, dan percabangan lengkapnya ada di flowchart dan activity diagram.

### 4.1 Login
```mermaid
sequenceDiagram
    actor U as Pengguna
    participant R as Aplikasi React
    participant A as Supabase Auth
    participant D as Database
    U->>R: Isi email dan password
    R->>A: signInWithPassword()
    A-->>R: Sesi login
    R->>D: Ambil profil (nama, role)
    D-->>R: Data profil
    R-->>U: Tampilkan dashboard sesuai role
    Note over U,A: Jika data salah, tampil pesan "Login gagal"
```

### 4.2 Setor dan verifikasi
```mermaid
sequenceDiagram
    actor N as Nasabah
    actor M as Admin
    participant R as Aplikasi React
    participant D as Database Supabase
    N->>R: Pilih jenis dan perkiraan berat
    R->>D: Insert setoran
    D-->>R: Status menunggu
    R-->>N: Setoran berhasil diajukan
    N->>M: Serahkan sampah
    M->>R: Isi berat asli
    R->>D: verifikasi_setoran(id, setuju, berat)
    D->>D: Cek role admin dan status
    D->>D: Hitung total, status terverifikasi
    D-->>R: Berhasil
    R-->>M: Tampilkan hasil
    Note over M,D: Jika sampah ditolak, status jadi "ditolak"
```

### 4.3 Tarik saldo
```mermaid
sequenceDiagram
    actor N as Nasabah
    actor M as Admin
    participant R as Aplikasi React
    participant D as Database Supabase
    N->>R: Isi nominal dan metode
    R->>D: ajukan_penarikan(nominal, metode, info)
    D->>D: Cek minimal dan saldo tersedia
    D-->>R: Status menunggu
    R-->>N: Pengajuan terkirim
    M->>R: Setujui atau tolak
    R->>D: proses_penarikan(id, setuju)
    D->>D: Ubah status
    D-->>R: Berhasil
    R-->>M: Tampilkan hasil
    Note over N,D: Jika nominal/saldo tidak valid, tampil pesan error
```
