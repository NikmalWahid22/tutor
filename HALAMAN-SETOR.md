# Halaman Setor nasabah

**PIC:** Fathan  
**Branch:** `fitur/setor`  
**Tujuan:** Nasabah memilih jenis sampah, mengisi perkiraan berat, dan mengajukan setoran (status awal menunggu).

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`. Kalau belum, tunggu dulu.
- Akun tes: satu akun nasabah dan satu akun admin di Supabase (daftar lewat halaman `/daftar`; akun admin diatur Nikmal).

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Setor.jsx` | `src/pages/nasabah/` | timpa |
| `JenisPicker.jsx` | `src/components/setoran/` | baru |
| `RingkasanSetoran.jsx` | `src/components/setoran/` | baru |
| `KolomBerat.jsx` | `src/components/setoran/` | baru |
| `ikonJenis.js` | `src/components/setoran/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/nasabah/Setor.jsx`

```jsx
import { useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'
import JenisPicker from '../../components/setoran/JenisPicker'
import RingkasanSetoran from '../../components/setoran/RingkasanSetoran'
import Card from '../../components/ui/Card'
import KolomBerat from '../../components/setoran/KolomBerat'

export default function Setor() {
  const [daftarJenis, setDaftarJenis] = useState(null) // null = masih memuat
  const [jenisId, setJenisId] = useState(null)
  const [berat, setBerat] = useState('')
  const [pesan, setPesan] = useState(null) // { ok, teks }
  const [mengirim, setMengirim] = useState(false)

  useEffect(() => {
    supabase
      .from('jenis_sampah')
      .select('id, nama, harga_per_kg')
      .eq('aktif', true)
      .order('id')
      .then(({ data, error }) => {
        if (error) setPesan({ ok: false, teks: 'Gagal memuat jenis sampah.' })
        setDaftarJenis(data ?? [])
      })
  }, [])

  const jenis = daftarJenis?.find((j) => j.id === jenisId)

  async function handleSubmit(e) {
    e.preventDefault()
    if (!jenis) {
      setPesan({ ok: false, teks: 'Pilih jenis sampah dulu.' })
      return
    }
    setMengirim(true)
    setPesan(null)
    const { error } = await supabase
      .from('setoran')
      .insert({ jenis_id: jenis.id, berat_estimasi: Number(berat) })
    setMengirim(false)

    if (error) {
      setPesan({ ok: false, teks: 'Gagal mengajukan setoran: ' + error.message })
      return
    }
    setPesan({ ok: true, teks: 'Setoran diajukan. Bawa sampahmu ke bank sampah untuk ditimbang.' })
    setJenisId(null)
    setBerat('')
  }

  if (daftarJenis === null) return <p>Memuat...</p>

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Ajukan Setoran</h1>
        <p className="mt-1 text-sm text-muted">
          Pilih jenis sampah terpilah dan masukkan perkiraan berat sebelum ditimbang di bank sampah.
        </p>
      </div>
      <div className="grid grid-cols-1 gap-4 md:grid-cols-[3fr_2fr]">
        <Card className="space-y-4">
          <div className="flex items-center justify-between">
            <h2 className="font-semibold">Pilih Jenis Sampah</h2>
            <span className="text-xs text-muted">Harga per kg</span>
          </div>
          <JenisPicker daftar={daftarJenis} dipilih={jenisId} onPilih={setJenisId} />
          <div className="border-t border-outline pt-4">
            <KolomBerat value={berat} onChange={(e) => setBerat(e.target.value)} />
          </div>
        </Card>
        <RingkasanSetoran jenis={jenis} berat={berat} pesan={pesan} mengirim={mengirim} />
      </div>
    </form>
  )
}
```

### `src/components/setoran/JenisPicker.jsx`

```jsx
import { Check } from 'lucide-react'
import { rupiah } from '../../lib/format'
import { ikonJenis } from './ikonJenis'

export default function JenisPicker({ daftar, dipilih, onPilih }) {
  if (daftar.length === 0) return <p className="text-muted">Belum ada jenis sampah.</p>

  return (
    <div className="grid grid-cols-2 gap-3 sm:grid-cols-3">
      {daftar.map((j) => {
        const aktif = j.id === dipilih
        const Ikon = ikonJenis(j.nama)
        return (
          <button
            type="button"
            key={j.id}
            onClick={() => onPilih(j.id)}
            aria-pressed={aktif}
            className={`relative rounded-xl border p-3 text-left transition ${
              aktif ? 'border-primary bg-secondary' : 'border-outline bg-white hover:bg-background'
            }`}
          >
            <span className={`flex size-8 items-center justify-center rounded-lg text-primary ${aktif ? 'bg-white' : 'bg-background'}`}>
              <Ikon size={16} aria-hidden="true" />
            </span>
            {aktif && (
              <span className="absolute top-3 right-3 flex size-6 items-center justify-center rounded-full bg-primary text-secondary">
                <Check size={14} aria-hidden="true" />
              </span>
            )}
            <span className="mt-4 block font-semibold">{j.nama}</span>
            <span className="text-xs">{rupiah(j.harga_per_kg)}/kg</span>
          </button>
        )
      })}
    </div>
  )
}
```

### `src/components/setoran/RingkasanSetoran.jsx`

```jsx
import { Link } from 'react-router-dom'
import { CircleCheck, Info, Receipt } from 'lucide-react'
import { kg, rupiah } from '../../lib/format'
import Card from '../ui/Card'

function Baris({ label, nilai, tebal = false }) {
  return (
    <div className="flex justify-between gap-4 border-b border-outline py-3 text-sm">
      <span className="text-muted">{label}</span>
      <span className={tebal ? 'font-semibold' : ''}>{nilai}</span>
    </div>
  )
}

export default function RingkasanSetoran({ jenis, berat, pesan, mengirim }) {
  const jumlah = Number(berat)
  const siap = jenis && jumlah > 0
  const estimasi = siap ? Math.round(jumlah * jenis.harga_per_kg) : 0

  return (
    <Card className="h-fit">
      <div className="flex items-center justify-between">
        <h2 className="font-semibold">Ringkasan Setoran</h2>
        <span className="flex size-9 items-center justify-center rounded-xl bg-background text-primary">
          <Receipt size={18} aria-hidden="true" />
        </span>
      </div>

      <div className="mt-2">
        <Baris label="Jenis Sampah" nilai={jenis ? jenis.nama : '—'} tebal />
        <Baris label="Perhitungan" nilai={siap ? `${kg(jumlah)} × ${rupiah(jenis.harga_per_kg)}` : '—'} />
      </div>

      <p className="mt-4 text-xs text-muted">Perkiraan Nilai Setoran</p>
      <p data-testid="estimasi" className="mt-1 text-3xl font-bold break-words text-primary md:text-4xl">
        Estimasi {rupiah(estimasi)}
      </p>

      <p className="mt-4 flex items-center gap-2 rounded-xl bg-background p-3 text-sm text-muted">
        <Info size={16} className="shrink-0" aria-hidden="true" /> Nilai akhir mengikuti hasil timbangan petugas.
      </p>

      {pesan && (
        <p role="status" className={`mt-4 text-sm font-semibold ${pesan.ok ? 'text-primary' : 'text-red-700'}`}>
          {pesan.teks}
          {pesan.ok && <> <Link to="/app/riwayat" className="underline">Lihat riwayat</Link></>}
        </p>
      )}

      <button
        disabled={mengirim}
        className="mt-4 flex h-12 w-full items-center justify-center gap-2 rounded-full bg-primary font-semibold text-white transition hover:opacity-90 active:scale-[0.98] disabled:opacity-50"
      >
        <CircleCheck size={18} aria-hidden="true" /> {mengirim ? 'Mengirim...' : 'Ajukan Setoran'}
      </button>
    </Card>
  )
}
```

### `src/components/setoran/KolomBerat.jsx`

```jsx
export default function KolomBerat({ value, onChange }) {
  return (
    <label className="block">
      <span className="text-xs font-semibold">Perkiraan Berat (kg)</span>
      <span className="relative mt-2 block">
        <input
          type="number"
          min="0.1"
          max="1000"
          step="0.01"
          required
          placeholder="Contoh: 2,5"
          value={value}
          onChange={onChange}
          className="h-12 w-full rounded-xl border border-outline bg-white px-4 pr-12 outline-none placeholder:text-muted/60 focus:ring-2 focus:ring-primary"
        />
        <span aria-hidden="true" className="absolute inset-y-0 right-4 flex items-center text-xs text-muted">kg</span>
      </span>
    </label>
  )
}
```

### `src/components/setoran/ikonJenis.js`

```js
import { CupSoda, FileText, Milk, Package, Recycle, Wine, Wrench } from 'lucide-react'

// ikon hanya hiasan, dipilih dari kata di nama jenis; jenis baru dari admin memakai ikon daur ulang
const daftar = [
  [/plastik/i, Milk],
  [/kardus|karton/i, Package],
  [/kertas|koran/i, FileText],
  [/kaleng|aluminium/i, CupSoda],
  [/besi|logam|tembaga/i, Wrench],
  [/kaca|beling/i, Wine],
]

export const ikonJenis = (nama) => daftar.find(([pola]) => pola.test(nama))?.[1] ?? Recycle
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/setor
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(nasabah): halaman ajukan setoran"
git push -u origin fitur/setor
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai nasabah dan buka **Setor**.
2. Pilih **Kardus**, isi berat `4`. Ringkasan harus menampilkan `4 kg × Rp2.000` dan **Estimasi Rp8.000**.
3. Klik **Ajukan Setoran**. Pesan sukses muncul dan isian dikosongkan.
4. Buka Supabase → Table Editor → `setoran`. Harus ada baris baru: `status = menunggu`, `harga_per_kg` dan `total` masih kosong, `nasabah_id` sama dengan ID akunmu.
5. Klik Ajukan tanpa memilih jenis: muncul "Pilih jenis sampah dulu."
6. Buka Riwayat (kalau sudah ada): setoran tadi tampil berstatus Menunggu.

## 5. Selesai jika

- Estimasi di layar sama dengan berat × harga per kg.
- Baris `setoran` baru muncul di Supabase dengan status `menunggu`.
- Pesan error tampil dan isian tidak hilang kalau pengiriman gagal.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Harga dan total tidak dikirim dari halaman ini. Keduanya dicatat server saat admin memverifikasi, jadi nasabah tidak bisa mengatur harga sendiri.
- Ikon tiap jenis hanya hiasan, dipilih dari kata di nama jenis.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Pesan `permission denied` atau `new row violates...` saat mengajukan | Akun bukan nasabah atau berat tidak valid | Pastikan login sebagai nasabah dan berat antara 0,1 dan 1000 |
