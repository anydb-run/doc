# Direktori Organisasi AnyDB

Organisasi dibagikan lintas mesin. Direktori sistem memetakan sumber tepercaya dan nomor pengikat dalam sumber ke nomor organisasi. Sumber berbeda dapat menggunakan nomor pengikat yang sama. Sistem bisnis mempertahankan hubungan anggota, proyek, dan pembayarannya sendiri.

## Status Organisasi

`TiKvOrgStore::set_org_suspended` hanya memperbarui catatan utama organisasi. Login, izin koneksi, pengikatan pengguna, dan pembukaan database menggunakan ulang `OrgMeta::check_engine`, terlebih dahulu memeriksa ketersediaan organisasi, kemudian memeriksa izin mesin. Saat memulihkan organisasi, mesin dan login yang dinonaktifkan secara terpisah tetap dipertahankan. Mencoba membuat organisasi ulang tidak akan mereset status.

Menonaktifkan organisasi hanya menulis satu catatan, pengaturan berulang tidak ditulis. Setelah worker menerima acara penonaktifan, koneksi lama diputuskan berdasarkan nomor organisasi dan timestamp akses pertama. Koneksi tidur yang dibangunkan menggunakan timestamp tersebut. Penonaktifan dan pemulihan diproses secara terpisah meskipun dalam satu batch notifikasi, notifikasi penonaktifan yang terlambat tidak boleh memutus koneksi yang telah diotentikasi ulang setelah pemulihan. Kueri biasa tidak perlu memeriksa kembali direktori organisasi untuk ini.

Saat perintah manajemen mengembalikan, status organisasi telah dikomitmenn. Pemutusan koneksi lintas node masih bergantung pada pengiriman notifikasi. Akun baca kebijakan dan kuota untuk deployment independen perlu dicabut secara terpisah.

## Membuat database

`TiKvOrgStore::create_db` melakukan deduplikasi berdasarkan sumber, organisasi, namespace, dan nomor tiket. Nama tampilan unik per organisasi, space, dan mesin. Mesin memasang sumber daya secara idempoten melalui `DbEngine`, direktori sistem terakhir menerbitkan pengguna dan login khusus. Setelah koneksi terputus, parameter dan string validasi yang sama digunakan ulang. Replay tidak mereset kata sandi atau memulihkan izin yang telah dicabut.

Nama fisik database dan nama login default menggunakan `db_<nomor_db>`. Nomor logika Valkey hanya memengaruhi rentang key database tersebut, berpindah ke database logika lain tidak mengubah organisasi, nomor database, atau pengguna penagihan. Kueri bisnis biasa tidak memecah sumber daya berdasarkan nama tampilan.

## Mengikatkan dua login ke pengguna yang sama

Program manajemen terlebih dahulu melakukan autentikasi, memastikan kedua login merupakan bagian dari organisasi saat ini. Contoh di bawah, sebelum membuka koneksi, mengasosiasikan login Valkey ke login PostgreSQL yang sudah ada. Contoh lengkap lihat `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Saat `None` dimasukkan, login yang belum terikat mendapatkan nomor pengguna baru. Saat login sumber dimasukkan, sumber harus sudah terikat. Kedua login harus mengizinkan login. Pengikatan berulang mengembalikan nomor asli, mengubah ikatan ke pengguna lain akan gagal.
- Berikan nomor organisasi dan `owner.get()` ke database manajemen. Nomor peran hanya valid di dalam mesin, nama atau nomor yang sama tidak membuktikan bahwa keduanya adalah pengguna yang sama. Login lama yang belum terikat hanya menggunakan grup default.
- `TiKvOrgStore::bind_user` mengembalikan nomor pengguna dan timestamp commit opsional. Saat ada penulisan, cache login perlu diinvalidasikan. Operasi melalui `EngineCtx::bind_user` host PostgreSQL akan memberi tahu cache login yang terdaftar. Sesi yang sudah login perlu mengautentikasi ulang untuk mendapatkan identitas baru.
- Nomor pengguna disimpan di TiKV bersama catatan login. Saat ini pengikatan memerlukan pemanggilan antarmuka Rust. Kebijakan dan kuota dapat diakses dengan `hivk` atau `valkey-cli`.
