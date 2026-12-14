# Halaman Beranda nasabah

**PIC:** Fathan  
**Branch:** `fitur/beranda`  
**Tujuan:** Ringkasan saldo, total sampah, komposisi, harga hari ini, dan transaksi terakhir. Semua angka dari database.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`. Kalau belum, tunggu dulu.
- Akun tes: satu akun nasabah dan satu akun admin di Supabase (daftar lewat halaman `/daftar`; akun admin diatur Nikmal).

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Dashboard.jsx` | `src/pages/nasabah/` | timpa |
| `hitung.js` | `src/components/beranda/` | baru |
| `useDataBeranda.js` | `src/components/beranda/` | baru |
| `KepalaKartu.jsx` | `src/components/beranda/` | baru |
| `KartuSaldo.jsx` | `src/components/beranda/` | baru |
| `KartuTotalSampah.jsx` | `src/components/beranda/` | baru |
| `KomposisiSampah.jsx` | `src/components/beranda/` | baru |
| `HargaHariIni.jsx` | `src/components/beranda/` | baru |
| `TransaksiTerakhir.jsx` | `src/components/beranda/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/nasabah/Dashboard.jsx`

```jsx
import { useAuth } from '../../context/useAuth'
import { useDataBeranda } from '../../components/beranda/useDataBeranda'
import KartuSaldo from '../../components/beranda/KartuSaldo'
import KartuTotalSampah from '../../components/beranda/KartuTotalSampah'
import KomposisiSampah from '../../components/beranda/KomposisiSampah'
import HargaHariIni from '../../components/beranda/HargaHariIni'
import TransaksiTerakhir from '../../components/beranda/TransaksiTerakhir'

export default function Dashboard() {
  const { user } = useAuth()
  const { data, error } = useDataBeranda(user.id)

  if (error) return <p className="text-red-700">{error}</p>
  if (!data) return <p>Memuat...</p>

  return (
    <div className="space-y-4">
      <div className="grid grid-cols-1 gap-4 md:grid-cols-[3fr_2fr]">
        <KartuSaldo data={data} userId={user.id} />
        <KartuTotalSampah data={data} />
      </div>
      <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
        <KomposisiSampah data={data} />
        <HargaHariIni data={data} />
        <TransaksiTerakhir data={data} />
      </div>
    </div>
  )
}
```

### `src/components/beranda/hitung.js`

```js
const bulatkan = (n) => Math.round(n * 100) / 100

// semua angka di beranda dihitung dari data database, tidak ada yang ditulis tangan
export function hitungBeranda({ setoran, penarikan }) {
  const awalBulan = new Date()
  awalBulan.setDate(1)
  awalBulan.setHours(0, 0, 0, 0)

  const lolos = setoran.filter((s) => s.status === 'terverifikasi')
  const perJenis = {}
  for (const s of lolos) {
    const nama = s.jenis_sampah?.nama ?? 'Lainnya'
    perJenis[nama] = (perJenis[nama] ?? 0) + Number(s.berat_asli)
  }

  const transaksiSetoran = setoran.map((s) => {
    const nama = s.jenis_sampah?.nama ?? 'Sampah'
    const terverifikasi = s.status === 'terverifikasi'
    return {
      kunci: 's' + s.id,
      tipe: 'setor',
      waktu: s.created_at,
      status: s.status,
      judul: `Setor ${nama} ${terverifikasi ? s.berat_asli : s.berat_estimasi} kg`.replace('.', ','),
      // terverifikasi: total asli; menunggu: perkiraan dari harga sekarang; ditolak: tanpa angka
      jumlah: terverifikasi ? s.total : s.status === 'menunggu' ? Math.round(s.berat_estimasi * (s.jenis_sampah?.harga_per_kg ?? 0)) : null,
      tanda: terverifikasi ? '+' : '',
    }
  })
  const transaksiTarik = penarikan.map((p) => ({
    kunci: 'p' + p.id,
    tipe: 'tarik',
    waktu: p.created_at,
    status: p.status,
    judul: `Tarik ${p.metode === 'tunai' ? 'Tunai' : 'Transfer'}`,
    jumlah: p.nominal,
    tanda: p.status === 'disetujui' ? '-' : '',
  }))

  return {
    jumlahTerverifikasi: lolos.length,
    jumlahMenunggu: setoran.filter((s) => s.status === 'menunggu').length,
    kgBulanIni: bulatkan(lolos.filter((s) => new Date(s.diproses_at) >= awalBulan).reduce((a, s) => a + Number(s.berat_asli), 0)),
    komposisi: Object.entries(perJenis)
      .map(([nama, berat]) => ({ nama, berat: bulatkan(berat) }))
      .sort((a, b) => b.berat - a.berat),
    transaksi: [...transaksiSetoran, ...transaksiTarik].sort((a, b) => new Date(b.waktu) - new Date(a.waktu)).slice(0, 4),
  }
}
```

### `src/components/beranda/useDataBeranda.js`

```js
import { useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'
import { hitungBeranda } from './hitung'

// mengambil semua data beranda sekali, lalu menghitung ringkasannya
export function useDataBeranda(userId) {
  const [hasil, setHasil] = useState({ data: null, error: '' })

  useEffect(() => {
    Promise.all([
      supabase.from('saldo_nasabah').select('saldo, saldo_tersedia, total_berat').eq('nasabah_id', userId).single(),
      supabase
        .from('setoran')
        .select('id, created_at, diproses_at, berat_estimasi, berat_asli, total, status, jenis_sampah(nama, harga_per_kg)')
        .eq('nasabah_id', userId),
      supabase.from('penarikan').select('id, created_at, nominal, metode, status').eq('nasabah_id', userId),
      supabase.from('jenis_sampah').select('id, nama, harga_per_kg').eq('aktif', true).order('id'),
    ]).then(([saldo, setoran, penarikan, harga]) => {
      if (saldo.error || setoran.error || penarikan.error || harga.error) {
        setHasil({ data: null, error: 'Gagal memuat data.' })
        return
      }
      setHasil({
        error: '',
        data: { ...saldo.data, harga: harga.data, ...hitungBeranda({ setoran: setoran.data, penarikan: penarikan.data }) },
      })
    })
  }, [userId])

  return hasil
}
```

### `src/components/beranda/KepalaKartu.jsx`

```jsx
// judul kartu: ikon kotak + judul, dengan keterangan kecil di kanan
export default function KepalaKartu({ ikon: Ikon, judul, kanan }) {
  return (
    <div className="flex items-center justify-between gap-2">
      <div className="flex items-center gap-3">
        <span className="flex size-9 items-center justify-center rounded-xl bg-background text-primary">
          <Ikon size={18} aria-hidden="true" />
        </span>
        <h2 className="font-semibold">{judul}</h2>
      </div>
      {kanan}
    </div>
  )
}
```

### `src/components/beranda/KartuSaldo.jsx`

```jsx
import { Link } from 'react-router-dom'
import { Recycle, Wallet } from 'lucide-react'
import { rupiah } from '../../lib/format'
import Card from '../ui/Card'

export default function KartuSaldo({ data, userId }) {
  const tertahan = data.saldo - data.saldo_tersedia

  return (
    <Card className="flex flex-col justify-between gap-6">
      <div className="flex flex-wrap items-center justify-between gap-x-4 gap-y-1 text-sm text-muted">
        <span className="flex items-center gap-2">
          <span className="flex size-8 items-center justify-center rounded-lg bg-background text-primary">
            <Wallet size={16} aria-hidden="true" />
          </span>
          Saldo Tabungan
        </span>
        <span className="whitespace-nowrap">ID Nasabah: SH-{userId.slice(0, 6).toUpperCase()}</span>
      </div>
      <div>
        <p data-testid="saldo" className="text-5xl font-semibold">{rupiah(data.saldo)}</p>
        <p className="mt-2 text-sm text-muted">
          Siap ditarik {rupiah(data.saldo_tersedia)}
          {tertahan > 0 && ` · ${rupiah(tertahan)} menunggu persetujuan`}
        </p>
      </div>
      <div className="flex flex-wrap gap-3">
        <Link to="/app/setor" className="flex items-center gap-2 rounded-full bg-primary px-5 py-2.5 text-sm font-semibold text-white transition hover:opacity-90">
          <Recycle size={16} aria-hidden="true" /> Setor Sampah
        </Link>
        <Link to="/app/tarik" className="rounded-full border border-outline px-5 py-2.5 text-sm font-semibold transition hover:bg-background">
          Tarik Saldo
        </Link>
      </div>
    </Card>
  )
}
```

### `src/components/beranda/KartuTotalSampah.jsx`

```jsx
import { Leaf, Weight } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'

function Angka({ judul, nilai }) {
  return (
    <div className="rounded-xl bg-white p-3">
      <p className="text-xs text-muted">{judul}</p>
      <p className="mt-1 font-semibold">{nilai} setoran</p>
    </div>
  )
}

export default function KartuTotalSampah({ data }) {
  return (
    <Card className="flex flex-col justify-between gap-6 bg-secondary!">
      <div className="flex items-center justify-between">
        <span className="flex items-center gap-2 rounded-full bg-white px-3 py-1 text-xs font-semibold">
          <Leaf size={14} aria-hidden="true" /> Total Sampah Terkumpul
        </span>
        <span className="flex size-9 items-center justify-center rounded-full bg-white text-primary">
          <Weight size={18} aria-hidden="true" />
        </span>
      </div>
      <div className="flex flex-wrap items-center gap-3">
        <p data-testid="total-berat" className="text-5xl font-semibold">{kg(data.total_berat)}</p>
        <span className="rounded-full bg-white px-3 py-1 text-xs font-semibold">+{kg(data.kgBulanIni)} bulan ini</span>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Angka judul="Terverifikasi" nilai={data.jumlahTerverifikasi} />
        <Angka judul="Menunggu" nilai={data.jumlahMenunggu} />
      </div>
    </Card>
  )
}
```

### `src/components/beranda/KomposisiSampah.jsx`

```jsx
import { ChartPie } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'
import KepalaKartu from './KepalaKartu'

const warna = ['#B4EF6A', '#14461F', '#2E7D32', '#8FBF6A', '#5F675C', '#C9D1C0']

// lingkaran dibagi per jenis sampah; panjang tiap bagian = persen dari total berat
function Donat({ data, total }) {
  let mulai = 0
  return (
    <svg viewBox="0 0 100 100" className="size-40 -rotate-90" role="img" aria-label={`Total ${kg(total)}`}>
      <circle cx="50" cy="50" r="38" fill="none" stroke="#E3E7DF" strokeWidth="14" />
      {data.map((d, i) => {
        const persen = (d.berat / total) * 100
        const segmen = (
          <circle key={d.nama} cx="50" cy="50" r="38" fill="none" stroke={warna[i % warna.length]} strokeWidth="14"
            pathLength="100" strokeDasharray={`${persen} ${100 - persen}`} strokeDashoffset={-mulai} />
        )
        mulai += persen
        return segmen
      })}
    </svg>
  )
}

export default function KomposisiSampah({ data }) {
  const total = data.komposisi.reduce((a, d) => a + d.berat, 0)

  return (
    <Card className="flex flex-col gap-4">
      <KepalaKartu ikon={ChartPie} judul="Komposisi Sampah" kanan={<span className="rounded-full bg-background px-3 py-1 text-xs text-muted">Terverifikasi</span>} />
      {total === 0 ? (
        <p className="py-10 text-center text-sm text-muted">Belum ada setoran terverifikasi.</p>
      ) : (
        <>
          <div className="relative mx-auto">
            <Donat data={data.komposisi} total={total} />
            <div className="absolute inset-0 flex flex-col items-center justify-center">
              <span className="text-xl font-semibold">{kg(total)}</span>
              <span className="text-xs text-muted">Total</span>
            </div>
          </div>
          <ul className="grid grid-cols-2 gap-x-4 gap-y-3 border-t border-outline pt-4 text-sm">
            {data.komposisi.map((d, i) => (
              <li key={d.nama} className="flex items-start gap-2">
                <span className="mt-1.5 size-2.5 shrink-0 rounded-full" style={{ background: warna[i % warna.length] }} />
                <span>
                  <span className="block font-semibold">{d.nama}</span>
                  <span className="text-xs text-muted">{kg(d.berat)}</span>
                </span>
              </li>
            ))}
          </ul>
        </>
      )}
    </Card>
  )
}
```

### `src/components/beranda/HargaHariIni.jsx`

```jsx
import { Tag } from 'lucide-react'
import { rupiah } from '../../lib/format'
import Card from '../ui/Card'
import KepalaKartu from './KepalaKartu'

export default function HargaHariIni({ data }) {
  return (
    <Card className="flex flex-col gap-4">
      <KepalaKartu ikon={Tag} judul="Harga Hari Ini" kanan={<span className="rounded-full bg-background px-3 py-1 text-xs text-muted">Per kg</span>} />
      {data.harga.length === 0 ? (
        <p className="py-10 text-center text-sm text-muted">Belum ada harga sampah.</p>
      ) : (
        <ul className="divide-y divide-outline text-sm">
          {data.harga.map((h) => (
            <li key={h.id} className="flex justify-between py-3">
              <span>{h.nama}</span>
              <span className="font-semibold">{rupiah(h.harga_per_kg)}/kg</span>
            </li>
          ))}
        </ul>
      )}
    </Card>
  )
}
```

### `src/components/beranda/TransaksiTerakhir.jsx`

```jsx
import { Link } from 'react-router-dom'
import { CircleX, Hourglass, Receipt, Recycle, Wallet } from 'lucide-react'
import { rupiah } from '../../lib/format'
import Card from '../ui/Card'
import StatusBadge from '../ui/StatusBadge'
import KepalaKartu from './KepalaKartu'

function ikonUntuk(t) {
  if (t.status === 'menunggu') return [Hourglass, 'bg-orange-100 text-orange-700']
  if (t.status === 'ditolak') return [CircleX, 'bg-red-100 text-red-700']
  return [t.tipe === 'tarik' ? Wallet : Recycle, 'bg-background text-primary']
}

function Baris({ t }) {
  const [Ikon, warnaIkon] = ikonUntuk(t)
  const warnaJumlah = t.tanda === '+' ? 'text-primary' : t.tanda === '-' ? 'text-red-700' : t.status === 'ditolak' ? 'text-muted' : ''
  return (
    <li className="flex items-center gap-3 py-3">
      <span className={`flex size-9 shrink-0 items-center justify-center rounded-full ${warnaIkon}`}>
        <Ikon size={16} aria-hidden="true" />
      </span>
      <div className="min-w-0 flex-1">
        <p className="truncate text-sm font-semibold">{t.judul}</p>
        <StatusBadge status={t.status} kecil />
      </div>
      <p className={`text-sm font-semibold ${warnaJumlah}`}>
        {t.jumlah === null ? '—' : `${t.tanda === '-' ? '−' : t.tanda}${rupiah(t.jumlah)}`}
      </p>
    </li>
  )
}

export default function TransaksiTerakhir({ data }) {
  return (
    <Card className="flex flex-col gap-2">
      <KepalaKartu ikon={Receipt} judul="Transaksi Terakhir" kanan={<Link to="/app/riwayat" className="text-xs font-semibold text-primary hover:underline">Lihat semua</Link>} />
      {data.transaksi.length === 0 ? (
        <p className="py-10 text-center text-sm text-muted">Belum ada transaksi.</p>
      ) : (
        <ul className="divide-y divide-outline">
          {data.transaksi.map((t) => <Baris key={t.kunci} t={t} />)}
        </ul>
      )}
    </Card>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/beranda
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(nasabah): halaman beranda"
git push -u origin fitur/beranda
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login dengan akun nasabah **baru** (belum punya transaksi). Semua angka harus 0 dan kartu menampilkan keterangan kosong tanpa error.
2. Buat data lewat halaman Setor (kalau halamannya sudah ada) atau minta Nikmal memverifikasi setoran, lalu buka Beranda lagi.
3. Cocokkan angka di layar dengan data di Supabase → Table Editor:
   - Saldo dan jumlah setoran terverifikasi/menunggu harus sama dengan tabel `setoran` dan `penarikan` milikmu.
   - Daftar harga harus sama dengan tabel `jenis_sampah` yang `aktif`.
4. Persempit browser sampai selebar HP. Kartu menumpuk ke bawah dan tidak ada geser samping.

## 5. Selesai jika

- Akun baru: semua angka 0, tidak ada error.
- Akun dengan data: saldo, total kg, jumlah setoran, harga, dan transaksi terakhir cocok dengan Supabase.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Beda dari desain Stitch (sengaja, supaya tidak ada data palsu): nama bank sampah dan label bulan tidak ditampilkan karena tidak ada di database; "ID Nasabah" dibuat dari 6 karakter pertama ID akun.
- Lonceng notifikasi tidak dipasang karena fiturnya belum ada.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Tulisan "Gagal memuat data." di Beranda | Salah satu dari empat query gagal | Buka Console (F12) lalu lihat permintaan yang merah di tab Network; kirim pesannya ke Nikmal |
