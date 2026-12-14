# Halaman Tarik Saldo nasabah

**PIC:** Fathan  
**Branch:** `fitur/tarik-saldo`  
**Tujuan:** Nasabah mengajukan penarikan tunai atau transfer. Pengajuan lewat fungsi `ajukan_penarikan` dan menunggu persetujuan admin.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`. Kalau belum, tunggu dulu.
- Akun tes: satu akun nasabah dan satu akun admin di Supabase (daftar lewat halaman `/daftar`; akun admin diatur Nikmal).
- **SQL dulu, kode kemudian:** buka Supabase → SQL Editor, tempel isi `docs/08-validasi-penarikan.sql`, lalu **Run**. Harus selesai tanpa error. Aman dijalankan berulang. Tanpa ini, info rekening belum dibatasi di server. Kalau kamu belum punya akses Supabase, minta Nikmal menjalankannya.
- Akun nasabah yang dipakai tes harus punya saldo (minimal satu setoran terverifikasi), minta Nikmal memverifikasi setoranmu.

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `TarikSaldo.jsx` | `src/pages/nasabah/` | timpa |
| `KolomNominal.jsx` | `src/components/penarikan/` | baru |
| `PilihMetode.jsx` | `src/components/penarikan/` | baru |
| `KolomTeks.jsx` | `src/components/penarikan/` | baru |
| `KartuSaldoTersedia.jsx` | `src/components/penarikan/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/nasabah/TarikSaldo.jsx`

```jsx
import { useCallback, useEffect, useState } from 'react'
import { Link } from 'react-router-dom'
import { Send } from 'lucide-react'
import { supabase } from '../../lib/supabase'
import { useAuth } from '../../context/useAuth'
import Card from '../../components/ui/Card'
import KolomNominal from '../../components/penarikan/KolomNominal'
import PilihMetode from '../../components/penarikan/PilihMetode'
import KolomTeks from '../../components/penarikan/KolomTeks'
import KartuSaldoTersedia from '../../components/penarikan/KartuSaldoTersedia'

export default function TarikSaldo() {
  const { user } = useAuth()
  const [saldo, setSaldo] = useState(null) // { saldo, saldo_tersedia }
  const [nominal, setNominal] = useState('')
  const [metode, setMetode] = useState('tunai')
  const [bank, setBank] = useState('')
  const [noRek, setNoRek] = useState('')
  const [pesan, setPesan] = useState(null) // { ok, teks }
  const [mengirim, setMengirim] = useState(false)

  const muat = useCallback(async () => {
    const { data, error } = await supabase
      .from('saldo_nasabah')
      .select('saldo, saldo_tersedia')
      .eq('nasabah_id', user.id)
      .single()
    if (error) setPesan({ ok: false, teks: 'Gagal memuat saldo.' })
    setSaldo(data ?? { saldo: 0, saldo_tersedia: 0 })
  }, [user.id])

  useEffect(() => {
    muat()
  }, [muat])

  async function handleSubmit(e) {
    e.preventDefault()
    setPesan(null)
    if (Number(nominal) > saldo.saldo_tersedia) {
      setPesan({ ok: false, teks: 'Saldo tidak cukup.' })
      return
    }
    setMengirim(true)
    const { error } = await supabase.rpc('ajukan_penarikan', {
      p_nominal: Number(nominal),
      p_metode: metode,
      p_info: metode === 'transfer' ? `${bank.trim()} - ${noRek.trim()}` : null,
    })
    setMengirim(false)
    if (error) {
      setPesan({ ok: false, teks: error.message })
      return
    }
    setPesan({ ok: true, teks: 'Penarikan diajukan, menunggu persetujuan admin.' })
    setNominal('')
    setBank('')
    setNoRek('')
    muat()
  }

  if (saldo === null) return <p>Memuat...</p>

  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Tarik Saldo</h1>
        <p className="mt-1 text-sm text-muted">
          Cairkan saldo tabungan sampah Anda secara tunai atau transfer ke rekening bank / e-wallet.
        </p>
      </div>

      <div className="grid grid-cols-1 gap-4 md:grid-cols-[3fr_2fr]">
        <Card>
          <form onSubmit={handleSubmit} className="space-y-5">
            <KolomNominal value={nominal} onChange={(e) => setNominal(e.target.value)} onPilih={(n) => setNominal(String(n))} tersedia={saldo.saldo_tersedia} />
            <div className="border-t border-outline pt-5">
              <PilihMetode nilai={metode} onPilih={setMetode} />
            </div>
            {metode === 'transfer' && (
              <div className="grid gap-3 sm:grid-cols-2">
                <KolomTeks label="Nama Bank / E-Wallet" placeholder="Contoh: BCA" maxLength={40} required value={bank} onChange={(e) => setBank(e.target.value)} />
                <KolomTeks label="Nomor Rekening" placeholder="Nomor rekening / HP e-wallet" inputMode="numeric" maxLength={30} required value={noRek} onChange={(e) => setNoRek(e.target.value)} />
              </div>
            )}
            {pesan && (
              <p role="status" className={`text-sm font-semibold ${pesan.ok ? 'text-primary' : 'text-red-700'}`}>
                {pesan.teks}
                {pesan.ok && <> <Link to="/app/riwayat" className="underline">Lihat riwayat</Link></>}
              </p>
            )}
            <button
              disabled={mengirim}
              className="flex h-12 w-full items-center justify-center gap-2 rounded-full bg-primary font-semibold text-white transition hover:opacity-90 active:scale-[0.98] disabled:opacity-50"
            >
              <Send size={16} aria-hidden="true" /> {mengirim ? 'Mengirim...' : 'Ajukan Penarikan'}
            </button>
          </form>
        </Card>
        <div className="order-first md:order-none">
          <KartuSaldoTersedia saldo={saldo.saldo} tersedia={saldo.saldo_tersedia} />
        </div>
      </div>
    </div>
  )
}
```

### `src/components/penarikan/KolomNominal.jsx`

```jsx
import { rupiah } from '../../lib/format'

const PILIHAN = [20000, 50000, 100000]

// isian nominal dengan awalan Rp, plus tombol cepat
export default function KolomNominal({ value, onChange, onPilih, tersedia }) {
  return (
    <div>
      <label htmlFor="nominal" className="text-xs font-semibold">Nominal</label>
      <div className="relative mt-2">
        <span aria-hidden="true" className="absolute inset-y-0 left-4 flex items-center text-sm text-muted">Rp</span>
        <input
          id="nominal"
          type="number"
          min="20000"
          step="1"
          required
          placeholder="Masukkan nominal"
          value={value}
          onChange={onChange}
          className="h-12 w-full rounded-xl border border-outline bg-white pr-4 pl-11 font-semibold outline-none placeholder:font-normal placeholder:text-muted/60 focus:ring-2 focus:ring-primary"
        />
      </div>
      <div className="mt-3 flex flex-wrap gap-2">
        {PILIHAN.map((n) => (
          <button
            type="button"
            key={n}
            disabled={n > tersedia}
            onClick={() => onPilih(n)}
            aria-pressed={Number(value) === n}
            className={`rounded-full border px-4 py-1.5 text-xs font-semibold transition disabled:opacity-40 ${
              Number(value) === n ? 'border-primary bg-secondary' : 'border-outline bg-white hover:bg-background'
            }`}
          >
            {rupiah(n)}
          </button>
        ))}
      </div>
      <p className="mt-2 text-xs text-muted">Minimal penarikan {rupiah(20000)}</p>
    </div>
  )
}
```

### `src/components/penarikan/PilihMetode.jsx`

```jsx
import { Banknote, Landmark } from 'lucide-react'

const metode = [
  ['tunai', 'Tunai', Banknote],
  ['transfer', 'Transfer', Landmark],
]

export default function PilihMetode({ nilai, onPilih }) {
  return (
    <div>
      <p className="text-xs font-semibold">Metode Penarikan</p>
      <div className="mt-2 grid grid-cols-2 gap-3">
        {metode.map(([kode, label, Ikon]) => (
          <button
            type="button"
            key={kode}
            onClick={() => onPilih(kode)}
            aria-pressed={nilai === kode}
            className={`flex h-12 items-center justify-center gap-2 rounded-xl border text-sm font-semibold transition ${
              nilai === kode ? 'border-primary bg-secondary' : 'border-outline bg-white hover:bg-background'
            }`}
          >
            <Ikon size={16} aria-hidden="true" /> {label}
          </button>
        ))}
      </div>
    </div>
  )
}
```

### `src/components/penarikan/KolomTeks.jsx`

```jsx
export default function KolomTeks({ label, ...props }) {
  return (
    <label className="block">
      <span className="text-xs font-semibold">{label}</span>
      <input
        className="mt-2 h-12 w-full rounded-xl border border-outline bg-white px-4 outline-none placeholder:text-muted/60 focus:ring-2 focus:ring-primary"
        {...props}
      />
    </label>
  )
}
```

### `src/components/penarikan/KartuSaldoTersedia.jsx`

```jsx
import { Clock, Wallet } from 'lucide-react'
import { rupiah } from '../../lib/format'
import Card from '../ui/Card'

export default function KartuSaldoTersedia({ saldo, tersedia }) {
  const tertahan = saldo - tersedia

  return (
    <Card className="flex h-fit flex-col gap-5 bg-secondary!">
      <div className="flex items-center justify-between">
        <span className="text-sm">Saldo Tersedia</span>
        <span className="flex size-9 items-center justify-center rounded-full bg-white text-primary">
          <Wallet size={18} aria-hidden="true" />
        </span>
      </div>
      <div>
        <p data-testid="tersedia" className="text-5xl font-semibold">{rupiah(tersedia)}</p>
        {tertahan > 0 && (
          <p className="mt-2 text-sm">{rupiah(tertahan)} sedang menunggu persetujuan</p>
        )}
      </div>
      <p className="flex gap-2 rounded-xl bg-white p-3 text-sm text-muted">
        <Clock size={16} className="mt-0.5 shrink-0 text-primary" aria-hidden="true" />
        Penarikan diproses setelah disetujui admin. Tunai diambil di bank sampah, transfer dikirim ke rekening yang Anda isi.
      </p>
    </Card>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/tarik-saldo
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(nasabah): halaman tarik saldo"
git push -u origin fitur/tarik-saldo
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Buka **Tarik Saldo**. "Saldo Tersedia" harus sama dengan kolom `saldo_tersedia` akunmu (lihat Beranda).
2. Klik tombol **Rp20.000**. Isian nominal terisi `20000`. Tombol yang melebihi saldo tersedia tampak redup dan tidak bisa diklik.
3. Pilih **Tunai**, klik **Ajukan Penarikan**. Pesan sukses muncul. Di Supabase → `penarikan`: baris baru `metode = tunai`, `status = menunggu`, `info_rekening` kosong.
4. Pilih **Transfer**, isi Bank `BCA` dan Nomor Rekening `8290415520`, ajukan. Baris baru berisi `info_rekening = BCA - 8290415520`.
5. Saldo tersedia berkurang, dan muncul keterangan "... sedang menunggu persetujuan".
6. Isi nominal lebih besar dari saldo tersedia lalu ajukan: muncul "Saldo tidak cukup."
7. Isi nominal di bawah 20000: browser menolak (minimal Rp20.000).
8. Di HP lebar: kartu saldo tampil di atas form.

## 5. Selesai jika

- Penarikan baru tercatat di Supabase dengan status `menunggu` dan isi sesuai metode.
- Saldo tersedia berkurang setelah pengajuan.
- Nominal melebihi saldo ditolak dan pesan tampil.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Teks info di kartu hijau sengaja tidak menyebut nama bank sampah atau janji waktu proses karena tidak ada dasarnya di sistem.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| `Info rekening wajib diisi` padahal sudah diisi | Metode masih Tunai | Pilih Transfer lebih dulu |
| `Hanya nasabah` | Login memakai akun admin | Pakai akun nasabah |
