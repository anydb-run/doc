# anydb_fts

Tiga keupayaan peringkat kedua anydb: carian teks penuh, keselamatan peringkat baris, dan pemberitahuan peristiwa kluster.

Ketiga-tiga subsistem adalah bebas antara satu sama lain dan semuanya direka mengikut pemilikan teras tunggal: sesi, cache pelan, dan pemegang storan tidak dikongsi merentasi bebenang; komunikasi merentasi teras hanya melalui `hio_mesh`.

## Carian teks penuh

`TsVector` menyimpan token, kedudukan, dan pemberat yang disusun mengikut urutan kamus; `TsQuery` menyokong `&`, `|`, `!` dan frasa kedudukan `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

Konfigurasi bahasa Inggeris membuang perkataan hentian, tetapi kiraan kedudukan tetap diteruskan, justeru jarak frasa yang merentasi perkataan hentian selaras dengan PostgreSQL. Pemengasingan perkataan hanya melakukan penukaran kepada huruf kecil ASCII; aksara berbilang bait dikekalkan mengikut bait asal.

Indeks terbalik tidak meletakkan keseluruhan senarai posting ke dalam satu kunci. Semua baris berkongsi awalan `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` membenarkan enjin bukan SQL menukar kepada awalan logik `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || shard u48`: shard termampat, dengan nilai `roaring::RoaringBitmap`; setiap shard menyimpan maksimum `2^16` ofset dokumen.
- `\x02 || doc_id`: baris padat bagi dokumen ke pemegang; `\x03 || jenis || pemegang`: pemegang ke nombor dokumen.
- `\x04 || token || \x01 || doc_id`: penambahan `+1` / `-1` yang ditulis secara dalam talian.
- `\x06 || doc_id`: `tsvector` lengkap, hanya dibaca semasa pengesahan frasa atau susunan yang tepat.
- `\x07 || doc_id`: baris statistik BM25, mengekod panjang dokumen dan kekerapan setiap token, supaya susunan tidak perlu membaca semula vektor lengkap.

Nombor dokumen diperuntukkan oleh jujukan `GinDoc` milik `anydb_autoid`; nombor ini tidak akan dipulangkan semula semasa but semula, pemadaman, atau pemampatan.

Penilaian Boolean terlebih dahulu menyusun atur pertanyaan kepada program posfiks, kemudian melaksanakannya secara berulang tanpa mencipta future yang dibungkus bagi setiap nod. `Not` mengimbas baris dokumen menggunakan pelengkap strim, bukannya mematerialkan semua dokumen terlebih dahulu; bagi `And`, sebutan negatif ditolak terus daripada hasil sebutan sebelumnya. Penafian frasa dan penafian berpemberat masih memerlukan pengesahan tepat mengikut kedudukan atau pemberat, justeru set calon penuh dikekalkan dan dikecilkan melalui pengesahan kembali ke jadual. Pengesahan kembali ke jadual membaca vektor dan pemegang secara halaman mengikut `SCAN_PAGE`; pertanyaan yang luas tidak akan mengekalkan semua vektor dalam memori secara serentak.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Persekitaran pengeluaran menggunakan `TiKvGinStore` untuk mengikat `GinStore` kepada `SqlTxn` semasa; setiap kaedah baca-tulis terlebih dahulu memeriksa dan menggunakan `TimeoutBudget` pihak pemanggil. Jika bajet masa tamat sebelum permintaan berkelompok dihantar, `Error::Timeout` dikembalikan. Baki pelaksanaan `GinStore` boleh digunakan untuk penanaman dan ujian.

## Keselamatan peringkat baris

`RlsPolicy` sepadan dengan satu baris `pg_policy`. `RlsPlanner::compile` menyusun satu `RlsRequest` kepada `using`, `check`, penghadang keselamatan, dan kunci cache pelan.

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

Peraturan penyatuan selaras dengan PostgreSQL: dasar `PERMISSIVE` melaksanakan `OR` terlebih dahulu, dasar `RESTRICTIVE` melaksanakan `AND`, dan kedua-dua kumpulan digabungkan dengan `AND`. Jika tiada dasar longgar yang boleh digunakan, akses ditolak secara lalai. `role_li` dasar yang kosong menandakan `PUBLIC`.

`WITH CHECK` meliputi `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE`, dan `COPY FROM`. Jika pernyataan kemas kini tidak menyatakan `WITH CHECK`, ia kembali kepada `USING`. Kegagalan pengesahan mengembalikan `Error::RlsViolation` dengan SQLSTATE `42501`; laporan ralat menunjukkan dasar pertama yang benar-benar menyumbang kepada ungkapan `WITH CHECK`, bukannya dasar yang hanya terlibat dalam `USING` atau hanya digunakan untuk `SELECT`.

Penghadang `LEAKPROOF` membahagikan predikat dasar kepada dua bahagian:

- `barrier.pushdown` hanya mengandungi ungkapan leakproof dan boleh ditolak ke bawah dengan selamat ke storan atau indeks;
- `barrier.local` mengandungi baki ungkapan dan mesti dinilai di atas penghadang.

Syarat bukan leakproof yang disediakan pengguna tidak akan pernah dilaksanakan sebelum predikat dasar; `1 / (secret - 10)` tidak dapat melihat baris yang disembunyikan oleh dasar. `AND` dipecahkan sebutan demi sebutan; selagi terdapat satu cabang bukan leakproof dalam `OR`, keseluruhan `OR` dikekalkan secara tempatan.


Kunci cache pelan `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` mengandungi peranan sah yang telah diselesaikan daripada konteks keselamatan paparan, serta skop mod A yang telah ditetapkan ke dalam predikat. Paparan `SECURITY DEFINER` memadankan dasar mengikut peranan pemiliknya dan secara eksplisit membawa tanda `bypass_rls`/`is_owner` pemilik melalui `SecurityMode::definer`; oleh itu, pemanggil yang mempunyai `BYPASSRLS` atau identiti pemilik jadual tidak dapat meningkatkan keistimewaan fungsi tersebut. `SECURITY INVOKER` pula menggunakan tanda pemanggil itu sendiri.

Satu pernyataan `INSERT ... ON CONFLICT DO UPDATE` atau `MERGE` mungkin melalui beberapa cabang. `RlsPlan::branch_check_li` dan `branch_using_li` menyimpan predikat yang berasingan bagi setiap tindakan; `enforce_branch` dan `visible_branch` hanya mengesahkan cabang yang benar-benar dilaksanakan, manakala `enforce` mengekalkan `AND` konservatif bagi semua cabang.

`FilterPlan::barrier` menunjukkan sama ada predikat dasar dan syarat pengguna yang digabungkan masih memerlukan penghadang; walaupun semua predikat dasar adalah leakproof, penanda ini tetap benar selagi syarat pengguna tidak leakproof.

## Pemberitahuan kluster

`NotifyBuffer` menyimpan sementara `NOTIFY` dalam transaksi:

- had muatan ialah 8000 bait, dan had nama saluran ialah 63 bait;
- `(saluran, muatan)` yang sama dalam transaksi yang sama disingkirkan penduaannya;
- `SAVEPOINT` merekodkan kedalaman; `RELEASE` menggabungkan pemberitahuan lapisan dalam ke lapisan induk, manakala `ROLLBACK TO` hanya membuang pemberitahuan lapisan dalam;
- `commit_buffer` hanya menulis pemberitahuan kewujudan ke dalam `MutationOverlay` bagi transaksi yang sama apabila pemanggil menjalankan `COMMIT`.

Kunci bagi `SYS_NOTIFY_LOG` ialah:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Semua imbasan dan GC bermula daripada awalan `(org_id, database_id)` dan tidak kelihatan merentasi organisasi. Tong masa dibahagikan setiap 60 saat mengikut milisaat fizikal TSO; GC hanya memadamkan tong penuh dan tidak menyentuh tong semasa.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` menerima `now_tso` permulaan semasa pembinaan dan mula melanggan daripada cap masa itu tanpa memainkan semula sejarah yang lebih awal. Setiap kali `poll` dijalankan, ia mengimbas semula daripada paras air tersebut dan menyahduplikasi mengikut kunci berterusan: kunci disusun mengikut `start_ts`, tetapi transaksi kelihatan mengikut urutan komit; jika urutan kunci digunakan sebagai paras air, transaksi panjang yang lewat dikomit akan dilangkau secara kekal. Set penyahduplikasian ialah kos bagi ketepatan ini; `advance_since_ts` memajukan paras air ke sempadan komit selamat GC dan membersihkan semua kunci di bawah sempadan itu, supaya saiz set kekal terhad di bawah langganan jangka panjang.

`poll` meletakkan bingkai `'A'` ke dalam barisan sesi sasaran, kemudian membangunkan Worker Core yang sepadan melalui `CoreWakeGate` dalam `WakeMatrix`; teras yang sedang berjalan tidak menghasilkan panggilan sistem, hanya tepi tidur yang benar-benar membangunkan. `drain_core_frame_li` menyerahkan semua bingkai sedia hantar bagi satu teras kepada Infra Core, yang menghantarnya melalui mesh; akhirnya `SessionNotifyQueue` dipegang oleh Worker Core sendiri dan dilepaskan dengan memanggil `ready_for_query`.

Bingkai setiap sesi hanya dihantar pada sempadan `ReadyForQuery('I')`. Sempadan `T` atau `E` terus menyimpan dalam cache, jadi pemberitahuan tidak akan diselitkan di tengah-tengah berbilang baris `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Kekangan penggunaan

- Satu indeks dan satu set langganan saluran dimiliki oleh satu teras; penulis tidak berkongsi memori, dan penghantaran merentasi teras dibuat melalui `hio_mesh`.
- Kedudukan dokumen menggunakan `u16`, satu dokumen boleh mewakili 16383 kedudukan token.
- Pemecahan token hanya melipat huruf besar-kecil ASCII; pemecah token tidak melakukan pengekstrakan akar kata, konfigurasi `english` hanya menapis perkataan henti.
- Operan frasa kedudukan mestilah token atau rantaian frasa; subekspresi Boolean yang menyertai `<->` tidak dapat memberikan julat kedudukan.
- `NotifyHub` melanggan mengikut paras air peringkat Hub dan bergantung pada penyahduplikasian kunci untuk memastikan transaksi yang lewat dikomit tidak hilang; log berterusan itu sendiri bukanlah barisan urutan komit.
- `drain_core_frame_li` ialah titik penyerahan merentasi teras: bingkai meninggalkan pemetaan Hub dan tiba melalui mesh di Worker yang memiliki sesi tersebut.
- GC beroperasi dalam unit tong masa penuh; tong semasa tidak akan dibersihkan lebih awal.

## Ujian

`engine/fts/tests/` meliputi:

- Persilangan perkataan berfrekuensi tinggi merentasi serpihan dan penggabungan termampat. Ujian mula memperuntukkan nombor dokumen sebelum sempadan serpihan, mengesahkan penggabungan automatik, pengosongan delta secara manual serta ketekalan set padanan sebelum dan selepas penggabungan;
- Frasa `<->` dan jarak `<N>`, batu nisan dan pembinaan semula;
- Gabungan RLS longgar/ketat, penolakan lalai, `42501` bagi `WITH CHECK`, pengesahan cabang ON CONFLICT/`MERGE`, penghalang `LEAKPROOF`, skop mod A dan kunci cache pelan;
- Penyahduplikasian pemberitahuan, pembalikan `SAVEPOINT`, penulisan log bagi komit/pembalikan, pengasingan organisasi dan pangkalan data, tiada main semula sejarah permulaan, transaksi yang lewat dikomit, penyerahan bingkai merentasi teras, kebangkitan teras tidur, sempadan bingkai `ReadyForQuery('I')`.
