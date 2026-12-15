# Halaman Admin: Daftar Nasabah

**PIC:** Rehan  
**Branch:** `fitur/admin-nasabah`  
**Tujuan:** Petugas melihat semua nasabah beserta kontak, saldo, total berat, dan tanggal daftar, serta bisa mencari berdasarkan nama atau nomor HP.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`.
- Ada **akun admin** (peran `admin`) di Supabase; minta Nikmal. Akun admin tidak bisa dibuat lewat halaman Daftar.
- Ada beberapa **akun nasabah** (daftar lewat `/daftar`), sebagian sudah punya setoran terverifikasi dan penarikan disetujui supaya saldonya bervariasi.
- Tidak ada SQL baru: admin sudah boleh membaca semua `profiles` dan view `saldo_nasabah`.

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Nasabah.jsx` | `src/pages/admin/` | timpa |
| `cariNasabah.js` | `src/components/nasabah/` | baru |
| `useDaftarNasabah.js` | `src/components/nasabah/` | baru |
| `KolomCari.jsx` | `src/components/nasabah/` | baru |
| `TabelNasabah.jsx` | `src/components/nasabah/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/admin/Nasabah.jsx`

```jsx
import { useState } from 'react'
import { useDaftarNasabah } from '../../components/nasabah/useDaftarNasabah'
import { cariNasabah } from '../../components/nasabah/cariNasabah'
import KolomCari from '../../components/nasabah/KolomCari'
import TabelNasabah from '../../components/nasabah/TabelNasabah'
import Card from '../../components/ui/Card'

export default function Nasabah() {
  const { daftar, error } = useDaftarNasabah()
  const [kata, setKata] = useState('')

  if (daftar === null) return <p>Memuat...</p>

  const hasil = cariNasabah(daftar, kata)

  return (
    <div className="space-y-4">
      <div className="flex flex-wrap items-start justify-between gap-3">
        <div>
          <h1 className="text-2xl font-bold">Daftar Nasabah</h1>
          <p className="mt-1 text-sm text-muted">{daftar.length} nasabah terdaftar.</p>
        </div>
        <KolomCari nilai={kata} onUbah={setKata} />
      </div>

      {error && <p role="status" className="text-sm font-semibold text-red-700">{error}</p>}

      <Card className="px-3 py-4 md:px-3">
        {hasil.length > 0 ? (
          <TabelNasabah daftar={hasil} />
        ) : (
          <div className="py-10 text-center text-sm text-muted">
            {daftar.length === 0 ? (
              <p>Belum ada nasabah terdaftar.</p>
            ) : (
              <>
                <p>Tidak ada nasabah yang cocok dengan pencarian.</p>
                <button type="button" onClick={() => setKata('')} className="mt-3 rounded-full border border-outline bg-white px-4 py-2 text-xs font-semibold transition hover:bg-background">
                  Hapus pencarian
                </button>
              </>
            )}
          </div>
        )}
      </Card>
    </div>
  )
}
```

### `src/components/nasabah/cariNasabah.js`

```js
// cocokkan kata kunci dengan nama, atau dengan nomor HP (tanda "-" dan spasi diabaikan)
export function cariNasabah(daftar, kata) {
  const q = kata.trim().toLowerCase()
  if (!q) return daftar
  const angka = q.replace(/\D/g, '')
  return daftar.filter(
    (n) => n.nama.toLowerCase().includes(q) || (angka && (n.no_hp ?? '').replace(/\D/g, '').includes(angka)),
  )
}
```

### `src/components/nasabah/useDaftarNasabah.js`

```js
import { useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'

// profil nasabah digabung dengan saldo dan total berat dari view saldo_nasabah; RLS hanya mengizinkan admin membaca semuanya
export function useDaftarNasabah() {
  const [hasil, setHasil] = useState({ daftar: null, error: '' })

  useEffect(() => {
    Promise.all([
      supabase.from('profiles').select('id, nama, no_hp, alamat, created_at').eq('role', 'nasabah').order('nama'),
      supabase.from('saldo_nasabah').select('nasabah_id, saldo, total_berat'),
    ]).then(([profil, saldo]) => {
      if (profil.error || saldo.error) {
        setHasil({ daftar: [], error: 'Gagal memuat data nasabah.' })
        return
      }
      const perId = new Map(saldo.data.map((s) => [s.nasabah_id, s]))
      setHasil({
        daftar: profil.data.map((p) => ({ ...p, saldo: perId.get(p.id)?.saldo ?? 0, total_berat: perId.get(p.id)?.total_berat ?? 0 })),
        error: '',
      })
    })
  }, [])

  return hasil
}
```

### `src/components/nasabah/KolomCari.jsx`

```jsx
import { Search } from 'lucide-react'

export default function KolomCari({ nilai, onUbah }) {
  return (
    <label className="relative block w-full sm:w-72">
      <span className="sr-only">Cari nasabah</span>
      <Search size={16} aria-hidden="true" className="absolute left-4 top-1/2 -translate-y-1/2 text-primary" />
      <input
        type="search"
        value={nilai}
        maxLength={50}
        onChange={(e) => onUbah(e.target.value)}
        placeholder="Cari nama atau nomor HP..."
        className="h-11 w-full rounded-full border border-outline bg-white pl-11 pr-4 text-sm outline-none placeholder:text-muted/70 focus:ring-2 focus:ring-primary"
      />
    </label>
  )
}
```

### `src/components/nasabah/TabelNasabah.jsx`

```jsx
import { kg, rupiah } from '../../lib/format'

const KOLOM = 'md:grid-cols-[minmax(0,1.3fr)_minmax(0,1.2fr)_minmax(0,2fr)_minmax(0,1.1fr)_minmax(0,0.9fr)_minmax(0,1.1fr)]'
const judul = ['Nama', 'No. HP', 'Alamat', 'Saldo', 'Total Berat', 'Tanggal Daftar']
const tanggal = (t) => new Date(t).toLocaleDateString('id-ID', { day: '2-digit', month: 'short', year: 'numeric' })

export default function TabelNasabah({ daftar }) {
  return (
    <div>
      <div className={`hidden gap-4 border-b border-outline px-3 pb-3 text-xs font-semibold text-muted md:grid ${KOLOM}`}>
        {judul.map((j, i) => (
          <span key={j} className={i >= 3 ? 'text-right' : ''}>{j}</span>
        ))}
      </div>
      <ul>
        {daftar.map((n) => (
          <li key={n.id} className={`border-b border-outline px-3 py-3 last:border-0 md:grid md:items-center md:gap-4 md:border-0 md:rounded-xl ${KOLOM}`}>
            <div className="flex items-start justify-between gap-3 md:contents">
              <p className="min-w-0 truncate text-sm font-semibold md:font-normal">{n.nama}</p>
              <p className="shrink-0 text-sm font-bold md:hidden">{rupiah(n.saldo)}</p>
            </div>
            <p className="truncate text-xs text-muted md:text-sm">{n.no_hp || '—'}</p>
            <p className="truncate text-xs text-muted md:text-sm">{n.alamat || '—'}</p>
            <p className="hidden text-right font-bold md:block">{rupiah(n.saldo)}</p>
            <p className="mt-1 text-xs text-muted md:mt-0 md:text-right md:text-sm md:text-inherit">
              <span className="md:hidden">Total berat </span>{kg(n.total_berat)}
            </p>
            <p className="text-xs text-muted md:text-right md:text-sm">
              <span className="md:hidden">Daftar </span>{tanggal(n.created_at)}
            </p>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/admin-nasabah
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(admin): halaman daftar nasabah"
git push -u origin fitur/admin-nasabah
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **admin**, buka `/admin/nasabah`. Jumlah di bawah judul ("N nasabah terdaftar.") sama dengan jumlah baris `role = nasabah` di tabel `profiles`. Akun admin tidak ikut dihitung.
2. Cocokkan satu nasabah dengan Supabase: nama, no. HP, alamat, dan tanggal daftar sama dengan tabel `profiles`.
3. Saldo harus sama dengan total setoran terverifikasi dikurangi penarikan yang disetujui. Total Berat sama dengan jumlah `berat_asli` setoran terverifikasi. Cek juga di view `saldo_nasabah` (Table Editor).
4. Nasabah yang belum punya transaksi tampil `Rp0` dan `0 kg`. Nasabah yang tidak mengisi no. HP atau alamat tampil tanda "—".
5. Ketik sebagian nama di kolom cari (misalnya `bu`). Daftar menyempit. Ketik nomor HP tanpa tanda strip (misalnya `0812`) dan daftar menyempit juga.
6. Ketik kata yang tidak ada. Muncul "Tidak ada nasabah yang cocok dengan pencarian." dan tombol **Hapus pencarian** mengembalikan semua baris.
7. Buat nasabah baru lewat `/daftar`, lalu muat ulang halaman ini. Jumlah bertambah satu dan nasabah baru tampil dengan `Rp0`.
8. **Tes akses:** login sebagai nasabah lalu buka `/admin/nasabah` langsung lewat alamat. Nasabah tidak boleh bisa melihat daftar ini, dan di Supabase nasabah hanya bisa membaca profilnya sendiri.
9. Persempit browser sampai selebar HP. Tiap nasabah menjadi satu blok ringkas dan tidak ada geser samping.

## 5. Selesai jika

- Daftar, saldo, dan total berat sama dengan data di Supabase.
- Pencarian nama dan nomor HP berfungsi, termasuk keadaan tidak ada hasil.
- Nasabah tidak bisa melihat halaman dan data ini.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Halaman ini hanya membaca data (tidak ada tombol ubah atau hapus), jadi tidak ada risiko merusak data.
- Keamanan ada di server: hanya admin yang bisa membaca semua `profiles` dan `saldo_nasabah` (aturan RLS). Menyembunyikan menu saja tidak cukup, dan di sini yang menjaga adalah database.
- Beda dari desain Stitch: lonceng notifikasi tidak dipasang; "48 nasabah aktif terdaftar di Bank Sampah Melati RW 04" menjadi "N nasabah terdaftar." (angka dari database; "aktif" dan nama bank sampah tidak ada datanya).
- Daftar diurutkan berdasarkan nama, dan semua nasabah dimuat sekaligus. Cukup untuk ratusan nasabah; untuk ribuan perlu paging, belum dibuat.
- Pencarian dilakukan di browser pada data yang sudah dimuat.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| "Gagal memuat data nasabah." | Salah satu dari dua query gagal | Buka Console (F12) dan lihat permintaan merah di tab Network; kirim pesannya ke Nikmal |
| Daftar kosong padahal ada nasabah | Akun bukan admin sehingga RLS menyembunyikan baris | Cek kolom `role` akun di tabel `profiles` |
| Semua saldo `Rp0` padahal ada setoran | View `saldo_nasabah` tidak terbaca atau belum ada setoran terverifikasi | Cek tabel `setoran` dan view di Supabase |
