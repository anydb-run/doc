# anydb_partition

Lapisan pembahagian deklaratif anydb.

`RANGE`, `LIST`, `HASH` dan subpembahagian berbilang lapisan berkongsi satu direktori pembahagian. Setiap pembahagian mempunyai `phys_table_id` tersendiri; `DROP PARTITION` hanya perlu memusnahkan satu julah fizikal, masa yang diambil tidak bergantung pada sejarah bilangan baris.

Pemangkiran pembahagian tidak bergantung pada `TypePartitionTableScan` yang belum dilaksanakan dalam TiKV: perancang dahulu memangkir mengikut predikat, kemudian mengembang pembahagian yang sepadan menjadi `Append` serentak bersempadan. Rute julah adalah carian binari pada sempadan berterusan, rute senarai adalah carian tupel ternormalisasi sekali, rute hash adalah carian modulo sekali.

`UPDATE` merentas pembahagian melarang komitmen fasa tunggal apabila jadual fizikal sumber dan destinasi berbeza; semua melalui satu transaksi Percolator. Penyegaran paparan berbahan dan penyelenggaraan inkremental CDC terdapat dalam `anydb_ddl`.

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
  // Apabila satu pembahagian sepadan, hanya satu pemindaan dihantar; apabila berpuluh ribu pembahagian sepadan, tetingkap tetap tidak melebihi bajet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Antara Muka

### Direktori Pembahagian

- `SchemeCfg`, `PartitionScheme::new`: mengisytiharkan kunci pembahagian, polisi dan identiti jadual akar; semasa pembinaan, sahkan lebar sempadan, jenis dan pertindihan.
- `PartitionMeta`: nama pembahagian, nombor jadual logik, nombor jadual fizikal, penggantian `TierPolicy` pilihan dan keadaan kitaran hayat.
- `PartitionDirectory::route`: merute ke pembahagian daun mengikut kunci pembahagian setiap lapisan, untuk digunakan oleh `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: memangkir mengikut `PartPred`, mengembalikan senarai daun yang disusun mengikut tertib julah; pembahagian `Detached` dikecualikan secara automatik.
- `PartitionDirectory::attach`, `create_default`: sebelum menambah pembahagian baharu, pindai baris sedia ada dalam pembahagian `DEFAULT`; tolak sekiranya terkena sempadan baharu atau pembahagian eksplisit.
- `PartitionDirectory::set_tier_policy`: menggantikan polisi aras jadual mengikut pembahagian; pembahagian `Hash` menolak penstrat automatik berasaskan julah.
- `begin_detach`, `poll_detach`, `drop_partition`: pelepasan dua fasa; dahulu tolak penulisan baharu dan tunggu transaksi lama bagi setiap jadual fizikal daun di bawah subpokok pembahagian berkenaan terkuras, kemudian musnahkan jadual fizikal tersebut; boleh dipanggil berulang kali jika gagal.
- `PartitionDirectory::publication_identity`: apabila `publish_via_partition_root` benar, nombor jadual logik mengambil jadual akar, nombor jadual fizikal sentiasa merujuk ke pembahagian daun.

### Pencabangan dan Hentian Awal Teratur

- `FanoutBudget`: membungkus tetingkap adaptif `kv/flow`, `max_in_flight` menentukan had serentak bagi satu tetingkap.
- `AppendPlan::execute`: hantar pemindaan mengikut tetingkap, hos melaksanakan secara serentak dalam tetingkap, bilangan tetingkap meningkat secara linear mengikut bilangan pembahagian, manakala bilangan pemindaan dalam laluan kekal bersempadan.
- `AppendPlan::execute_stream`: setiap kali satu halaman siap, ia diserahkan kepada pihak pemanggil untuk digunakan, baris pembahagian sejarah tidak dikekalkan; apabila callback mengembalikan `ControlFlow::Break`, berhenti serta-merta, tidak lagi pindai pembahagian seterusnya, dan semak bajet ayat pada permulaan setiap pusingan tetingkap.
- `OrderedAppendPlan`: apabila `ORDER BY` bermula dengan kunci pembahagian julah lengkap dan tiada predikat penapisan sisa, pindai mengikut tertib pembahagian dan berhenti awal; pembahagian lalai, polisi bukan julah, atau penyusunan tidak selari secara automatik kembali kepada `Append` biasa. Halaman pendek yang tidak terkuras dianggap sebagai pelanggaran kontrak hos.

### Pemindahan Baris Merentas Pembahagian

- `MovePlan`: laluan sumber/destinasi, dua lapisan kunci pembahagian, baris lama dan baris baharu beserta entri indeksnya, kekangan unik yang perlu disemak semula.
- `move_row`: kunci baris lama dan sahkan nilainya sepadan dengan baris lama dalam rancangan, padam baris lama dan indeksnya, sahkan sempadan destinasi dan kekangan unik, sisip baris baharu dan indeksnya, picu `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` dan `RETURNING` mengikut tertib PostgreSQL; acara `BEFORE UPDATE` membawa nilai OLD dan NEW serentak. Apabila nilai kunci tidak sepadan, kembalikan `40001`, bagi mengelak memindahkan baris yang telah diubah suai secara serentak.
- Apabila jadual fizikal sumber dan destinasi berbeza, `MoveTxnReq::forbid_one_pc` sentiasa benar; jika pelayan belakang masih mengembalikan komitmen fasa tunggal, ralat akan dilaporkan.
- `MoveHost`: peranan hos `!Send` bagi penguncian dalam transaksi, baca/tulis baris dan indeks, pengesanan keunikan, dan pemicu.
