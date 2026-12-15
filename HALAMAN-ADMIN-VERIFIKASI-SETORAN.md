# Halaman Admin: Verifikasi Setoran

**PIC:** Rehan  
**Branch:** `fitur/admin-verifikasi-setoran`  
**Tujuan:** Petugas menimbang setoran, mengisi berat asli, lalu memverifikasi atau menolak. Nilai dicatat oleh fungsi `verifikasi_setoran` di server.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`.
- Ada **akun admin** (peran `admin`) di Supabase; minta Nikmal. Akun admin tidak bisa dibuat lewat halaman Daftar.
- Ada satu **akun nasabah** untuk membuat setoran tes (daftar lewat `/daftar`) dan minimal satu jenis sampah aktif di tabel `jenis_sampah`.
- Tidak ada SQL baru: fungsi `verifikasi_setoran` sudah ada dari `05-supabase-schema.sql`.

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `VerifikasiSetoran.jsx` | `src/pages/admin/` | timpa |
| `useDaftarSetoran.js` | `src/components/verifikasi/` | baru |
| `TabelSetoran.jsx` | `src/components/verifikasi/` | baru |
| `PanelPenimbangan.jsx` | `src/components/verifikasi/` | baru |
| `FormTimbang.jsx` | `src/components/verifikasi/` | baru |
| `DetailSelesai.jsx` | `src/components/verifikasi/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/admin/VerifikasiSetoran.jsx`

```jsx
import { useEffect, useRef, useState } from 'react'
import { supabase } from '../../lib/supabase'
import { useDaftarSetoran } from '../../components/verifikasi/useDaftarSetoran'
import TabelSetoran from '../../components/verifikasi/TabelSetoran'
import PanelPenimbangan from '../../components/verifikasi/PanelPenimbangan'
import Card from '../../components/ui/Card'

export default function VerifikasiSetoran() {
  const { daftar, error, muat } = useDaftarSetoran()
  const [dipilihId, setDipilihId] = useState(null)
  const [pesan, setPesan] = useState(null) // { ok, teks }
  const [mengirim, setMengirim] = useState(false)
  const panel = useRef(null)

  const dipilih = daftar?.find((s) => s.id === dipilihId)

  // di HP panel tampil di atas daftar; gulung ke sana saat sebuah setoran dipilih
  useEffect(() => {
    if (dipilihId && window.matchMedia('(max-width: 1023px)').matches) panel.current?.scrollIntoView({ block: 'start' })
  }, [dipilihId])

  async function proses(setuju, berat) {
    setMengirim(true)
    setPesan(null)
    const { error } = await supabase.rpc('verifikasi_setoran', { p_id: dipilihId, p_setuju: setuju, p_berat: berat })
    setMengirim(false)
    if (error) setPesan({ ok: false, teks: 'Gagal: ' + error.message })
    else setPesan({ ok: true, teks: setuju ? 'Setoran diverifikasi.' : 'Setoran ditolak.' })
    setDipilihId(null)
    muat()
  }

  if (daftar === null) return <p>Memuat...</p>

  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Verifikasi Setoran</h1>
        <p className="mt-1 text-sm text-muted">Pilih baris setoran untuk menimbang berat asli dan memverifikasi nilai tabungan warga.</p>
      </div>

      {(pesan || error) && (
        <p role="status" className={`text-sm font-semibold ${pesan?.ok ? 'text-primary' : 'text-red-700'}`}>
          {pesan?.teks ?? error}
        </p>
      )}

      <div className="grid grid-cols-1 items-start gap-4 lg:grid-cols-[3fr_2fr]">
        <Card className="px-3 py-4 md:px-3">
          {daftar.length === 0 ? (
            <p className="py-10 text-center text-sm text-muted">Belum ada setoran.</p>
          ) : (
            <TabelSetoran daftar={daftar} dipilihId={dipilihId} onPilih={setDipilihId} />
          )}
        </Card>
        <div ref={panel} className={`order-first scroll-mt-20 lg:order-none ${dipilih ? '' : 'hidden lg:block'}`}>
          <PanelPenimbangan setoran={dipilih} mengirim={mengirim} onProses={proses} />
        </div>
      </div>
    </div>
  )
}
```

### `src/components/verifikasi/useDaftarSetoran.js`

```js
import { useCallback, useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'

const KOLOM =
  'id, created_at, status, berat_estimasi, berat_asli, harga_per_kg, total, jenis_sampah(nama, harga_per_kg), nasabah:profiles!setoran_nasabah_id_fkey(nama)'

// semua setoran yang menunggu, ditambah 30 yang sudah diproses terakhir; yang menunggu tidak akan terpotong
export function useDaftarSetoran() {
  const [daftar, setDaftar] = useState(null)
  const [error, setError] = useState('')

  const muat = useCallback(async () => {
    const [menunggu, selesai] = await Promise.all([
      supabase.from('setoran').select(KOLOM).eq('status', 'menunggu').order('created_at', { ascending: false }),
      supabase.from('setoran').select(KOLOM).neq('status', 'menunggu').order('created_at', { ascending: false }).limit(30),
    ])
    if (menunggu.error || selesai.error) {
      setError('Gagal memuat setoran.')
      setDaftar([])
      return
    }
    setError('')
    setDaftar([...menunggu.data, ...selesai.data].sort((a, b) => new Date(b.created_at) - new Date(a.created_at)))
  }, [])

  useEffect(() => {
    muat()
  }, [muat])

  return { daftar, error, muat }
}
```

### `src/components/verifikasi/TabelSetoran.jsx`

```jsx
import { kg } from '../../lib/format'
import StatusBadge from '../ui/StatusBadge'

const KOLOM = 'md:grid-cols-[minmax(0,0.8fr)_minmax(0,1.4fr)_minmax(0,1.4fr)_minmax(0,1.2fr)_minmax(0,1.2fr)_minmax(0,0.9fr)]'
const judul = ['Tanggal', 'Nasabah', 'Jenis', 'Perkiraan Berat', 'Status', 'Aksi']
const tanggal = (t) => new Date(t).toLocaleDateString('id-ID', { day: '2-digit', month: 'short' })

// di HP: satu baris ringkas. Di layar lebar: tabel dengan kolom
export default function TabelSetoran({ daftar, dipilihId, onPilih }) {
  return (
    <div>
      <div className={`hidden gap-4 border-b border-outline px-3 pb-3 text-xs font-semibold text-muted md:grid ${KOLOM}`}>
        {judul.map((j, i) => (
          <span key={j} className={i === judul.length - 1 ? 'text-right' : ''}>{j}</span>
        ))}
      </div>
      <ul>
        {daftar.map((s) => {
          const aktif = s.id === dipilihId
          const menunggu = s.status === 'menunggu'
          return (
            <li
              key={s.id}
              onClick={() => onPilih(s.id)}
              className={`flex cursor-pointer items-center gap-3 rounded-xl px-3 py-3 transition md:grid md:gap-4 ${KOLOM} ${aktif ? 'bg-background' : 'hover:bg-background/60'}`}
            >
              <p className="hidden text-sm text-muted md:block">{tanggal(s.created_at)}</p>
              <div className="min-w-0 flex-1">
                <p className="truncate text-sm font-semibold md:font-normal">{s.nasabah?.nama ?? 'Nasabah'}</p>
                <p className="truncate text-xs text-muted md:hidden">
                  {tanggal(s.created_at)} · {s.jenis_sampah?.nama} · {kg(s.berat_estimasi)}
                </p>
              </div>
              <p className="hidden truncate text-sm md:block">{s.jenis_sampah?.nama}</p>
              <p className="hidden text-sm md:block">{kg(s.berat_estimasi)}</p>
              <div className="flex shrink-0 items-center gap-2 md:contents">
                <span className="md:justify-self-start"><StatusBadge status={s.status} kecil /></span>
                <button
                  type="button"
                  aria-pressed={aktif}
                  className={`rounded-full border px-4 py-1 text-xs font-semibold transition md:justify-self-end ${
                    aktif ? 'border-primary bg-primary text-white' : 'border-outline bg-white hover:bg-background'
                  }`}
                >
                  {menunggu ? 'Timbang' : 'Detail'}
                </button>
              </div>
            </li>
          )
        })}
      </ul>
    </div>
  )
}
```

### `src/components/verifikasi/PanelPenimbangan.jsx`

```jsx
import { Scale } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'
import StatusBadge from '../ui/StatusBadge'
import FormTimbang from './FormTimbang'
import DetailSelesai from './DetailSelesai'

export default function PanelPenimbangan({ setoran, mengirim, onProses }) {
  if (!setoran) {
    return (
      <Card className="flex h-fit flex-col items-center gap-3 py-12 text-center">
        <span className="flex size-12 items-center justify-center rounded-full bg-background text-primary">
          <Scale size={22} aria-hidden="true" />
        </span>
        <h2 className="font-semibold">Panel Penimbangan</h2>
        <p className="max-w-xs text-sm text-muted">Pilih salah satu setoran dari daftar untuk menimbang dan memverifikasinya.</p>
      </Card>
    )
  }

  const menunggu = setoran.status === 'menunggu'
  return (
    <Card className="h-fit space-y-4">
      <div className="flex items-center justify-between gap-2">
        <h2 className="font-semibold">{menunggu ? 'Panel Penimbangan' : 'Detail Setoran'}</h2>
        <StatusBadge status={setoran.status} kecil />
      </div>

      <div className="rounded-xl bg-background p-4">
        <p className="font-semibold">{setoran.nasabah?.nama ?? 'Nasabah'}</p>
        <div className="mt-1 flex flex-wrap items-center justify-between gap-2 text-xs text-muted">
          <span>{setoran.jenis_sampah?.nama}</span>
          <span>Perkiraan: {kg(setoran.berat_estimasi)}</span>
        </div>
      </div>

      {menunggu ? (
        <FormTimbang key={setoran.id} setoran={setoran} mengirim={mengirim} onProses={onProses} />
      ) : (
        <DetailSelesai setoran={setoran} />
      )}
    </Card>
  )
}
```

### `src/components/verifikasi/FormTimbang.jsx`

```jsx
import { useState } from 'react'
import { CircleCheck, CircleX } from 'lucide-react'
import { rupiah } from '../../lib/format'

export default function FormTimbang({ setoran, mengirim, onProses }) {
  const [berat, setBerat] = useState('')
  const harga = setoran.jenis_sampah.harga_per_kg
  // dibulatkan seperti di database: berat 2 desimal, lalu dikali harga
  const total = Number(berat) > 0 ? Math.round((Math.round(Number(berat) * 100) / 100) * harga) : 0

  function verifikasi(e) {
    e.preventDefault()
    onProses(true, Number(berat))
  }

  function tolak() {
    if (window.confirm('Tolak setoran ini?')) onProses(false, null)
  }

  return (
    <form onSubmit={verifikasi} className="space-y-4">
      <label className="block">
        <span className="text-xs font-semibold">Berat Asli (kg)</span>
        <span className="relative mt-2 block">
          <input
            type="number"
            min="0.1"
            max="1000"
            step="0.01"
            required
            placeholder="Contoh: 1,4"
            value={berat}
            onChange={(e) => setBerat(e.target.value)}
            className="h-12 w-full rounded-xl border border-outline bg-white px-4 pr-12 font-semibold outline-none placeholder:font-normal placeholder:text-muted/60 focus:ring-2 focus:ring-primary"
          />
          <span aria-hidden="true" className="absolute inset-y-0 right-4 flex items-center text-xs text-muted">kg</span>
        </span>
      </label>

      <div className="flex items-center justify-between border-t border-outline pt-4 text-sm">
        <span className="text-muted">Harga per kg</span>
        <span className="font-semibold">{rupiah(harga)}/kg</span>
      </div>

      <div>
        <p className="text-xs text-muted">Total Dihitung Otomatis</p>
        <p data-testid="total" className="mt-1 text-4xl font-bold text-primary">{rupiah(total)}</p>
      </div>

      <div className="space-y-2">
        <button
          disabled={mengirim}
          className="flex h-12 w-full items-center justify-center gap-2 rounded-full bg-primary text-sm font-semibold text-white transition hover:opacity-90 active:scale-[0.98] disabled:opacity-50"
        >
          <CircleCheck size={16} aria-hidden="true" /> {mengirim ? 'Memproses...' : 'Verifikasi'}
        </button>
        <button
          type="button"
          disabled={mengirim}
          onClick={tolak}
          className="flex h-12 w-full items-center justify-center gap-2 rounded-full border border-outline bg-white text-sm font-semibold transition hover:bg-red-50 active:scale-[0.98] disabled:opacity-50"
        >
          <CircleX size={16} className="text-red-700" aria-hidden="true" /> Tolak
        </button>
      </div>
    </form>
  )
}
```

### `src/components/verifikasi/DetailSelesai.jsx`

```jsx
import { kg, rupiah } from '../../lib/format'

function Baris({ label, nilai, besar = false }) {
  return (
    <div className="flex items-center justify-between border-b border-outline py-3 text-sm">
      <span className="text-muted">{label}</span>
      <span className={besar ? 'text-lg font-bold text-primary' : 'font-semibold'}>{nilai}</span>
    </div>
  )
}

// setoran yang sudah diproses: hanya dibaca, harga yang tampil adalah harga saat diverifikasi
export default function DetailSelesai({ setoran }) {
  if (setoran.status === 'ditolak') {
    return <p className="rounded-xl bg-red-50 p-4 text-sm text-red-800">Setoran ini ditolak, tidak ada nilai yang dicatat ke saldo.</p>
  }
  return (
    <div>
      <Baris label="Berat asli" nilai={kg(setoran.berat_asli)} />
      <Baris label="Harga per kg" nilai={`${rupiah(setoran.harga_per_kg)}/kg`} />
      <Baris label="Total dicatat" nilai={rupiah(setoran.total)} besar />
    </div>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/admin-verifikasi-setoran
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(admin): halaman verifikasi setoran"
git push -u origin fitur/admin-verifikasi-setoran
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **nasabah**, buat 2 setoran di `/app/setor` (misalnya Kardus 6,5 kg dan Plastik 4 kg).
2. Login sebagai **admin** (jendela lain atau mode incognito), buka `/admin/setoran`. Kedua setoran tampil berstatus **Menunggu**, lengkap dengan nama nasabah, jenis, dan perkiraan berat.
3. Klik **Timbang** pada setoran pertama. Panel kanan menampilkan nama, jenis, perkiraan berat, dan harga per kg yang sama dengan tabel `jenis_sampah`.
4. Isi Berat Asli `1.4`. "Total Dihitung Otomatis" berubah mengikuti berat × harga. Klik **Verifikasi**. Muncul "Setoran diverifikasi." dan baris berubah menjadi **Terverifikasi**.
5. Klik **Detail** pada baris itu. Terlihat berat asli, harga per kg, dan total yang dicatat, tanpa tombol verifikasi.
6. Setoran kedua: klik **Timbang**, lalu **Tolak** dan setujui konfirmasinya. Statusnya menjadi **Ditolak**.
7. Kembali ke akun nasabah. Saldo bertambah sebesar total setoran pertama dan Riwayat menunjukkan Terverifikasi dan Ditolak. Cocokkan dengan tabel `setoran` di Supabase.
8. **Tes proses ganda:** buat setoran baru, buka `/admin/setoran` di dua tab. Verifikasi di tab 1, lalu coba verifikasi di tab 2. Tab 2 harus menampilkan "Gagal: Setoran sudah diproses" dan saldo nasabah tidak bertambah dua kali.
9. **Tes akses:** login sebagai nasabah lalu buka `/admin/setoran` langsung lewat alamat. Nasabah tidak boleh bisa memakainya.
10. Persempit browser sampai selebar HP. Daftar menjadi satu baris ringkas per setoran dan panel penimbangan muncul di atas setelah baris dipilih. Tidak ada geser samping.

## 5. Selesai jika

- Setoran menunggu bisa diverifikasi (saldo nasabah bertambah) dan ditolak (saldo tetap).
- Baris yang sudah diproses hanya bisa dilihat, tidak bisa diproses ulang.
- Proses ganda di dua tab ditolak server dengan pesan jelas.
- Nasabah tidak bisa memakai halaman dan fungsinya.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Keamanan ada di server: total dihitung oleh `verifikasi_setoran` memakai harga saat verifikasi, dan hanya admin yang boleh memanggilnya. Angka "Total Dihitung Otomatis" di layar hanya pratinjau.
- Beda dari desain Stitch: lonceng notifikasi tidak dipasang (fiturnya belum ada). Tabel menampilkan semua menunggu ditambah 30 setoran terakhir yang sudah diproses.
- Pengambilan nama nasabah memakai `profiles!setoran_nasabah_id_fkey(nama)`. Ini baru terbukti di langkah 2 tes kamu.
- File lama `src/components/admin/PanelVerifikasi.jsx` sudah tidak dipakai. Hapus setelah `npm run build` lolos (`git rm src/components/admin/PanelVerifikasi.jsx`).

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Nama nasabah tampil "Nasabah" semua | Embed `profiles!setoran_nasabah_id_fkey` gagal atau RLS | Pastikan login sebagai admin; kirim pesan error dari tab Network ke Nikmal |
| `Hanya admin` | Login memakai akun nasabah | Pakai akun admin |
| `Berat asli wajib` atau semacamnya | Berat kosong atau 0 | Isi berat 0,1 sampai 1000 |
| Daftar kosong padahal ada setoran | Akun bukan admin sehingga RLS menyembunyikan baris | Cek kolom `role` akun di tabel `profiles` |
