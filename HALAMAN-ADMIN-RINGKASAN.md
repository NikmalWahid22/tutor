# Halaman Admin: Ringkasan

**PIC:** Rehan  
**Branch:** `fitur/admin-ringkasan`  
**Tujuan:** Ringkasan untuk petugas: jumlah nasabah, berat sampah bulan ini, setoran dan penarikan yang menunggu, grafik 6 bulan, dan setoran menunggu terbaru. Semua angka dari database.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`.
- PR kecil dari Nikmal untuk `Navbar.jsx` (tulisan "Panel Petugas" di navbar admin) sudah di-merge. Kalau belum, halaman tetap jalan, hanya tulisan di navbar yang masih "Halo, nama". **`Navbar.jsx` bukan file kamu, jangan diubah.**
- Ada **akun admin** (peran `admin`) di Supabase; minta Nikmal. Akun admin tidak bisa dibuat lewat halaman Daftar.
- Supaya angkanya tidak semuanya nol: ada beberapa akun nasabah, beberapa setoran berstatus `menunggu`, dan minimal satu penarikan `menunggu`. Buat lewat aplikasi (login sebagai nasabah).

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Ringkasan.jsx` | `src/pages/admin/` | timpa |
| `hitungRingkasan.js` | `src/components/ringkasan/` | baru |
| `useDataRingkasan.js` | `src/components/ringkasan/` | baru |
| `KepalaPanel.jsx` | `src/components/ringkasan/` | baru |
| `KartuAngka.jsx` | `src/components/ringkasan/` | baru |
| `KartuSampahBulanIni.jsx` | `src/components/ringkasan/` | baru |
| `GrafikBulanan.jsx` | `src/components/ringkasan/` | baru |
| `SetoranMenungguTerbaru.jsx` | `src/components/ringkasan/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/admin/Ringkasan.jsx`

```jsx
import { Hourglass, Users, Wallet } from 'lucide-react'
import { useDataRingkasan } from '../../components/ringkasan/useDataRingkasan'
import KartuAngka from '../../components/ringkasan/KartuAngka'
import KartuSampahBulanIni from '../../components/ringkasan/KartuSampahBulanIni'
import GrafikBulanan from '../../components/ringkasan/GrafikBulanan'
import SetoranMenungguTerbaru from '../../components/ringkasan/SetoranMenungguTerbaru'

export default function Ringkasan() {
  const { data, error } = useDataRingkasan()

  if (error) return <p className="text-red-700">{error}</p>
  if (!data) return <p>Memuat...</p>

  const periode = new Date().toLocaleDateString('id-ID', { month: 'long', year: 'numeric' })

  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Ringkasan Bank Sampah</h1>
        <p className="mt-1 text-sm text-muted">{periode}</p>
      </div>

      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
        <KartuAngka ikon={Users} judul="Total Nasabah" nilai={data.totalNasabah} tag={`+${data.nasabahBaru} bulan ini`} />
        <KartuSampahBulanIni data={data} />
        <KartuAngka ikon={Hourglass} judul="Setoran Menunggu" nilai={data.setoranMenunggu} tag="Perlu ditimbang" nada="oranye" />
        <KartuAngka ikon={Wallet} judul="Penarikan Menunggu" nilai={data.penarikanMenunggu} tag="Perlu disetujui" nada="oranye" />
      </div>

      <div className="grid grid-cols-1 gap-4 lg:grid-cols-[3fr_2fr]">
        <GrafikBulanan data={data} />
        <SetoranMenungguTerbaru data={data} />
      </div>
    </div>
  )
}
```

### `src/components/ringkasan/hitungRingkasan.js`

```js
const bulatkan = (n) => Math.round(n * 100) / 100
const namaBulan = (d) => d.toLocaleDateString('id-ID', { month: 'short' })

// berat terverifikasi per bulan untuk 6 bulan terakhir; semua angka turunan dihitung dari data
export function hitungBulanan(baris, sekarang = new Date()) {
  const bulan = []
  for (let i = 5; i >= 0; i--) {
    const d = new Date(sekarang.getFullYear(), sekarang.getMonth() - i, 1)
    bulan.push({ kunci: `${d.getFullYear()}-${d.getMonth()}`, label: namaBulan(d), kg: 0 })
  }
  for (const b of baris) {
    const d = new Date(b.diproses_at)
    const sasaran = bulan.find((x) => x.kunci === `${d.getFullYear()}-${d.getMonth()}`)
    if (sasaran) sasaran.kg += Number(b.berat_asli)
  }
  bulan.forEach((b) => (b.kg = bulatkan(b.kg)))

  const ini = bulan[5].kg
  const lalu = bulan[4].kg
  return {
    bulan,
    kgIni: ini,
    selisih: bulatkan(ini - lalu),
    namaBulanLalu: bulan[4].label,
    // persen hanya ada kalau bulan lalu punya data (tidak bisa dibagi nol)
    persen: lalu > 0 ? Math.round(((ini - lalu) / lalu) * 100) : null,
    rataRata: bulatkan(bulan.reduce((a, b) => a + b.kg, 0) / bulan.length),
  }
}
```

### `src/components/ringkasan/useDataRingkasan.js`

```js
import { useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'
import { hitungBulanan } from './hitungRingkasan'

const hitung = (tabel) => supabase.from(tabel).select('*', { count: 'exact', head: true })

// mengambil semua angka ringkasan admin; RLS hanya mengizinkan admin membaca data semua nasabah
export function useDataRingkasan() {
  const [hasil, setHasil] = useState({ data: null, error: '' })

  useEffect(() => {
    const sekarang = new Date()
    const awalBulan = new Date(sekarang.getFullYear(), sekarang.getMonth(), 1)
    const awalEnamBulan = new Date(sekarang.getFullYear(), sekarang.getMonth() - 5, 1)

    Promise.all([
      hitung('profiles').eq('role', 'nasabah'),
      hitung('profiles').eq('role', 'nasabah').gte('created_at', awalBulan.toISOString()),
      hitung('setoran').eq('status', 'menunggu'),
      hitung('penarikan').eq('status', 'menunggu'),
      supabase
        .from('setoran')
        .select('berat_asli, diproses_at')
        .eq('status', 'terverifikasi')
        .gte('diproses_at', awalEnamBulan.toISOString()),
      supabase
        .from('setoran')
        .select('id, created_at, berat_estimasi, profiles!setoran_nasabah_id_fkey(nama), jenis_sampah(nama)')
        .eq('status', 'menunggu')
        .order('created_at', { ascending: false })
        .limit(5),
    ]).then(([nasabah, baru, setoran, penarikan, lolos, terbaru]) => {
      if ([nasabah, baru, setoran, penarikan, lolos, terbaru].some((h) => h.error)) {
        setHasil({ data: null, error: 'Gagal memuat ringkasan.' })
        return
      }
      setHasil({
        error: '',
        data: {
          totalNasabah: nasabah.count,
          nasabahBaru: baru.count,
          setoranMenunggu: setoran.count,
          penarikanMenunggu: penarikan.count,
          terbaru: terbaru.data,
          ...hitungBulanan(lolos.data),
        },
      })
    })
  }, [])

  return hasil
}
```

### `src/components/ringkasan/KepalaPanel.jsx`

```jsx
// judul kartu: ikon kotak + judul, keterangan kecil di kanan
export default function KepalaPanel({ ikon: Ikon, judul, kanan }) {
  return (
    <div className="flex items-center justify-between gap-2">
      <div className="flex items-center gap-3">
        <span className="flex size-9 items-center justify-center rounded-xl bg-orange-100 text-primary">
          <Ikon size={18} aria-hidden="true" />
        </span>
        <h2 className="font-semibold">{judul}</h2>
      </div>
      {kanan}
    </div>
  )
}
```

### `src/components/ringkasan/KartuAngka.jsx`

```jsx
import Card from '../ui/Card'

const gayaIkon = { hijau: 'bg-background text-primary', oranye: 'bg-orange-100 text-orange-700' }
const gayaTag = { hijau: 'text-primary', oranye: 'rounded-full bg-orange-100 px-3 py-1 text-orange-800' }

export default function KartuAngka({ ikon: Ikon, judul, nilai, tag, nada = 'hijau' }) {
  return (
    <Card className="flex flex-col justify-between gap-6">
      <div className="flex items-center justify-between gap-2 text-xs text-muted">
        {judul}
        <span className={`flex size-8 items-center justify-center rounded-full ${gayaIkon[nada]}`}>
          <Ikon size={16} aria-hidden="true" />
        </span>
      </div>
      <div className="flex flex-wrap items-end justify-between gap-2">
        <p data-testid={`angka-${judul}`} className="text-4xl font-semibold">{nilai}</p>
        <span className={`text-xs font-semibold ${gayaTag[nada]}`}>{tag}</span>
      </div>
    </Card>
  )
}
```

### `src/components/ringkasan/KartuSampahBulanIni.jsx`

```jsx
import { Weight } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'

export default function KartuSampahBulanIni({ data }) {
  const { persen } = data
  return (
    <Card className="flex flex-col justify-between gap-6 bg-secondary!">
      <div className="flex items-center justify-between gap-2 text-xs">
        Sampah Bulan Ini
        <span className="flex size-8 items-center justify-center rounded-full bg-white text-primary">
          <Weight size={16} aria-hidden="true" />
        </span>
      </div>
      <div className="flex flex-wrap items-end justify-between gap-2">
        <p data-testid="angka-Sampah Bulan Ini" className="text-4xl font-semibold">{kg(data.kgIni)}</p>
        {persen !== null && (
          <span className="rounded-full bg-white px-3 py-1 text-xs font-semibold">
            {persen >= 0 ? '+' : '−'}{Math.abs(persen)}%
          </span>
        )}
      </div>
    </Card>
  )
}
```

### `src/components/ringkasan/GrafikBulanan.jsx`

```jsx
import { ChartColumn } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'
import KepalaPanel from './KepalaPanel'

const TINGGI_MAKS = 150 // piksel untuk bulan dengan berat terbesar

export default function GrafikBulanan({ data }) {
  const maks = Math.max(...data.bulan.map((b) => b.kg))
  const selisih = data.selisih

  return (
    <Card className="flex flex-col gap-6">
      <KepalaPanel ikon={ChartColumn} judul="Berat Sampah per Bulan" kanan={<span className="shrink-0 rounded-full bg-background px-3 py-1 text-xs whitespace-nowrap text-muted">6 bulan terakhir</span>} />

      <div className="flex flex-1 items-end justify-between gap-2" role="img" aria-label="Grafik berat sampah terverifikasi per bulan">
        {data.bulan.map((b, i) => {
          const ini = i === data.bulan.length - 1
          const lalu = i === data.bulan.length - 2
          return (
            <div key={b.kunci} className="flex min-w-0 flex-1 flex-col items-center gap-1">
              <span className={`text-[11px] ${ini ? 'font-bold' : 'text-muted'}`}>{kg(b.kg)}</span>
              <div
                className={`w-full max-w-14 rounded-t-2xl ${ini ? 'bg-primary' : lalu ? 'bg-secondary' : 'bg-background'}`}
                style={{ height: `${maks > 0 ? Math.max(4, Math.round((b.kg / maks) * TINGGI_MAKS)) : 4}px` }}
              />
              <span className={`text-xs ${ini || lalu ? 'font-semibold' : 'text-muted'}`}>{b.label}</span>
            </div>
          )
        })}
      </div>

      <div className="flex flex-wrap justify-between gap-2 border-t border-outline pt-4 text-xs">
        <span className="text-muted">Rata-rata bulanan: {kg(data.rataRata)}</span>
        <span className="font-semibold text-primary">
          {selisih >= 0 ? '+' : '−'}{kg(Math.abs(selisih))} dibanding {data.namaBulanLalu}
        </span>
      </div>
    </Card>
  )
}
```

### `src/components/ringkasan/SetoranMenungguTerbaru.jsx`

```jsx
import { Link } from 'react-router-dom'
import { ClipboardList } from 'lucide-react'
import { kg } from '../../lib/format'
import Card from '../ui/Card'
import StatusBadge from '../ui/StatusBadge'
import KepalaPanel from './KepalaPanel'

export default function SetoranMenungguTerbaru({ data }) {
  return (
    <Card className="flex flex-col gap-2">
      <KepalaPanel
        ikon={ClipboardList}
        judul="Setoran Menunggu Terbaru"
        kanan={<Link to="/admin/setoran" className="shrink-0 text-xs font-semibold whitespace-nowrap text-primary hover:underline">Lihat semua</Link>}
      />
      {data.terbaru.length === 0 ? (
        <p className="py-10 text-center text-sm text-muted">Tidak ada setoran yang menunggu.</p>
      ) : (
        <ul className="divide-y divide-outline">
          {data.terbaru.map((s, i) => (
            <li key={s.id} className="flex items-center justify-between gap-3 py-3">
              <div className="min-w-0 flex-1">
                <p className="truncate text-sm font-semibold">{s.profiles?.nama ?? 'Nasabah'}</p>
                <p className="truncate text-xs text-muted">{s.jenis_sampah?.nama} · {kg(s.berat_estimasi)}</p>
              </div>
              <div className="flex shrink-0 items-center gap-2">
                <StatusBadge status="menunggu" kecil />
                <Link
                  to="/admin/setoran"
                  className={`rounded-full border px-4 py-1 text-xs font-semibold transition ${
                    i === 0 ? 'border-primary bg-primary text-white hover:opacity-90' : 'border-outline hover:bg-background'
                  }`}
                >
                  Timbang
                </Link>
              </div>
            </li>
          ))}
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
git switch -c fitur/admin-ringkasan
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(admin): halaman ringkasan bank sampah"
git push -u origin fitur/admin-ringkasan
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **admin** lalu buka `/admin` (halaman Ringkasan). Navbar menampilkan menu Ringkasan, Setoran, Penarikan, Harga, Nasabah.
2. Hitung angka yang seharusnya muncul. Di Supabase → **SQL Editor** jalankan (hanya untuk membaca, boleh karena ini membandingkan angka, bukan tes keamanan):
   ```sql
   select
     (select count(*) from profiles where role = 'nasabah') as total_nasabah,
     (select count(*) from profiles where role = 'nasabah' and created_at >= date_trunc('month', now())) as nasabah_baru,
     (select coalesce(sum(berat_asli), 0) from setoran where status = 'terverifikasi' and diproses_at >= date_trunc('month', now())) as kg_bulan_ini,
     (select count(*) from setoran where status = 'menunggu') as setoran_menunggu,
     (select count(*) from penarikan where status = 'menunggu') as penarikan_menunggu;
   ```
   Cocokkan dengan empat kartu di atas halaman: Total Nasabah (+n bulan ini), Sampah Bulan Ini, Setoran Menunggu, Penarikan Menunggu. (Selisih di tanggal 1 atau akhir bulan bisa muncul karena SQL memakai waktu UTC, sedangkan halaman memakai waktu perangkat.)
3. Grafik: enam batang untuk enam bulan terakhir, bulan ini berwarna hijau tua, bulan lalu hijau muda. Berat tiap bulan sama dengan jumlah `berat_asli` setoran `terverifikasi` pada bulan itu. "Rata-rata bulanan" adalah rata-rata enam batang.
4. Kartu "Setoran Menunggu Terbaru" menampilkan maksimal 5 setoran `menunggu` yang paling baru, lengkap dengan **nama nasabah**, jenis, dan perkiraan berat. Klik **Timbang** atau **Lihat semua**: berpindah ke `/admin/setoran`.
5. Buat setoran baru sebagai nasabah, lalu muat ulang halaman admin. Angka Setoran Menunggu bertambah satu dan setoran itu muncul paling atas di daftar.
6. Login sebagai **nasabah**, lalu buka `/admin` di address bar. Harus dialihkan ke `/app`.
7. Persempit browser sampai selebar HP: kartu menumpuk ke bawah, grafik tetap terbaca, tidak ada geser samping.

## 5. Selesai jika

- Empat angka di kartu atas cocok dengan hasil SQL.
- Grafik dan rata-rata cocok dengan data `setoran` terverifikasi.
- Daftar setoran menunggu menampilkan nama nasabah dan berubah saat ada setoran baru.
- Nasabah tidak bisa membuka `/admin`.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Beda dari desain Stitch (sengaja, supaya tidak ada data palsu): nama bank sampah di subjudul diganti bulan dan tahun saat ini; angka persen kenaikan dihitung dari data (bisa berbeda dari contoh di Stitch) dan disembunyikan kalau bulan lalu belum punya data.
- Lonceng notifikasi dari desain tidak dipasang karena fiturnya belum ada.
- Pembatasan akses sebenarnya ada di database (RLS): hanya admin yang bisa membaca data semua nasabah. Pengalihan nasabah dari `/admin` hanya mengatur tampilan.
- Data grafik diambil per baris setoran lalu dijumlahkan di browser. Untuk data demo ini cukup; kalau datanya ribuan baris, perlu dipindah ke fungsi SQL.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Kartu "Setoran Menunggu Terbaru" menampilkan "Nasabah" (bukan nama) atau halaman "Gagal memuat ringkasan." | Nama relasi `profiles!setoran_nasabah_id_fkey` tidak cocok dengan database | Buka Console (F12), lihat pesan error dari permintaan `setoran`, kirim ke Nikmal |
| Semua angka 0 padahal ada data | Login bukan sebagai admin, atau peran akun belum `admin` | Cek kolom `role` akun di tabel `profiles` |
| Tulisan di navbar masih "Halo, nama" | PR navbar Nikmal belum di-merge | Tunggu, atau abaikan; tidak memengaruhi halaman |
