# anydb_fts

Tiga kemampuan tingkat kedua anydb: pencarian teks lengkap, keamanan tingkat baris, dan notifikasi peristiwa klaster.

Ketiga subsistem independen satu sama lain dan semuanya dirancang dengan kepemilikan inti tunggal: sesi, cache rencana, dan handle penyimpanan tidak dibagikan antarm thread; antar inti hanya meneruskan pesan melalui `hio_mesh`.

## Pencarian teks lengkap

`TsVector` menyimpan token, posisi, dan bobot yang diurutkan menurut urutan kamus; `TsQuery` mendukung `&`, `|`, `!`, dan frasa posisi `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Konfigurasi bahasa Inggris membuang kata henti, tetapi penghitungan posisi tetap berlanjut, sehingga jarak frasa yang melintasi kata henti konsisten dengan PostgreSQL. Segmentasi kata hanya melakukan konversi ke huruf kecil ASCII; karakter multibyte dipertahankan sesuai byte aslinya.

Indeks terbalik tidak memasukkan seluruh posting list ke dalam satu kunci. Semua baris berbagi awalan `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` memungkinkan mesin non-SQL mengganti awalan logis menjadi `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || u48 shard`: shard terkompresi, nilainya berupa `roaring::RoaringBitmap`, setiap shard memuat paling banyak `2^16` offset dokumen.
- `\x02 || doc_id`: baris padat dari dokumen ke handle; `\x03 || tipe || handle`: dari handle ke nomor dokumen.
- `\x04 || token || \x01 || doc_id`: inkremen `+1` / `-1` yang ditulis secara online.
- `\x06 || doc_id`: `tsvector` lengkap, hanya dibaca saat verifikasi frasa atau pengurutan yang presisi.
- `\x07 || doc_id`: baris statistik BM25, menyandikan panjang dokumen dan frekuensi setiap token, sehingga pengurutan tidak perlu membaca ulang vektor lengkap.

Nomor dokumen dialokasikan oleh urutan `GinDoc` dari `anydb_autoid`; restart, penghapusan, dan kompresi tidak akan mengembalikannya.

Evaluasi boolean terlebih dahulu mengompilasi kueri menjadi program postfix, lalu mengeksekusinya secara iteratif tanpa membuat future yang dibungkus untuk setiap node. `Not` memindai baris dokumen dengan komplemen berbasis aliran, tidak lagi mematerialisasi semua dokumen terlebih dahulu; item negatif pada `And` langsung dikurangkan dari hasil item sebelumnya. Negasi frasa dan negasi berbobot masih memerlukan verifikasi presisi berdasarkan posisi atau bobot, sehingga kandidat lengkap tetap dipertahankan dan dipersempit melalui verifikasi tabel balik. Verifikasi tabel balik membaca vektor dan handle secara berhalaman sesuai `SCAN_PAGE`; kueri lebar tidak akan memuat semua vektor secara bersamaan.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Lingkungan produksi menggunakan `TiKvGinStore` untuk mengikat `GinStore` ke `SqlTxn` saat ini; setiap metode baca-tulis terlebih dahulu memeriksa dan menerapkan `TimeoutBudget` dari pemanggil, dan mengembalikan `Error::Timeout` jika anggaran kedaluwarsa sebelum permintaan batch dikirim. Sisa implementasi `GinStore` dapat digunakan untuk penyematan dan pengujian.

## Keamanan tingkat baris

`RlsPolicy` sesuai dengan satu baris `pg_policy`. `RlsPlanner::compile` mengompilasi satu `RlsRequest` menjadi `using`, `check`, penghalang keamanan, dan kunci cache rencana.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Kombinasi aturan konsisten dengan PostgreSQL: kebijakan `PERMISSIVE` terlebih dahulu dilakukan `OR`, kebijakan `RESTRICTIVE` kemudian dilakukan `AND`, dan kedua kelompok tersebut dihubungkan dengan `AND`. Jika tidak ada kebijakan longgar yang dapat diterapkan, akses ditolak secara default. `role_li` kebijakan yang kosong berarti `PUBLIC`.

`WITH CHECK` mencakup `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE`, dan `COPY FROM`. Jika pernyataan update tidak menulis `WITH CHECK`, ia kembali ke `USING`. Kegagalan verifikasi mengembalikan `Error::RlsViolation` dengan SQLSTATE `42501`; laporan kesalahan menunjukkan kebijakan pertama yang benar-benar berkontribusi pada ekspresi `WITH CHECK`, bukan kebijakan yang hanya berpartisipasi dalam `USING` atau hanya digunakan untuk `SELECT`.

Penghalang `LEAKPROOF` memisahkan predikat kebijakan menjadi dua bagian:

- `barrier.pushdown` hanya berisi ekspresi leakproof, sehingga dapat didorong ke penyimpanan atau indeks dengan aman;
- `barrier.local` berisi ekspresi lainnya, yang harus dievaluasi di atas penghalang.

Kondisi non-leakproof yang disediakan pengguna tidak akan pernah dieksekusi sebelum predikat kebijakan; `1 / (secret - 10)` tidak akan melihat baris yang disembunyikan oleh kebijakan. `AND` dipecah per item; selama ada satu cabang non-leakproof dalam `OR`, seluruh `OR` tetap berada di lokal.


Kunci cache rencana `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` menyertakan peran efektif setelah resolusi konteks keamanan tampilan, serta cakupan mode A yang telah difiksasi ke dalam predikat. Tampilan `SECURITY DEFINER` mencocokkan kebijakan berdasarkan peran pemiliknya, dan secara eksplisit membawa flag `bypass_rls`/`is_owner` milik pemilik melalui `SecurityMode::definer`; oleh karena itu, pemanggil yang memiliki `BYPASSRLS` atau identitas pemilik tabel tidak dapat meningkatkan hak akses fungsi tersebut; `SECURITY INVOKER` menggunakan flag milik pemanggil itu sendiri.

`INSERT ... ON CONFLICT DO UPDATE` dan `MERGE` dalam satu pernyataan dapat melalui beberapa cabang. `RlsPlan::branch_check_li` dan `branch_using_li` menyimpan predikat terpisah untuk setiap tindakan; `enforce_branch` dan `visible_branch` hanya memverifikasi cabang yang benar-benar dieksekusi, sedangkan `enforce` mempertahankan `AND` konservatif dari semua cabang.

`FilterPlan::barrier` menunjukkan apakah predikat kebijakan dan kondisi pengguna masih memerlukan penghalang setelah digabungkan; bahkan jika semua kebijakan bersifat leakproof, flag ini tetap bernilai true selama kondisi pengguna tidak leakproof.

## Notifikasi klaster

`NotifyBuffer` menyimpan sementara `NOTIFY` dalam transaksi:

- batas atas payload 8000 byte, batas atas nama saluran 63 byte;
- dalam transaksi yang sama, `(saluran, payload)` dideduplikasi;
- `SAVEPOINT` mencatat kedalaman, `RELEASE` menggabungkan notifikasi lapisan dalam ke lapisan induk, sedangkan `ROLLBACK TO` hanya membuang notifikasi lapisan dalam;
- Hanya saat pemanggil `COMMIT`, `commit_buffer` akan menulis notifikasi liveness ke `MutationOverlay` transaksi yang sama.

Kunci untuk `SYS_NOTIFY_LOG` adalah:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Semua pemindaian dan GC dimulai dari prefix `(org_id, database_id)` dan tidak terlihat antar-organisasi. Wadah waktu dipartisi setiap 60 detik berdasarkan milidetik fisik TSO; GC hanya menghapus wadah penuh dan tidak menyentuh wadah saat ini.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Saat konstruksi, `NotifyHub` menerima `now_tso` awal, mulai berlangganan dari timestamp tersebut, dan tidak memutar ulang riwayat sebelumnya. `poll` memindai ulang dari watermark tersebut setiap kali dan melakukan deduplikasi berdasarkan kunci persisten: kunci diurutkan menurut `start_ts`, tetapi transaksi terlihat dalam urutan komitmennya; jika urutan kunci digunakan sebagai watermark, transaksi panjang yang terkomit belakangan akan dilewati secara permanen. Himpunan deduplikasi adalah harga dari kebenaran ini; `advance_since_ts` memajukan watermark ke batas komit aman GC dan membersihkan semua kunci di bawah batas tersebut, sehingga ukuran himpunan tetap terbatas pada langganan jangka panjang.

`poll` menempatkan frame `'A'` ke antrean sesi tujuan, lalu membangunkan Worker Core yang sesuai melalui `CoreWakeGate` pada `WakeMatrix`; core yang sedang berjalan tidak menghasilkan sistem call, hanya tepi tidur yang benar-benar membangunkan. `drain_core_frame_li` menyerahkan semua frame yang menunggu dari satu core ke Infra Core, yang mengirimnya melalui mesh; pada akhirnya `SessionNotifyQueue` dimiliki oleh Worker Core itu sendiri dan dirilis dengan memanggil `ready_for_query`.

Frame untuk setiap sesi hanya dikirim pada batas `ReadyForQuery('I')`. Batas `T` atau `E` tetap di-cache, sehingga notifikasi tidak akan menyisip di tengah `DataRow` multi-baris.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Batasan Penggunaan

- Satu indeks, satu himpunan langganan channel dimiliki oleh satu core; penulis tidak berbagi memori, pengiriman lintas core dilakukan melalui `hio_mesh`.
- Posisi dokumen menggunakan `u16`, satu dokumen dapat merepresentasikan 16383 posisi token.
- Tokenisasi hanya melipat besar-kecil ASCII; tokenizer tidak melakukan stemming, konfigurasi `english` hanya menyaring kata henti.
- Operan frasa posisi harus berupa token atau rantai frasa; ekspresi boolean yang terlibat dalam `<->` tidak dapat memberikan interval posisi.
- `NotifyHub` berlangganan berdasarkan watermark level Hub, mengandalkan deduplikasi kunci untuk memastikan transaksi komit belakangan tidak hilang; log persisten itu sendiri bukan antrean urutan komit.
- `drain_core_frame_li` adalah titik serah terima lintas core: frame keluar dari pemetaan Hub dan mencapai Worker yang memiliki sesi tersebut melalui mesh.
- GC beroperasi dalam unit wadah waktu penuh; wadah saat ini tidak akan dibersihkan lebih awal.

## Tes

`engine/fts/tests/` mencakup:

- Interseksi kata frekuensi tinggi lintas sharding dan penggabungan kompresi. Pengujian mengalokasikan nomor dokumen sebelum batas sharding, memverifikasi penggabungan otomatis, pembersihan manual inkremental, dan konsistensi himpunan hasil sebelum dan sesudah penggabungan;
- Frasa `<->` dan jarak `<N>`, tombstone dan rekonstruksi;
- Kombinasi RLS longgar/ketat, penolakan default, `42501` dari `WITH CHECK`, validasi cabang ON CONFLICT/`MERGE`, penghalang `LEAKPROOF`, cakupan Mode A dan kunci cache rencana;
- Deduplikasi notifikasi, rollback `SAVEPOINT`, penulisan log komit/rollback, isolasi organisasi dan database, riwayat startup tidak diputar ulang, transaksi komit belakangan, serah terima frame lintas core, kebangkitan core tidur, batas frame `ReadyForQuery('I')`.
