# Halaman Admin: Harga Sampah

**PIC:** Rehan  
**Branch:** `fitur/admin-harga`  
**Tujuan:** Petugas menambah jenis sampah, mengubah harga per kg, dan mengaktifkan atau menonaktifkan jenis. Harga dibaca nasabah di Beranda dan Setor.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`.
- Ada **akun admin** (peran `admin`) di Supabase; minta Nikmal. Akun admin tidak bisa dibuat lewat halaman Daftar.
- **SQL dulu, kode kemudian:** buka Supabase → SQL Editor, tempel isi `docs/09-validasi-jenis-sampah.sql` (file ini dari Nikmal), lalu **Run**. Harus selesai tanpa error. Aman dijalankan berulang. Tanpa ini, batas panjang nama dan harga maksimal belum berlaku di server. Kalau kamu belum punya akses Supabase, minta Nikmal menjalankannya.
- `Modal.jsx` adalah komponen umum di `src/components/ui/` dan dipakai juga oleh halaman lain nanti. Jangan diubah sendiri.

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Modal.jsx` | `src/components/ui/` | baru |
| `HargaSampah.jsx` | `src/pages/admin/` | timpa |
| `useJenisSampah.js` | `src/components/harga/` | baru |
| `TabelJenis.jsx` | `src/components/harga/` | baru |
| `FormJenis.jsx` | `src/components/harga/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/components/ui/Modal.jsx`

```jsx
import { useEffect } from 'react'
import { createPortal } from 'react-dom'
import { X } from 'lucide-react'

// jendela di tengah layar: Esc, tombol X, dan klik di luar kotak menutupnya (kecuali sedang mengirim)
export default function Modal({ judul, ikon: Ikon, sibuk = false, onTutup, children }) {
  useEffect(() => {
    const tutup = (e) => e.key === 'Escape' && !sibuk && onTutup()
    window.addEventListener('keydown', tutup)
    return () => window.removeEventListener('keydown', tutup)
  }, [sibuk, onTutup])

  return createPortal(
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4" onClick={() => !sibuk && onTutup()}>
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="judul-modal"
        onClick={(e) => e.stopPropagation()}
        className="max-h-full w-full max-w-md overflow-y-auto rounded-3xl bg-white p-6 shadow-xl"
      >
        <div className="flex items-center gap-3">
          {Ikon && (
            <span className="flex size-10 shrink-0 items-center justify-center rounded-full bg-secondary text-primary">
              <Ikon size={18} aria-hidden="true" />
            </span>
          )}
          <h2 id="judul-modal" className="flex-1 font-bold leading-tight">{judul}</h2>
          <button
            type="button"
            aria-label="Tutup"
            disabled={sibuk}
            onClick={onTutup}
            className="flex size-9 shrink-0 items-center justify-center rounded-full bg-background transition hover:bg-outline/50"
          >
            <X size={16} aria-hidden="true" />
          </button>
        </div>
        {children}
      </div>
    </div>,
    document.body,
  )
}
```

### `src/pages/admin/HargaSampah.jsx`

```jsx
import { useState } from 'react'
import { Plus, Tag } from 'lucide-react'
import { supabase } from '../../lib/supabase'
import { useJenisSampah } from '../../components/harga/useJenisSampah'
import TabelJenis from '../../components/harga/TabelJenis'
import FormJenis from '../../components/harga/FormJenis'
import Modal from '../../components/ui/Modal'
import Card from '../../components/ui/Card'

function pesanGalat(error) {
  if (error.code === '23505') return 'Nama jenis sudah ada.'
  if (error.code === '23514') return 'Nama (1–50 huruf) atau harga (1–1.000.000) tidak valid.'
  return 'Gagal menyimpan: ' + error.message
}

export default function HargaSampah() {
  const { daftar, error, muat } = useJenisSampah()
  const [form, setForm] = useState(null) // null = tertutup, { awal } = terbuka (awal null = tambah)
  const [galat, setGalat] = useState('')
  const [mengirim, setMengirim] = useState(false)
  const [pesan, setPesan] = useState('')

  function buka(awal) {
    setGalat('')
    setForm({ awal })
  }

  async function simpan(nilai) {
    setMengirim(true)
    setGalat('')
    const tabel = supabase.from('jenis_sampah')
    const { error } = form.awal ? await tabel.update(nilai).eq('id', form.awal.id) : await tabel.insert(nilai)
    setMengirim(false)
    if (error) {
      setGalat(pesanGalat(error))
      return
    }
    setPesan(form.awal ? 'Perubahan tersimpan.' : 'Jenis sampah ditambahkan.')
    setForm(null)
    muat()
  }

  if (daftar === null) return <p>Memuat...</p>

  return (
    <div className="space-y-4">
      <div className="flex flex-wrap items-start justify-between gap-3">
        <div>
          <h1 className="text-2xl font-bold">Harga Sampah</h1>
          <p className="mt-1 text-sm text-muted">Atur daftar jenis sampah dan tarif per kilogram yang berlaku untuk nasabah.</p>
        </div>
        <button
          type="button"
          onClick={() => buka(null)}
          className="flex h-11 items-center gap-2 rounded-full bg-primary px-5 text-sm font-semibold text-white transition hover:opacity-90 active:scale-[0.98]"
        >
          <Plus size={16} aria-hidden="true" /> Tambah Jenis
        </button>
      </div>

      {(pesan || error) && (
        <p role="status" className={`text-sm font-semibold ${error ? 'text-red-700' : 'text-primary'}`}>{error || pesan}</p>
      )}

      <Card className="px-3 py-4 md:px-3">
        {daftar.length === 0 ? (
          <p className="py-10 text-center text-sm text-muted">Belum ada jenis sampah. Klik Tambah Jenis.</p>
        ) : (
          <TabelJenis daftar={daftar} onUbah={buka} />
        )}
      </Card>

      {form && (
        <Modal judul={form.awal ? 'Ubah Jenis Sampah' : 'Tambah Jenis Sampah'} ikon={Tag} sibuk={mengirim} onTutup={() => setForm(null)}>
          <FormJenis awal={form.awal} mengirim={mengirim} galat={galat} onSimpan={simpan} onBatal={() => setForm(null)} />
        </Modal>
      )}
    </div>
  )
}
```

### `src/components/harga/useJenisSampah.js`

```js
import { useCallback, useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'

export function useJenisSampah() {
  const [daftar, setDaftar] = useState(null)
  const [error, setError] = useState('')

  const muat = useCallback(async () => {
    const { data, error } = await supabase.from('jenis_sampah').select('id, nama, harga_per_kg, aktif').order('id')
    setError(error ? 'Gagal memuat jenis sampah.' : '')
    setDaftar(data ?? [])
  }, [])

  useEffect(() => {
    muat()
  }, [muat])

  return { daftar, error, muat }
}
```

### `src/components/harga/TabelJenis.jsx`

```jsx
import { Pencil } from 'lucide-react'
import { rupiah } from '../../lib/format'

const KOLOM = 'md:grid-cols-[minmax(0,2fr)_minmax(0,1.5fr)_minmax(0,1.2fr)_minmax(0,1fr)]'
const judul = ['Jenis', 'Harga per kg', 'Status', 'Aksi']

function Status({ aktif }) {
  return (
    <span className={`rounded-full px-2 py-0.5 text-xs ${aktif ? 'bg-green-100 text-green-800' : 'bg-gray-200 text-gray-600'}`}>
      {aktif ? 'Aktif' : 'Nonaktif'}
    </span>
  )
}

export default function TabelJenis({ daftar, onUbah }) {
  return (
    <div>
      <div className={`hidden gap-4 border-b border-outline px-3 pb-3 text-xs font-semibold text-muted md:grid ${KOLOM}`}>
        {judul.map((j, i) => (
          <span key={j} className={i === judul.length - 1 ? 'text-right' : ''}>{j}</span>
        ))}
      </div>
      <ul>
        {daftar.map((j) => (
          <li key={j.id} className={`flex items-center gap-3 rounded-xl px-3 py-3 md:grid md:gap-4 ${KOLOM}`}>
            <div className="min-w-0 flex-1 md:flex-none">
              <p className="truncate text-sm font-semibold md:font-normal">{j.nama}</p>
              <p className="text-xs text-muted md:hidden">{rupiah(j.harga_per_kg)}/kg</p>
            </div>
            <p className="hidden font-bold md:block">{rupiah(j.harga_per_kg)}/kg</p>
            <span className="md:justify-self-start"><Status aktif={j.aktif} /></span>
            <button
              type="button"
              onClick={() => onUbah(j)}
              aria-label={`Ubah ${j.nama}`}
              className="flex shrink-0 items-center gap-1 rounded-full border border-outline bg-white px-3 py-1 text-xs font-semibold transition hover:bg-background active:scale-95 md:justify-self-end"
            >
              <Pencil size={12} aria-hidden="true" /> Edit
            </button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### `src/components/harga/FormJenis.jsx`

```jsx
import { useState } from 'react'

const MAKS_NAMA = 50
const MAKS_HARGA = 1000000

export default function FormJenis({ awal, mengirim, galat, onSimpan, onBatal }) {
  const [nama, setNama] = useState(awal?.nama ?? '')
  const [harga, setHarga] = useState(awal?.harga_per_kg ?? '')
  const [aktif, setAktif] = useState(awal?.aktif ?? true)

  function kirim(e) {
    e.preventDefault()
    onSimpan({ nama: nama.trim(), harga_per_kg: Number(harga), aktif })
  }

  const kotak = 'h-12 w-full rounded-xl border border-outline bg-white px-4 outline-none placeholder:text-muted/60 focus:ring-2 focus:ring-primary'

  return (
    <form onSubmit={kirim} className="mt-5 space-y-4">
      <label className="block">
        <span className="text-xs font-semibold">Nama Jenis</span>
        <input
          required
          maxLength={MAKS_NAMA}
          placeholder="Contoh: Minyak Jelantah"
          value={nama}
          onChange={(e) => setNama(e.target.value)}
          className={`mt-2 ${kotak}`}
        />
      </label>

      <label className="block">
        <span className="text-xs font-semibold">Harga per kg</span>
        <span className="relative mt-2 block">
          <span aria-hidden="true" className="absolute inset-y-0 left-4 flex items-center text-sm text-muted">Rp</span>
          <input
            type="number"
            required
            min="1"
            max={MAKS_HARGA}
            step="1"
            placeholder="5500"
            value={harga}
            onChange={(e) => setHarga(e.target.value)}
            className={`${kotak} pl-11 pr-12 font-semibold`}
          />
          <span aria-hidden="true" className="absolute inset-y-0 right-4 flex items-center text-xs text-muted">/kg</span>
        </span>
      </label>

      <label className="flex cursor-pointer items-center justify-between gap-4 rounded-xl bg-background p-4">
        <span>
          <span className="block text-xs font-semibold">Status Aktif</span>
          <span className="block text-xs text-muted">Tampilkan di pilihan setor warga</span>
        </span>
        <input type="checkbox" role="switch" checked={aktif} onChange={(e) => setAktif(e.target.checked)} className="peer sr-only" />
        <span aria-hidden="true" className="relative h-7 w-12 shrink-0 rounded-full bg-gray-300 transition peer-checked:bg-primary peer-focus-visible:ring-2 peer-focus-visible:ring-primary peer-focus-visible:ring-offset-2 after:absolute after:left-1 after:top-1 after:size-5 after:rounded-full after:bg-white after:transition peer-checked:after:translate-x-5" />
      </label>

      {awal && <p className="text-xs text-muted">Perubahan harga berlaku untuk setoran yang diverifikasi setelah ini. Setoran yang sudah diverifikasi tidak berubah.</p>}
      {galat && <p role="alert" className="text-sm font-semibold text-red-700">{galat}</p>}

      <div className="grid grid-cols-2 gap-3 pt-1">
        <button type="button" disabled={mengirim} onClick={onBatal} className="h-12 rounded-full border border-outline bg-white text-sm font-semibold transition hover:bg-background disabled:opacity-50">
          Batal
        </button>
        <button disabled={mengirim} className="h-12 rounded-full bg-primary text-sm font-semibold text-white transition hover:opacity-90 active:scale-[0.98] disabled:opacity-50">
          {mengirim ? 'Menyimpan...' : 'Simpan'}
        </button>
      </div>
    </form>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/admin-harga
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(admin): halaman harga sampah"
git push -u origin fitur/admin-harga
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **admin**, buka `/admin/harga`. Daftar jenis, harga per kg, dan status (Aktif atau Nonaktif) sama dengan tabel `jenis_sampah` di Supabase.
2. Klik **Tambah Jenis**. Jendela muncul. Isi Nama `Minyak Jelantah` dan Harga `5500`, biarkan Status Aktif menyala, lalu **Simpan**. Muncul "Jenis sampah ditambahkan." dan jenis baru ada di daftar dan di Supabase.
3. Tambah lagi dengan nama yang sama. Muncul "Nama jenis sudah ada." dan jendela tetap terbuka.
4. Klik **Edit** pada Kardus, ubah harganya, lalu **Simpan**. Muncul "Perubahan tersimpan." Tekan **Esc** saat jendela terbuka: jendela tertutup dan tidak ada yang berubah.
5. Login sebagai **nasabah**: harga baru Kardus tampil di Beranda dan di `/app/setor`. Jenis Minyak Jelantah juga ada di pilihan setor.
6. Kembali ke admin, **nonaktifkan** satu jenis lewat Edit (matikan Status Aktif) lalu Simpan. Di akun nasabah, jenis itu hilang dari pilihan di `/app/setor`.
7. Setoran lama yang sudah **Terverifikasi** tetap menampilkan total lamanya, tidak ikut berubah karena harga diubah.
8. **Tes akses:** login sebagai nasabah lalu buka `/admin/harga` langsung lewat alamat. Nasabah tidak boleh bisa memakainya.
9. Persempit browser sampai selebar HP. Daftar menjadi satu baris ringkas per jenis, jendela tampil di tengah layar, dan tidak ada geser samping.

## 5. Selesai jika

- Jenis baru bisa ditambah dan harga bisa diubah, tersimpan di Supabase.
- Nama kembar ditolak dengan pesan jelas.
- Jenis nonaktif hilang dari pilihan setor nasabah.
- Setoran lama tidak berubah nilainya.
- Nasabah tidak bisa memakai halaman dan tidak bisa mengubah harga.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Keamanan ada di server: hanya admin yang boleh menambah atau mengubah `jenis_sampah` (aturan RLS), dan batas nama serta harga dijaga oleh SQL 09. Pembatasan di form hanya kemudahan pengguna.
- Harga dicatat ke setoran saat diverifikasi, jadi mengubah harga tidak mengubah setoran yang sudah terverifikasi.
- Tidak ada tombol hapus. Jenis yang tidak dipakai lagi dinonaktifkan supaya riwayat setoran tetap utuh. Fitur hapus (hanya untuk jenis yang belum pernah dipakai) bisa ditambahkan nanti oleh Nikmal; jangan dibuat sendiri.
- Beda dari desain Stitch: lonceng notifikasi tidak dipasang.
- Perbedaan huruf besar-kecil belum dianggap nama kembar ("kardus" dan "Kardus" bisa sama-sama ada).
- File lama `src/components/admin/FormJenis.jsx` sudah tidak dipakai. Hapus setelah `npm run build` lolos (`git rm src/components/admin/FormJenis.jsx`).

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| "Nama (1–50 huruf) atau harga (1–1.000.000) tidak valid." | Nama atau harga melewati batas yang dijaga SQL 09 | Perbaiki isiannya |
| `permission denied` atau `new row violates row-level security` | Login bukan admin | Pakai akun admin; cek kolom `role` di tabel `profiles` |
| Harga baru tidak tampil di akun nasabah | Halaman nasabah belum dimuat ulang | Muat ulang halaman (F5) |
| Jendela tampil di tempat aneh atau tertutup menu | `Modal.jsx` tidak sama dengan kode di bagian 2 | Samakan persis |
