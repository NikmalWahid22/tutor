# 00. Dasar dashboard: navbar, menu bawah, layout, StatusBadge

**PIC:** Nikmal  
**Branch:** `fitur/dasar-dashboard`  
**Tujuan:** Kerangka yang dipakai semua halaman nasabah dan admin. Harus di-merge lebih dulu sebelum halaman lain.

## 0. Sebelum mulai

- Folder project sudah ter-clone dan `.env` sudah ada.
- Komponen bersama (`Button`, `Card`, `Input`, `StatusBadge`) sudah ada di `src/components/ui/`.
- `fitur/landing`, `fitur/login-ui`, dan `fitur/daftar-ui` sudah di-merge (animasi `.animasi-masuk` ada di `index.css`).

## 1. File yang dibuat atau diubah

| File | Folder | Status |
|---|---|---|
| `Navbar.jsx` | `src/components/` | timpa |
| `DashboardLayout.jsx` | `src/layouts/` | timpa |
| `MenuTengah.jsx` | `src/components/dashboard/` | baru |
| `MenuAkun.jsx` | `src/components/dashboard/` | baru |
| `BottomNavDashboard.jsx` | `src/components/dashboard/` | baru |
| `ikonMenu.js` | `src/components/dashboard/` | baru |
| `StatusBadge.jsx` | `src/components/ui/` | timpa |

Status "timpa" artinya file itu sudah ada dari tahap awal (isinya masih sederhana). Ganti seluruh isinya dengan kode di bawah. Status "baru" artinya buat file baru, dan buat foldernya kalau belum ada.

## 2. Kode

Salin tiap file persis seperti di bawah. Jangan ubah isinya sendiri; kalau ada yang ingin diubah, bilang dulu ke Nikmal.

### `src/components/Navbar.jsx`

```jsx
import { Link } from 'react-router-dom'
import { Recycle } from 'lucide-react'
import { useAuth } from '../context/useAuth'
import MenuTengah from './dashboard/MenuTengah'
import MenuAkun from './dashboard/MenuAkun'

export default function Navbar({ menu }) {
  const { profile } = useAuth()

  return (
    <header className="sticky top-0 z-20 bg-background/90 backdrop-blur">
      <div className="mx-auto flex max-w-7xl items-center justify-between gap-4 px-4 py-3 md:grid md:px-6 md:grid-cols-[minmax(0,1fr)_auto_minmax(0,1fr)]">
        <div className="flex items-center gap-3">
          <Link to={menu[0].to} className="flex items-center gap-2 font-semibold text-primary">
            <span className="flex size-9 items-center justify-center rounded-full bg-primary text-white">
              <Recycle size={18} aria-hidden="true" />
            </span>
            SetorHijau
          </Link>
          <span aria-hidden="true" className="hidden h-4 w-px bg-outline lg:block" />
          <p className="hidden text-sm lg:block">Halo, {profile?.nama}</p>
        </div>
        <MenuTengah menu={menu} />
        <div className="flex justify-end">
          <MenuAkun />
        </div>
      </div>
    </header>
  )
}
```

### `src/layouts/DashboardLayout.jsx`

```jsx
import { Outlet, useLocation } from 'react-router-dom'
import Navbar from '../components/Navbar'
import BottomNavDashboard from '../components/dashboard/BottomNavDashboard'

export default function DashboardLayout({ menu }) {
  const { pathname } = useLocation()

  return (
    <div className="min-h-screen bg-background pb-20 md:pb-0">
      <Navbar menu={menu} />
      {/* key membuat animasi masuk berulang setiap pindah halaman */}
      <main key={pathname} className="animasi-masuk mx-auto max-w-7xl px-4 py-4 md:px-6">
        <Outlet />
      </main>
      <BottomNavDashboard menu={menu} />
    </div>
  )
}
```

### `src/components/dashboard/MenuTengah.jsx`

```jsx
import { NavLink } from 'react-router-dom'

// menu berbentuk pil di tengah navbar (layar lebar)
export default function MenuTengah({ menu }) {
  return (
    <nav aria-label="Menu utama" className="hidden gap-1 rounded-full bg-white p-1.5 shadow-sm md:flex">
      {menu.map((m) => (
        <NavLink
          key={m.to}
          to={m.to}
          end
          className={({ isActive }) =>
            `rounded-full px-5 py-2 text-sm font-semibold transition ${
              isActive ? 'bg-secondary text-primary' : 'text-muted hover:bg-background hover:text-primary'
            }`
          }
        >
          {m.label}
        </NavLink>
      ))}
    </nav>
  )
}
```

### `src/components/dashboard/MenuAkun.jsx`

```jsx
import { useEffect, useRef, useState } from 'react'
import { LogOut } from 'lucide-react'
import { useAuth } from '../../context/useAuth'

const inisial = (nama = '') =>
  nama.trim().split(/\s+/).slice(0, 2).map((k) => k[0]).join('').toUpperCase() || '?'

// avatar di kanan atas; diklik untuk membuka menu Keluar
export default function MenuAkun() {
  const { profile, logout } = useAuth()
  const [buka, setBuka] = useState(false)
  const kotak = useRef(null)

  useEffect(() => {
    if (!buka) return
    const tutup = (e) => (e.type === 'keydown' ? e.key === 'Escape' : !kotak.current?.contains(e.target)) && setBuka(false)
    document.addEventListener('mousedown', tutup)
    document.addEventListener('keydown', tutup)
    return () => {
      document.removeEventListener('mousedown', tutup)
      document.removeEventListener('keydown', tutup)
    }
  }, [buka])

  return (
    <div ref={kotak} className="relative">
      <button
        onClick={() => setBuka(!buka)}
        aria-expanded={buka}
        aria-label="Menu akun"
        className="flex size-10 items-center justify-center rounded-full bg-primary text-sm font-semibold text-white transition hover:opacity-90"
      >
        {inisial(profile?.nama)}
      </button>
      {buka && (
        <div className="animasi-masuk absolute right-0 mt-2 w-48 rounded-2xl border border-outline bg-white p-2 shadow-lg">
          <p className="truncate px-3 py-2 text-sm font-semibold">{profile?.nama}</p>
          <button
            onClick={logout}
            className="flex w-full items-center gap-2 rounded-xl px-3 py-2 text-sm text-red-700 hover:bg-red-50"
          >
            <LogOut size={16} aria-hidden="true" /> Keluar
          </button>
        </div>
      )}
    </div>
  )
}
```

### `src/components/dashboard/BottomNavDashboard.jsx`

```jsx
import { NavLink } from 'react-router-dom'
import { ikonUntuk } from './ikonMenu'

// menu bawah seperti aplikasi, hanya di HP
export default function BottomNavDashboard({ menu }) {
  return (
    <nav aria-label="Menu bawah" className="fixed inset-x-0 bottom-0 z-30 flex border-t border-outline bg-white md:hidden">
      {menu.map((m) => {
        const Ikon = ikonUntuk(m.to)
        return (
          <NavLink
            key={m.to}
            to={m.to}
            end
            className={({ isActive }) =>
              `flex min-w-0 flex-1 flex-col items-center gap-0.5 py-2 text-[11px] font-semibold transition ${
                isActive ? 'text-primary' : 'text-muted'
              }`
            }
          >
            {({ isActive }) => (
              <>
                <span className={`flex h-7 w-12 items-center justify-center rounded-full transition ${isActive ? 'bg-secondary' : ''}`}>
                  <Ikon size={18} aria-hidden="true" />
                </span>
                <span className="max-w-full truncate px-1">{m.label}</span>
              </>
            )}
          </NavLink>
        )
      })}
    </nav>
  )
}
```

### `src/components/dashboard/ikonMenu.js`

```js
import { ClipboardCheck, Circle, History, House, LayoutDashboard, Recycle, Tag, Users, Wallet } from 'lucide-react'

// ikon untuk bottom nav di HP, dicari dari alamat menu
const ikon = {
  '/app': House,
  '/app/setor': Recycle,
  '/app/riwayat': History,
  '/app/tarik': Wallet,
  '/admin': LayoutDashboard,
  '/admin/setoran': ClipboardCheck,
  '/admin/penarikan': Wallet,
  '/admin/harga': Tag,
  '/admin/nasabah': Users,
}

export const ikonUntuk = (to) => ikon[to] ?? Circle
```

### `src/components/ui/StatusBadge.jsx`

```jsx
const gaya = {
  menunggu: 'bg-orange-100 text-orange-800',
  terverifikasi: 'bg-green-100 text-green-800',
  disetujui: 'bg-green-100 text-green-800',
  ditolak: 'bg-red-100 text-red-800',
}

export default function StatusBadge({ status, kecil = false }) {
  return (
    <span className={`rounded-full capitalize ${kecil ? 'px-2 py-0.5 text-xs' : 'px-3 py-1 text-sm'} ${gaya[status]}`}>
      {status}
    </span>
  )
}
```

## 3. Perintah git

```powershell
git switch main
git pull
npm install
git switch -c fitur/dasar-dashboard
```

Taruh semua file dari bagian 2 ke folder masing-masing, lalu:

```powershell
npm run dev
```

Tes dulu (bagian 4). Kalau sudah lolos:

```powershell
npm run build
git add .
git commit -m "feat(ui): navbar, menu bawah HP, dan layout dashboard"
git push -u origin fitur/dasar-dashboard
```

Lalu buka GitHub, klik **Compare & pull request**, pastikan base-nya `main`, isi judul seperti pesan commit, dan klik **Create pull request**. Yang menekan **Merge** hanya Nikmal.

## 4. Cara tes

1. Login sebagai **nasabah**. Navbar tampil: logo, "Halo, nama", menu pil di tengah, avatar inisial di kanan.
2. Klik semua menu. Menu aktif berubah warna lime dan halaman berpindah dengan animasi halus.
3. Klik avatar. Muncul menu **Keluar**. Tutup dengan tombol Esc dan dengan klik di luar menu.
4. Persempit jendela browser sampai selebar HP. Menu pindah ke bawah (dengan ikon) dan tidak ada geser samping.
5. Logout, lalu login sebagai **admin**. Menu admin (Ringkasan, Setoran, Penarikan, Harga, Nasabah) tampil dengan cara yang sama.

## 5. Selesai jika

- Navbar tampil rapi dan menu berada tepat di tengah di layar laptop.
- Menu bawah muncul di lebar HP dan menu di tengah hilang.
- Tombol Keluar berfungsi.
- `npm run build` selesai tanpa error.

## 6. Catatan jujur

- Kode ini sudah dicoba di sisi pembuat dengan data tiruan (build lolos, tampilan di layar laptop dan HP, tidak ada geser samping). **Belum dicoba dengan Supabase asli.** Hasil tes kamu di langkah 4 adalah bukti yang sebenarnya.
- Kalau ada perubahan sementara untuk tes (misalnya mengubah nama tabel atau URL), catat dan kembalikan sebelum commit.
- Jangan kirim isi `.env`, kunci, atau password ke chat.
- Ikon lonceng notifikasi dari desain Stitch sengaja tidak dipasang karena fiturnya belum ada.

## 7. Kalau ada error

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| `UNRESOLVED_IMPORT` atau `Could not resolve` saat build | File salah folder atau salah nama | Cocokkan dengan tabel di bagian 1, huruf besar-kecil harus sama persis |
| `does not provide an export named ...` | Versi `lucide-react` belum terpasang | `npm install`, lalu restart `npm run dev` |
| Tampilan berantakan atau kelas Tailwind tidak jalan | Server dev belum mengenali file baru | Hentikan `npm run dev` (Ctrl+C), jalankan lagi, lalu Ctrl+Shift+R di browser |
| Halaman kosong dan Console (F12) berisi error merah | Ada kode yang salah ketik atau data gagal dimuat | Salin pesan error apa adanya dan kirim ke Nikmal |
| `git switch` ditolak karena ada perubahan | Ada file yang terubah di branch sebelumnya | `git status`, lalu commit atau `git restore` file yang tidak sengaja berubah |
