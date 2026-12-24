# Direktori Organisasi AnyDB

Organisasi dikongsi antara enjin. Direktori sistem memetakan sumber boleh dipercayai dan nombor ikatan dalam sumber tersebut kepada nombor organisasi. Sumber berbeza boleh menggunakan nombor ikatan yang sama. Sistem perniagaan mengekalkan hubungan ahli, projek, dan pembayaran masing-masing.

## Status Organisasi

`TiKvOrgStore::set_org_suspended` hanya kemas kini rekod induk organisasi. Log masuk, kemasukan sambungan, ikatan pengguna, dan pembukaan basis data menggunakan semula `OrgMeta::check_engine`; semak ketersediaan organisasi terlebih dahulu, kemudian semak kebenaran enjin. Apabila organisasi dipulihkan, enjin dan log masuk yang dilumpuhkan secara berasingan akan dipertahankan. Percubaan semula untuk mencipta organisasi tidak akan menetapkan semula status.

Melumpuhkan satu organisasi hanya menulis satu rekod; tetapan berulang tidak akan ditulis. Setelah pekerja menerima acara pelumpuhan, sambungan lama akan diputuskan berdasarkan nombor organisasi dan cap masa kemasukan pertama. Apabila sambungan terhibur diaktifkan semula, cap masa tersebut digunakan. Pelumpuhan dan pemulihan diproses secara berasingan walaupun dalam sekumpulan peneritahuan yang sama; peneritahuan pelumpuhan yang lewat tidak seharusnya memutus sambungan yang telah diautentikasi semula selepas pemulihan. Pertanyaan am tidak perlu menyemak semula direktori organisasi untuk tujuan ini.

Apabila arahan pengurusan dikembalikan, status organisasi telah dihantar. Pemutusan antara nod masih bergantung pada penghantaran peneritahuan. Akaun baca dasar dan penggunaan yang dilancarkan secara berasingan perlu dicabut secara berasingan.

## Cipta Basis Data

`TiKvOrgStore::create_db` membuang duplikat mengikut sumber, organisasi, ruang nama, dan nombor tiket. Nama paparan adalah unik mengikut organisasi, ruang, dan enjin. Enjin memasang sumber secara idempoten melalui `DbEngine`; direktori sistem menerbitkan pengguna dan log masuk khusus sebagai langkah terakhir. Selepas gangguan sambungan, parameter dan rantaian pengesahan yang sama digunakan semula. Ulang kirim tidak menetapkan semula kata laluan atau memulihkan kebenaran yang telah dicabut.

Nama basis data fizikal dan nama log masuk lalai menggunakan `db_<nombor_basis_data>`. Nombor basis data logik Valkey hanya memberi kesan kepada julat kek bagi basis data tersebut; penukaran basis data logik tidak mengubah organisasi, nombor basis data, atau pengguna pengebijakan. Pertanyaan perniagaan am tidak menginterpretasikan sumber mengikut nama paparan.

## Ikatan Dua Log Masuk Kepada Pengguna yang Sama

Program pengurusan mengautentikasi dahulu untuk mengesahkan bahawa kedua-dua log masuk itu milik organisasi semasa. Contoh di bawah mengaitkan log masuk Valkey dengan log masuk PostgreSQL sedia ada sebelum sambungan dibuka. Contoh lengkap terdapat dalam `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Apabila `None` dihantar, log masuk yang belum diikat akan mendapat nombor pengguna baharu. Apabila log masuk sumber dihantar, sumber tersebut mestilah telah diikat. Kedua-dua log masuk mestilah membenarkan log masuk. Ikatan yang berulang akan mengembalikan nombor asal; menukar ikatan kepada pengguna lain akan gagal.
- Luluskan nombor organisasi dan `owner.get()` kepada basis data pengurusan. Nombor peranan sahaja sah di dalam enjin; nama atau nombor yang sama tidak membuktikan bahawa ia milik pengguna yang sama. Jika log masuk lama belum diikat, hanya kumpulan lalai akan digunakan.
- `TiKvOrgStore::bind_user` mengembalikan nombor pengguna dan cap masa penghantaran (pilihan). Apabila terdapat penulisan, cache log masuk perlu dibuat tidak sah. Apabila operasi dilakukan melalui `EngineCtx::bind_user` hos PostgreSQL, cache log masuk yang didaftarkan akan dimaklumkan. Sesi yang telah log masuk perlu mengautentikasi semula untuk mendapatkan identiti baharu.
- Nombor pengguna disimpan bersama rekod log masuk dalam TiKV. Pada tahap ini, ikatan memerlukan panggilan ke antaramuka Rust. Dasar dan penggunaan boleh diakses melalui `hivk` atau `valkey-cli`.
