# Halaman Admin: Penarikan Saldo

**PIC:** Rehan  
**Branch:** `fitur/admin-penarikan`  
**Tujuan:** Petugas meninjau pengajuan penarikan, lalu menyetujui (setelah uang diserahkan) atau menolak. Keputusan dicatat oleh fungsi `proses_penarikan` di server.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan file `.env` sudah ada (minta ke Nikmal kalau belum; jangan di-commit).
- PR `00-DASAR` (navbar dan layout) sudah di-merge ke `main`.
- Ada **akun admin** (peran `admin`) di Supabase; minta Nikmal. Akun admin tidak bisa dibuat lewat halaman Daftar.
- Ada **akun nasabah yang punya saldo** (minimal satu setoran terverifikasi) untuk membuat pengajuan penarikan tes. Pengajuan dibuat lewat halaman Tarik Saldo nasabah.
- Tidak ada SQL baru: fungsi `proses_penarikan` sudah ada dari `05-supabase-schema.sql`.

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Penarikan.jsx` | `src/pages/admin/` | timpa |
| `useDaftarPenarikan.js` | `src/components/pencairan/` | baru |
| `TabelPenarikan.jsx` | `src/components/pencairan/` | baru |
| `ModalKonfirmasi.jsx` | `src/components/pencairan/` | baru |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/pages/admin/Penarikan.jsx`

```jsx
import { useState } from 'react'
import { supabase } from '../../lib/supabase'
import { useDaftarPenarikan } from '../../components/pencairan/useDaftarPenarikan'
import TabelPenarikan from '../../components/pencairan/TabelPenarikan'
import ModalKonfirmasi from '../../components/pencairan/ModalKonfirmasi'
import Card from '../../components/ui/Card'

export default function Penarikan() {
  const { daftar, error, muat } = useDaftarPenarikan()
  const [pilihan, setPilihan] = useState(null) // { penarikan, setuju }
  const [pesan, setPesan] = useState(null) // { ok, teks }
  const [mengirim, setMengirim] = useState(false)

  async function proses() {
    setMengirim(true)
    setPesan(null)
    const { error } = await supabase.rpc('proses_penarikan', { p_id: pilihan.penarikan.id, p_setuju: pilihan.setuju })
    setMengirim(false)
    if (error) setPesan({ ok: false, teks: 'Gagal: ' + error.message })
    else setPesan({ ok: true, teks: pilihan.setuju ? 'Penarikan disetujui.' : 'Penarikan ditolak.' })
    setPilihan(null)
    muat()
  }

  if (daftar === null) return <p>Memuat...</p>

  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold">Penarikan Saldo</h1>
        <p className="mt-1 text-sm text-muted">Tinjau pengajuan pencairan saldo warga dan konfirmasi penyerahan dana.</p>
      </div>

      {(pesan || error) && (
        <p role="status" className={`text-sm font-semibold ${pesan?.ok ? 'text-primary' : 'text-red-700'}`}>
          {pesan?.teks ?? error}
        </p>
      )}

      <Card className="px-3 py-4 md:px-3">
        {daftar.length === 0 ? (
          <p className="py-10 text-center text-sm text-muted">Belum ada pengajuan penarikan.</p>
        ) : (
          <TabelPenarikan daftar={daftar} mengirim={mengirim} onPilih={(penarikan, setuju) => setPilihan({ penarikan, setuju })} />
        )}
      </Card>

      {pilihan && (
        <ModalKonfirmasi
          penarikan={pilihan.penarikan}
          setuju={pilihan.setuju}
          mengirim={mengirim}
          onBatal={() => setPilihan(null)}
          onYa={proses}
        />
      )}
    </div>
  )
}
```

### `src/components/pencairan/useDaftarPenarikan.js`

```js
import { useCallback, useEffect, useState } from 'react'
import { supabase } from '../../lib/supabase'

const KOLOM =
  'id, created_at, nominal, metode, info_rekening, status, nasabah:profiles!penarikan_nasabah_id_fkey(nama)'

// semua penarikan yang menunggu, ditambah 30 yang sudah diproses terakhir
export function useDaftarPenarikan() {
  const [daftar, setDaftar] = useState(null)
  const [error, setError] = useState('')

  const muat = useCallback(async () => {
    const [menunggu, selesai] = await Promise.all([
      supabase.from('penarikan').select(KOLOM).eq('status', 'menunggu').order('created_at', { ascending: false }),
      supabase.from('penarikan').select(KOLOM).neq('status', 'menunggu').order('created_at', { ascending: false }).limit(30),
    ])
    if (menunggu.error || selesai.error) {
      setError('Gagal memuat penarikan.')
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

### `src/components/pencairan/TabelPenarikan.jsx`

```jsx
import { rupiah } from '../../lib/format'
import StatusBadge from '../ui/StatusBadge'

const KOLOM = 'md:grid-cols-[minmax(0,1fr)_minmax(0,1.2fr)_minmax(0,1fr)_minmax(0,0.8fr)_minmax(0,1.3fr)_minmax(0,1fr)_minmax(0,1.3fr)]'
const judul = ['Tanggal', 'Nasabah', 'Nominal', 'Metode', 'Rekening', 'Status', 'Aksi']
const tanggal = (t) => new Date(t).toLocaleDateString('id-ID', { day: '2-digit', month: 'short', year: 'numeric' })
const metode = (m) => (m === 'transfer' ? 'Transfer' : 'Tunai')

export default function TabelPenarikan({ daftar, mengirim, onPilih }) {
  return (
    <div>
      <div className={`hidden gap-4 border-b border-outline px-3 pb-3 text-xs font-semibold text-muted md:grid ${KOLOM}`}>
        {judul.map((j, i) => (
          <span key={j} className={i === judul.length - 1 ? 'text-right' : ''}>{j}</span>
        ))}
      </div>
      <ul>
        {daftar.map((p) => {
          const menunggu = p.status === 'menunggu'
          return (
            <li key={p.id} className={`rounded-xl px-3 py-3 md:grid md:items-center md:gap-4 ${KOLOM}`}>
              <p className="hidden text-sm text-muted md:block">{tanggal(p.created_at)}</p>

              <div className="flex items-start justify-between gap-3 md:contents">
                <div className="min-w-0">
                  <p className="truncate text-sm font-semibold md:font-normal">{p.nasabah?.nama ?? 'Nasabah'}</p>
                  <p className="truncate text-xs text-muted md:hidden">
                    {tanggal(p.created_at)} · {metode(p.metode)}{p.info_rekening ? ` · ${p.info_rekening}` : ''}
                  </p>
                </div>
                <p className="shrink-0 text-sm font-bold md:text-base">{rupiah(p.nominal)}</p>
              </div>

              <p className="hidden text-sm md:block">{metode(p.metode)}</p>
              <p className="hidden truncate text-sm text-muted md:block">{p.info_rekening || '—'}</p>

              <div className="mt-2 flex items-center justify-between gap-2 md:contents">
                <span className="md:justify-self-start"><StatusBadge status={p.status} kecil /></span>
                <div className="flex items-center justify-end gap-2">
                  {menunggu ? (
                    <>
                      <button
                        type="button"
                        disabled={mengirim}
                        onClick={() => onPilih(p, true)}
                        className="rounded-full bg-primary px-4 py-1 text-xs font-semibold text-white transition hover:opacity-90 active:scale-95 disabled:opacity-50"
                      >
                        Setujui
                      </button>
                      <button
                        type="button"
                        disabled={mengirim}
                        onClick={() => onPilih(p, false)}
                        className="rounded-full border border-outline bg-white px-4 py-1 text-xs font-semibold text-red-700 transition hover:bg-red-50 active:scale-95 disabled:opacity-50"
                      >
                        Tolak
                      </button>
                    </>
                  ) : (
                    <span className="text-xs text-muted">Selesai</span>
                  )}
                </div>
              </div>
            </li>
          )
        })}
      </ul>
    </div>
  )
}
```

### `src/components/pencairan/ModalKonfirmasi.jsx`

```jsx
import { useEffect } from 'react'
import { createPortal } from 'react-dom'
import { Banknote, CircleX, X } from 'lucide-react'
import { rupiah } from '../../lib/format'

// isi teks tergantung keputusan dan metode
function teks(p, setuju) {
  if (!setuju) {
    return {
      judul: 'Tolak penarikan ini?',
      isi: 'Saldo nasabah tidak dikurangi. Status akan langsung berubah menjadi Ditolak.',
      tombol: 'Ya, Tolak',
    }
  }
  return {
    judul: p.metode === 'transfer' ? 'Uang sudah ditransfer ke nasabah?' : 'Uang sudah diserahkan ke nasabah?',
    isi: 'Pastikan dana telah diterima nasabah sebelum menyetujui penarikan ini. Status akan langsung berubah menjadi Disetujui.',
    tombol: 'Ya, Setujui',
  }
}

export default function ModalKonfirmasi({ penarikan, setuju, mengirim, onBatal, onYa }) {
  useEffect(() => {
    const tutup = (e) => e.key === 'Escape' && !mengirim && onBatal()
    window.addEventListener('keydown', tutup)
    return () => window.removeEventListener('keydown', tutup)
  }, [mengirim, onBatal])

  const t = teks(penarikan, setuju)
  const Ikon = setuju ? Banknote : CircleX

  return createPortal(
    <div
      className="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4"
      onClick={() => !mengirim && onBatal()}
    >
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="judul-konfirmasi"
        onClick={(e) => e.stopPropagation()}
        className="w-full max-w-sm rounded-3xl bg-white p-6 shadow-xl"
      >
        <div className="flex items-center gap-3">
          <span className={`flex size-10 shrink-0 items-center justify-center rounded-full ${setuju ? 'bg-secondary text-primary' : 'bg-red-100 text-red-700'}`}>
            <Ikon size={18} aria-hidden="true" />
          </span>
          <h2 id="judul-konfirmasi" className="flex-1 font-bold leading-tight">{t.judul}</h2>
          <button
            type="button"
            aria-label="Tutup"
            disabled={mengirim}
            onClick={onBatal}
            className="flex size-9 shrink-0 items-center justify-center rounded-full bg-background transition hover:bg-outline/50"
          >
            <X size={16} aria-hidden="true" />
          </button>
        </div>

        <div className="mt-5 rounded-xl bg-background p-4">
          <div className="flex items-center justify-between gap-3">
            <p className="truncate font-semibold">{penarikan.nasabah?.nama ?? 'Nasabah'}</p>
            <p className="shrink-0 font-bold">{rupiah(penarikan.nominal)}</p>
          </div>
          <p className="mt-1 break-words text-xs text-muted">
            {penarikan.metode === 'transfer' ? `Transfer — ${penarikan.info_rekening ?? '-'}` : 'Tunai'}
          </p>
        </div>

        <p className="mt-4 text-sm text-muted">{t.isi}</p>

        <div className="mt-5 grid grid-cols-2 gap-3">
          <button
            type="button"
            disabled={mengirim}
            onClick={onBatal}
            className="h-12 rounded-full border border-outline bg-white text-sm font-semibold transition hover:bg-background disabled:opacity-50"
          >
            Batal
          </button>
          <button
            type="button"
            autoFocus
            disabled={mengirim}
            onClick={onYa}
            className={`h-12 rounded-full text-sm font-semibold text-white transition hover:opacity-90 active:scale-[0.98] disabled:opacity-50 ${setuju ? 'bg-primary' : 'bg-red-700'}`}
          >
            {mengirim ? 'Memproses...' : t.tombol}
          </button>
        </div>
      </div>
    </div>,
    document.body,
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/admin-penarikan
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(admin): halaman penarikan saldo"
git push -u origin fitur/admin-penarikan
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **nasabah**, buka `/app/tarik`, ajukan dua penarikan: satu **Tunai** (Rp20.000) dan satu **Transfer** (isi Bank `BCA`, Nomor Rekening `8290415520`).
2. Login sebagai **admin** (jendela lain atau mode incognito), buka `/admin/penarikan`. Kedua pengajuan tampil berstatus **Menunggu**. Kolom Rekening penarikan tunai berisi tanda "—", yang transfer berisi `BCA - 8290415520`.
3. Klik **Setujui** pada yang tunai. Muncul pertanyaan "Uang sudah diserahkan ke nasabah?" lengkap dengan nama, nominal, dan metode. Tekan **Esc**: jendela tertutup dan tidak ada yang berubah.
4. Klik **Setujui** lagi, lalu **Ya, Setujui**. Muncul "Penarikan disetujui." dan status berubah menjadi **Disetujui** dengan keterangan "Selesai" di kolom Aksi.
5. Klik **Tolak** pada yang transfer, lalu **Ya, Tolak**. Status berubah menjadi **Ditolak**.
6. Login ulang sebagai nasabah. Riwayat → tab Penarikan menunjukkan Disetujui dan Ditolak. Saldo berkurang hanya sebesar penarikan yang disetujui. Cocokkan dengan tabel `penarikan` di Supabase.
7. **Tes proses ganda:** buat pengajuan baru, buka `/admin/penarikan` di dua tab. Setujui di tab 1, lalu coba setujui di tab 2. Tab 2 harus menampilkan "Gagal: Penarikan tidak ditemukan atau sudah diproses".
8. **Tes akses:** login sebagai nasabah lalu buka `/admin/penarikan` langsung lewat alamat. Nasabah tidak boleh bisa memakainya.
9. Persempit browser sampai selebar HP. Tiap pengajuan menjadi satu kartu ringkas, jendela konfirmasi tampil di tengah layar, dan tidak ada geser samping.

## 5. Selesai jika

- Penarikan menunggu bisa disetujui dan ditolak lewat jendela konfirmasi, statusnya tercatat di Supabase.
- Baris yang sudah diproses tidak punya tombol aksi.
- Proses ganda di dua tab ditolak server dengan pesan jelas.
- Nasabah tidak bisa memakai halaman dan fungsinya.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Keamanan ada di server: hanya admin yang boleh memanggil `proses_penarikan`, dan penarikan yang sudah diproses tidak bisa diproses ulang. Jendela konfirmasi hanya pengaman agar tidak salah klik.
- Aplikasi ini hanya mencatat keputusan. Uang tunai atau transfer sebenarnya diserahkan petugas di luar aplikasi, jadi tombol Setujui baru ditekan setelah uangnya benar-benar sampai.
- Beda dari desain Stitch: lonceng notifikasi tidak dipasang; kolom Rekening penarikan tunai berisi "—" (bukan teks karangan); tombol Tolak juga memakai jendela konfirmasi. Tabel menampilkan semua menunggu ditambah 30 pengajuan terakhir yang sudah diproses.
- Pengambilan nama nasabah memakai `profiles!penarikan_nasabah_id_fkey(nama)`. Ini baru terbukti di langkah 2 tes kamu.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
| Nama nasabah tampil "Nasabah" semua | Embed `profiles!penarikan_nasabah_id_fkey` gagal atau RLS | Pastikan login sebagai admin; kirim pesan error dari tab Network ke Nikmal |
| `Hanya admin` | Login memakai akun nasabah | Pakai akun admin |
| Jendela konfirmasi tampil di tempat aneh atau tertutup menu | Jendela tidak ikut `createPortal` | Pastikan `ModalKonfirmasi.jsx` persis sama dengan kode di bagian 2 |
| Daftar kosong padahal ada pengajuan | Akun bukan admin sehingga RLS menyembunyikan baris | Cek kolom `role` akun di tabel `profiles` |
