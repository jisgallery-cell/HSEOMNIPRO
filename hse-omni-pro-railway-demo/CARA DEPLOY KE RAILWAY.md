# Cara Deploy Demo HSE OMNI PRO ke Railway

Folder ini sudah berisi semua yang dibutuhkan untuk di-deploy sebagai **versi demo publik** di Railway:

- `index.html` — build khusus demo (mode `DEMO_MODE = true`)
- `package.json` — perintah start untuk menjalankan static server (`serve`)
- `railway.json` — konfigurasi build/deploy Railway

## Apa bedanya versi ini dari file yang dijual ke customer?

Versi ini **otomatis melewati layar Setup** dan langsung menampilkan Dashboard berisi data contoh, supaya pengunjung bisa langsung mencoba tanpa isi form apa pun.

Setiap kali pengunjung mengeklik tombol **"+ Tambah Data"**, **"+ Lapor Insiden"**, atau **"+ Tambah Anggota"** di modul mana pun, mereka **tidak** akan benar-benar bisa menambah data baru — sebagai gantinya, tab baru otomatis terbuka ke halaman pembelian:
`https://lynk.id/js.digital/k2ej6d2ddo5l`

Melihat detail, mengedit, atau menghapus data **contoh** yang sudah ada tetap bisa dilakukan bebas (supaya pengunjung tetap bisa merasakan seluruh fitur aplikasi), hanya aksi "tambah data baru" yang diarahkan ke halaman pembelian. Ada juga pil oranye "MODE DEMO · Beli Versi Lengkap" di pojok kanan atas yang selalu terlihat dan bisa diklik kapan saja.

File `hse-omni-pro.html` / paket ZIP yang dikirim ke customer **tidak** memakai batasan ini — itu adalah build normal yang sepenuhnya berfungsi.

---

## Opsi A — Deploy lewat GitHub + Dashboard Railway (paling mudah)

1. Buat repository baru di GitHub (bisa lewat web github.com, atau `git init` dari folder ini).
2. Upload/push seluruh isi folder ini (`index.html`, `package.json`, `railway.json`) ke repo tersebut.
3. Buka [railway.app](https://railway.app) → login → **New Project** → **Deploy from GitHub repo**.
4. Pilih repo yang baru dibuat.
5. Railway akan otomatis mendeteksi `package.json` dan menjalankan `npm install` lalu perintah `start` di dalamnya (menjalankan static server `serve`). Tidak perlu setting tambahan.
6. Setelah build selesai, buka tab **Settings → Networking** pada service tersebut, klik **Generate Domain** untuk mendapatkan URL publik (contoh: `hse-omni-pro-demo.up.railway.app`).
7. Selesai — bagikan URL tersebut ke siapa pun yang ingin mencoba.

## Opsi B — Deploy langsung dari folder ini lewat Railway CLI

Jalankan perintah berikut **di terminal komputer Anda sendiri** (bukan di sini), dari dalam folder `railway-deploy`:

```bash
npm install -g @railway/cli
railway login          # akan membuka browser untuk login ke akun Railway Anda
railway init            # buat project baru (atau pilih project yang sudah ada)
railway up               # upload & deploy folder ini
railway domain           # generate URL publik
```

`railway login` perlu dijalankan langsung oleh Anda karena membuka jendela browser untuk otentikasi ke akun Railway pribadi Anda — ini tidak bisa dilakukan dari sesi ini.

---

## Mengganti link pembelian di kemudian hari

Jika link Lynk.id berubah, cari baris berikut di `index.html` dan ganti URL-nya, lalu deploy ulang:

```js
const DEMO_PURCHASE_URL = "https://lynk.id/js.digital/k2ej6d2ddo5l";
```

Baris ini ada di dalam tag `<script>`, di bagian awal dekat deklarasi `DEMO_MODE`. Ada 1 tempat lain yang juga memuat URL yang sama secara manual — atribut `href` pada badge "MODE DEMO" di topbar. Cari `lynk.id` di file (2 kemunculan) untuk menemukan & mengganti keduanya sekaligus.

## Reset data demo

Karena aplikasi ini 100% berjalan di browser pengunjung (tanpa database di server), setiap pengunjung punya "sesi"-nya sendiri, dan setiap kali halaman di-refresh, data demo otomatis ter-reset ke data contoh awal. Anda tidak perlu melakukan apa pun untuk membersihkan data — tidak ada data yang benar-benar tersimpan di server Railway.
