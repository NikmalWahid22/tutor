# Halaman Riwayat nasabah

**PIC:** Fathan  
**Branch:** `fitur/riwayat`  
**Tujuan:** Daftar setoran dan penarikan milik nasabah, dengan tab dan filter status.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`. Kalau belum, tunggu dulu.
- Akun tes: satu akun nasabah dan satu akun admin di Supabase (daftar lewat halaman `/daftar`; akun admin diatur Nikmal).

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Riwayat.jsx` | `src/pages/nasabah/` | timpa |
| `DaftarSetoran.jsx` | `src/components/setoran/` | baru |
| `DaftarPenarikan.jsx` | `src/components/penarikan/` | baru |
| `TabRiwayat.jsx` | `src/components/riwayat/` | baru |
| `FilterStatus.jsx` | `src/components/riwayat/` | baru |
| `KosongRiwayat.jsx` | `src/components/riwayat/` | baru |
| `BarisRiwayat.jsx` | `src/components/riwayat/` | baru |
| `KepalaTabel.jsx` | `src/components/riwayat/` | baru |
| `ikonStatus.js` | `src/components/riwayat/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/nasabah/Riwayat.jsx`

```jsx
import { useEffect, useState } from 'react'
import { Link } from 'react-router-dom'
import { Recycle, Wallet } from 'lucide-react'
import { supabase } from '../../lib/supabase'
import { useAuth } from '../../context/useAuth'
import DaftarSetoran from '../../components/setoran/DaftarSetoran'
import DaftarPenarikan from '../../components/penarikan/DaftarPenarikan'
import TabRiwayat from '../../components/riwayat/TabRiwayat'
import FilterStatus from '../../components/riwayat/FilterStatus'
import KosongRiwayat from '../../components/riwayat/KosongRiwayat'
import Card from '../../components/ui/Card'

const STATUS = {
  setoran: ['menunggu', 'terverifikasi', 'ditolak'],
  penarikan: ['menunggu', 'disetujui', 'ditolak'],
}

const tombol = 'flex items-center gap-2 rounded-full bg-primary px-5 py-2.5 text-sm font-semibold text-white transition hover:opacity-90'

export default function Riwayat() {
  const { user } = useAuth()
  const [tab, setTab] = useState('setoran')
  const [status, setStatus] = useState('semua')
  const [data, setData] = useState(null)
  const [error, setError] = useState('')

  useEffect(() => {
    Promise.all([
      supabase
        .from('setoran')
        .select('id, created_at, berat_estimasi, berat_asli, total, status, jenis_sampah(nama, harga_per_kg)')
        .eq('nasabah_id', user.id)
        .order('created_at', { ascending: false }),
      supabase
        .from('penarikan')
        .select('id, created_at, nominal, metode, status')
        .eq('nasabah_id', user.id)
        .order('created_at', { ascending: false }),
    ]).then(([setoran, penarikan]) => {
      if (setoran.error || penarikan.error) setError('Gagal memuat riwayat.')
      else setData({ setoran: setoran.data, penarikan: penarikan.data })
    })
  }, [user.id])

  function gantiTab(t) {
    setTab(t)
    setStatus('semua')
  }

  if (error) return <p className="text-red-700">{error}</p>
  if (!data) return <p>Memuat...</p>

  const semua = data[tab]
  const tampil = status === 'semua' ? semua : semua.filter((x) => x.status === status)

  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Riwayat Transaksi</h1>
        <p className="mt-1 text-sm text-muted">Pantau seluruh catatan setoran sampah dan penarikan saldo Anda.</p>
      </div>

      <div className="flex flex-wrap items-center justify-between gap-3">
        <TabRiwayat aktif={tab} onPilih={gantiTab} />
        <FilterStatus pilihan={STATUS[tab]} nilai={status} onUbah={setStatus} />
      </div>

      <Card className="py-2">
        {semua.length === 0 ? (
          <KosongRiwayat
            judul="Belum ada transaksi"
            teks="Setoran sampah atau penarikan saldo yang Anda ajukan akan tampil di halaman ini."
          >
            {tab === 'setoran' ? (
              <Link to="/app/setor" className={tombol}><Recycle size={16} aria-hidden="true" /> Setor Sampah</Link>
            ) : (
              <Link to="/app/tarik" className={tombol}><Wallet size={16} aria-hidden="true" /> Tarik Saldo</Link>
            )}
          </KosongRiwayat>
        ) : tampil.length === 0 ? (
          <KosongRiwayat judul="Tidak ada hasil" teks={`Belum ada transaksi berstatus ${status}.`}>
            <button onClick={() => setStatus('semua')} className={tombol}>Tampilkan Semua</button>
          </KosongRiwayat>
        ) : tab === 'setoran' ? (
          <DaftarSetoran data={tampil} />
        ) : (
          <DaftarPenarikan data={tampil} />
        )}
      </Card>
    </div>
  )
}
```

### `src/components/setoran/DaftarSetoran.jsx`

```jsx
import { Recycle } from 'lucide-react'
import { kg, rupiah } from '../../lib/format'
import { ikonStatus } from '../riwayat/ikonStatus'
import BarisRiwayat from '../riwayat/BarisRiwayat'
import KepalaTabel from '../riwayat/KepalaTabel'

const KOLOM = 'md:grid-cols-[2fr_1fr_1fr_1fr_1fr]'

export const tanggal = (t) =>
  new Date(t).toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' })

export default function DaftarSetoran({ data }) {
  return (
    <>
      <KepalaTabel kolom={KOLOM} label={['Transaksi', 'Tanggal', 'Berat', 'Status', 'Nilai']} />
    <ul className="divide-y divide-outline">
      {data.map((s) => {
        const [ikon, warnaIkon] = ikonStatus(s.status, Recycle)
        const lolos = s.status === 'terverifikasi'
        const menunggu = s.status === 'menunggu'
        // menunggu: perkiraan dari harga sekarang; ditolak: tanpa angka
        const jumlah = lolos
          ? `+${rupiah(s.total)}`
          : menunggu
            ? rupiah(Math.round(s.berat_estimasi * (s.jenis_sampah?.harga_per_kg ?? 0)))
            : '—'
        return (
          <BarisRiwayat
            key={s.id}
            ikon={ikon}
            warnaIkon={warnaIkon}
            judul={`Setor ${s.jenis_sampah?.nama ?? 'Sampah'}`}
            tanggal={tanggal(s.created_at)}
            detail={`${kg(lolos ? s.berat_asli : s.berat_estimasi)}${menunggu ? ' (perkiraan)' : ''}`}
            kolom={KOLOM}
            status={s.status}
            jumlah={jumlah}
            warnaJumlah={lolos ? 'text-primary' : s.status === 'ditolak' ? 'text-muted' : ''}
          />
        )
      })}
    </ul>
    </>
  )
}
```

### `src/components/penarikan/DaftarPenarikan.jsx`

```jsx
import { Wallet } from 'lucide-react'
import { rupiah } from '../../lib/format'
import { ikonStatus } from '../riwayat/ikonStatus'
import BarisRiwayat from '../riwayat/BarisRiwayat'
import KepalaTabel from '../riwayat/KepalaTabel'
import { tanggal } from '../setoran/DaftarSetoran'

const KOLOM = 'md:grid-cols-[2fr_1fr_1fr_1fr]'

export default function DaftarPenarikan({ data }) {
  return (
    <>
      <KepalaTabel kolom={KOLOM} label={['Transaksi', 'Tanggal', 'Status', 'Nominal']} />
    <ul className="divide-y divide-outline">
      {data.map((p) => {
        const [ikon, warnaIkon] = ikonStatus(p.status, Wallet)
        const disetujui = p.status === 'disetujui'
        return (
          <BarisRiwayat
            key={p.id}
            ikon={ikon}
            warnaIkon={warnaIkon}
            judul={`Tarik ${p.metode === 'tunai' ? 'Tunai' : 'Transfer'}`}
            tanggal={tanggal(p.created_at)}
            kolom={KOLOM}
            status={p.status}
            jumlah={`${disetujui ? '−' : ''}${rupiah(p.nominal)}`}
            warnaJumlah={disetujui ? 'text-red-700' : p.status === 'ditolak' ? 'text-muted' : ''}
          />
        )
      })}
    </ul>
    </>
  )
}
```

### `src/components/riwayat/TabRiwayat.jsx`

```jsx
const tab = [
  ['setoran', 'Setoran'],
  ['penarikan', 'Penarikan'],
]

export default function TabRiwayat({ aktif, onPilih }) {
  return (
    <div className="flex rounded-full bg-white p-1 shadow-sm">
      {tab.map(([kode, label]) => (
        <button
          key={kode}
          onClick={() => onPilih(kode)}
          aria-pressed={aktif === kode}
          className={`rounded-full px-5 py-2 text-sm font-semibold transition ${
            aktif === kode ? 'bg-secondary text-primary' : 'text-muted hover:text-primary'
          }`}
        >
          {label}
        </button>
      ))}
    </div>
  )
}
```

### `src/components/riwayat/FilterStatus.jsx`

```jsx
import { ChevronDown } from 'lucide-react'

export default function FilterStatus({ pilihan, nilai, onUbah }) {
  return (
    <label className="flex items-center gap-2 text-sm">
      <span className="text-muted">Status:</span>
      <span className="relative">
        <select
          value={nilai}
          onChange={(e) => onUbah(e.target.value)}
          className="h-10 cursor-pointer appearance-none rounded-full bg-white pr-9 pl-4 text-sm font-semibold capitalize shadow-sm outline-none focus:ring-2 focus:ring-primary"
        >
          <option value="semua">Semua Status</option>
          {pilihan.map((s) => (
            <option key={s} value={s}>{s}</option>
          ))}
        </select>
        <ChevronDown size={16} aria-hidden="true" className="pointer-events-none absolute top-1/2 right-3 -translate-y-1/2 text-muted" />
      </span>
    </label>
  )
}
```

### `src/components/riwayat/KosongRiwayat.jsx`

```jsx
import { Receipt } from 'lucide-react'

export default function KosongRiwayat({ judul, teks, children }) {
  return (
    <div className="flex flex-col items-center px-4 py-12 text-center">
      <span className="flex size-12 items-center justify-center rounded-full bg-background text-primary">
        <Receipt size={22} aria-hidden="true" />
      </span>
      <h2 className="mt-4 font-semibold">{judul}</h2>
      <p className="mt-1 max-w-xs text-sm text-muted">{teks}</p>
      <div className="mt-5">{children}</div>
    </div>
  )
}
```

### `src/components/riwayat/BarisRiwayat.jsx`

```jsx
import StatusBadge from '../ui/StatusBadge'

// di HP: satu baris ringkas. Di layar lebar: kolom rapi (jenis, tanggal, berat, status, nilai)
export default function BarisRiwayat({ ikon: Ikon, warnaIkon, judul, tanggal, detail, status, jumlah, warnaJumlah = '', kolom }) {
  return (
    <li className={`flex items-center gap-4 py-4 md:grid md:gap-6 ${kolom}`}>
      <div className="flex min-w-0 flex-1 items-center gap-4">
        <span className={`flex size-10 shrink-0 items-center justify-center rounded-full ${warnaIkon}`}>
          <Ikon size={18} aria-hidden="true" />
        </span>
        <div className="min-w-0">
          <p className="truncate font-semibold">{judul}</p>
          <p className="text-xs text-muted md:hidden">{[tanggal, detail].filter(Boolean).join(' · ')}</p>
        </div>
      </div>
      <p className="hidden text-sm text-muted md:block">{tanggal}</p>
      {detail !== undefined && <p className="hidden text-sm text-muted md:block">{detail}</p>}
      <div className="flex flex-col items-end gap-1 md:contents">
        <p className={`text-sm font-semibold md:order-last md:text-right ${warnaJumlah}`}>{jumlah}</p>
        <span className="md:justify-self-start"><StatusBadge status={status} kecil /></span>
      </div>
    </li>
  )
}
```

### `src/components/riwayat/KepalaTabel.jsx`

```jsx
// judul kolom, hanya tampil di layar lebar
export default function KepalaTabel({ kolom, label }) {
  return (
    <div className={`hidden gap-6 border-b border-outline pt-3 pb-3 text-xs font-semibold text-muted md:grid ${kolom}`}>
      {label.map((l, i) => (
        <span key={l} className={i === label.length - 1 ? 'text-right' : ''}>{l}</span>
      ))}
    </div>
  )
}
```

### `src/components/riwayat/ikonStatus.js`

```js
import { CircleX, Hourglass } from 'lucide-react'

// ikon bulat di tiap baris: status menunggu dan ditolak punya ikon sendiri, selebihnya ikon jenis transaksi
export function ikonStatus(status, ikonBiasa) {
  if (status === 'menunggu') return [Hourglass, 'bg-orange-100 text-orange-700']
  if (status === 'ditolak') return [CircleX, 'bg-red-100 text-red-700']
  return [ikonBiasa, 'bg-background text-primary']
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/riwayat
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(nasabah): halaman riwayat setoran dan penarikan"
git push -u origin fitur/riwayat
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login dengan akun yang **belum** punya transaksi. Muncul "Belum ada transaksi" dan tombol menuju Setor atau Tarik Saldo.
2. Login dengan akun yang punya transaksi. Jumlah baris dan statusnya harus sama dengan tabel `setoran` dan `penarikan` di Supabase.
3. Klik tab **Penarikan**. Filter status kembali ke "Semua Status".
4. Pilih filter status yang tidak ada datanya. Muncul "Tidak ada hasil" dan tombol **Tampilkan Semua** yang berfungsi.
5. Setoran menunggu menampilkan perkiraan nilai (ditandai perkiraan). Setoran ditolak menampilkan tanda strip. Penarikan disetujui tampil merah dengan tanda minus.
6. Persempit browser sampai selebar HP. Daftar berubah menjadi satu baris ringkas per transaksi.

## 5. Selesai jika

- Isi daftar sama dengan data di Supabase untuk kedua tab.
- Tab, filter, dan keadaan kosong berfungsi.
- Tidak ada geser samping di lebar HP.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Desain Stitch hanya punya tampilan kosong. Tampilan daftar berisi dirancang mengikuti gaya Beranda.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Daftar kosong padahal ada data | Bukan data milik akun yang login | Pastikan `nasabah_id` di Supabase sama dengan akun yang dipakai login |
