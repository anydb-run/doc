# anydb_partition

Lapisan partisi deklaratif anydb.

`RANGE`, `LIST`, `HASH`, dan subpartisi berlapis berbagi satu direktori partisi. Setiap partisi memiliki `phys_table_id` tersendiri; `DROP PARTITION` hanya perlu menghancurkan satu interval fisik, sehingga durasinya tidak bergantung pada jumlah baris historis.

Pemangkasan partisi tidak bergantung pada `TypePartitionTableScan` yang belum diimplementasikan TiKV: perencana terlebih dahulu memangkas berdasarkan predikat, lalu memperluas partisi yang cocok menjadi `Append` dengan konkurensi terbatas. Perutean rentang adalah pencarian biner pada batas yang berurutan, perutean daftar adalah satu pencarian tupel yang dinormalisasi, dan perutean hash adalah satu pencarian modulo.

`UPDATE` lintas partisi melarang commit satu tahap ketika tabel fisik sumber dan target berbeda, dan secara seragam melalui satu transaksi Percolator. Pembaruan materialized view dan pemeliharaan inkremental CDC dibahas di `anydb_ddl`.

## Penggunaan

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Hanya satu pemindaian yang dikirim saat satu partisi cocok; bahkan saat puluhan ribu partisi cocok, jendela tetap tidak melebihi anggaran.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Antarmuka

### Direktori partisi

- `SchemeCfg`, `PartitionScheme::new`: mendeklarasikan kunci partisi, strategi, dan identitas tabel akar; saat konstruksi, memvalidasi lebar batas, tipe, dan tumpang tindih.
- `PartitionMeta`: nama partisi, nomor tabel logis, nomor tabel fisik, penimpaan `TierPolicy` opsional, dan status siklus hidup.
- `PartitionDirectory::route`: merutekan ke partisi daun berdasarkan kunci partisi di setiap lapisan, untuk digunakan oleh `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: memangkas berdasarkan `PartPred` dan mengembalikan daftar daun yang diurutkan menurut rentang; partisi `Detached` secara otomatis dikecualikan.
- `PartitionDirectory::attach`, `create_default`: sebelum menambahkan partisi baru, memindai baris yang ada di partisi `DEFAULT` dan menolak jika baris tersebut cocok dengan batas baru atau partisi yang ditentukan secara eksplisit.
- `PartitionDirectory::set_tier_policy`: menimpa kebijakan tingkat tabel berdasarkan partisi; partisi `Hash` menolak penstrataan otomatis berbasis rentang.
- `begin_detach`, `poll_detach`, `drop_partition`: pelepasan dua tahap; pertama-tama menolak penulisan baru dan menunggu transaksi lama di partisi tersebut serta di setiap tabel fisik daun di bawahnya selesai, lalu menghancurkan tabel-tabel fisik tersebut. Jika gagal, dapat dipanggil ulang.
- `PartitionDirectory::publication_identity`: ketika `publish_via_partition_root` bernilai true, nomor tabel logis diambil dari tabel akar, sedangkan nomor tabel fisik selalu menunjuk ke partisi daun.

### Fanout dan penghentian awal terurut

- `FanoutBudget`: membungkus jendela adaptif dari `kv/flow`, dengan `max_in_flight` menentukan batas atas konkurensi per jendela.
- `AppendPlan::execute`: mengirimkan pemindaian per jendela; host mengeksekusinya secara konkuren dalam jendela tersebut. Jumlah jendela meningkat secara linear seiring jumlah partisi, sementara jumlah pemindaian yang sedang berjalan tetap terbatas.
- `AppendPlan::execute_stream`: setelah setiap halaman selesai, langsung menyerahkannya ke pemanggil untuk dikonsumsi tanpa menyimpan baris partisi historis. Jika callback mengembalikan `ControlFlow::Break`, eksekusi segera dihentikan tanpa memindai partisi berikutnya, dan anggaran pernyataan diperiksa di awal setiap jendela.
- `OrderedAppendPlan`: ketika `ORDER BY` dimulai dengan kunci partisi rentang lengkap dan tidak ada predikat filter sisa, pemindaian dilakukan sesuai urutan partisi dan dihentikan lebih awal. Partisi default, strategi non-rentang, atau pengurutan yang tidak selaras secara otomatis beralih ke `Append` biasa. Halaman pendek yang tidak habis digunakan dianggap sebagai pelanggaran oleh host.

### Pemindahan baris lintas partisi

- `MovePlan`: jalur sumber/target, kunci partisi dua lapisan, baris lama dan baru beserta entri indeksnya, serta batasan unik yang perlu diverifikasi ulang.
- `move_row`: mengunci baris lama dan memvalidasi nilainya agar sesuai dengan baris lama dalam rencana, menghapus baris lama dan indeksnya, memvalidasi batas target serta batasan unik, lalu menyisipkan baris baru dan indeksnya. Berdasarkan urutan PostgreSQL, memicu `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT`, dan `RETURNING`; peristiwa `BEFORE UPDATE` juga membawa nilai OLD dan NEW. Jika nilai yang terkunci tidak cocok, mengembalikan `40001` untuk menghindari pemindahan baris yang telah dimodifikasi secara konkuren.
- Ketika tabel fisik sumber dan target berbeda, `MoveTxnReq::forbid_one_pc` selalu bernilai true; backend tetap mengembalikan kesalahan saat commit satu tahap.
- `MoveHost`: host `!Send` yang mengunci, membaca, dan menulis baris serta indeks dalam transaksi, melakukan deteksi keunikan, dan memicu trigger.
