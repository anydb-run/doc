# anydb_expr

Kernel ekspresi skalar komputasi murni dari anydb.

Ekspresi dikompilasi menjadi irisan datar `ExprIr`; IR yang sama secara bersamaan menggerakkan evaluasi satu baris tanpa alokasi dan evaluasi mikro-batch berbasis kolom dengan `fearless_simd`. Fungsi bawaan mencakup skalar umum PostgreSQL 19, tipe integer ekstensi, serta JSONB.

Tidak bergantung pada parser, direktori, atau mesin penyimpanan, sehingga dapat dijalankan secara luring tanpa koneksi basis data.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ekspresi konstanta: 2 + 3, langsung ditempatkan di segmen hanya-baca.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// Lipatan konstanta diselesaikan pada saat kompilasi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluasi satu baris: nilai kolom disediakan oleh konteks evaluasi.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Evaluasi berbasis kolom: IR yang sama memfilter mikro-batch dan memperbarui vektor seleksi.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Contoh lengkap tersedia di `examples/expr.rs`.

## Fitur

Secara default, tidak ada fitur dialek yang diaktifkan; hanya kernel skalar yang tidak bergantung pada dialek dan semantik PostgreSQL yang dikompilasi.

- `pg`: Semantik PostgreSQL dan penentuan pushdown.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konversi teks vektor, JSON, dan modul `MATCH AGAINST`.
- `oracle`: Fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, tanggal, serta percabangan ekspresi reguler.

Setiap crate tingkat atas hanya mengaktifkan dialek yang benar-benar dievaluasi olehnya; oleh karena itu, Valkey dan build antarmuka kontrol tidak akan mengompilasi ekspresi dialek SQL.

## Antarmuka

- `ExprIr`, `ExprId`, `ExprNode`: Pohon ekspresi datar, dengan node dan parameter disimpan terpisah dalam dua irisan; mendukung konstanta `'static const` dan lipatan pada saat kompilasi.
- `EvalCtx`, `eval_row`: Evaluasi satu baris, menggunakan bingkai tumpukan tetap untuk eksekusi iteratif; operasi aritmetika dan perbandingan tidak melakukan alokasi.
- `eval_batch`, `eval_batch_project`: Evaluasi mikro-batch berbasis kolom; pemfilteran dan proyeksi aritmetika `int4` menggunakan SIMD, memperbarui `SelVec`, dengan hasil yang konsisten dengan evaluasi satu baris.
- `can_cast`, `type_class`: Matriks konversi pada saat kompilasi, yang membedakan antara konversi implisit, penugasan, dan eksplisit.
- `FuncId`, `FUNC_BY_NAME`: Registrasi fungsi bawaan dengan hash sempurna `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Penentuan semantik pushdown TiKV, dengan memoisasi subekspresi umum dari `ExprIr`; kompleksitasnya `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Tipe statis kolom dan parameter, presisi `numeric`, serta aturan pengurutan teks.

## Fungsi bawaan

- String: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pencarian substring berbasis `memchr::memmem`.
- Ekspresi reguler: Hanya operator reguler pengguna dan fungsi `regexp_*` yang menggunakan `regex` dan `fancy-regex`.
- Waktu dan UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: Fungsi yang sesuai dengan `->`, `->>`, `#>`, `#>>`, `@>`, dan `?`, berbasis `sonic-rs`.
- Matematika dan hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, dan lain-lain.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernelnya konsisten dengan `VectorFloat32` TiKV.
- Pemeriksaan overflow dan pembagian dengan nol untuk integer ekstensi `i8` hingga `u128` didelegasikan ke `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: Operator yang semantiknya sepenuhnya ekuivalen, termasuk logika tiga nilai, `IS NULL`, perbandingan integer dan biner panjang tetap, `vec_l2_norm`, serta `vec_dims`.
- `GuardPushable`: Hanya dapat didorong ke bawah setelah lapisan eksekusi membuktikan syaratnya. Operator floating-point mengharuskan operand dan hasilnya terbatas; pembagian integer mengharuskan pembagi tidak nol dan hasil bagi tidak overflow; jarak vektor mengharuskan akumulasi `f32` tidak overflow; jarak kosinus juga mengharuskan vektor tidak nol; `numeric` mengharuskan presisi tidak melebihi 38.
- `LocalOnly`: Operator yang tidak dapat dipertahankan konsistensinya dengan TiKV, seperti konversi floating-point ke integer, `numeric` tak terbatas atau lebih dari 38 bit, ekspresi reguler `~`/`~*`, aturan pengurutan non-C, `JSONB`, dan `INET`; juga literal `Int128`/`Uint128`/`Uuid` serta parameter yang belum diganti yang tidak dapat diimplementasikan oleh compiler TiPB.

## Semantik

- Logika tiga nilai: `AND` dan `OR` bersifat short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF`, dan konsistensinya dengan PostgreSQL.
- Overflow mengembalikan `22003`, pembagian dengan nol mengembalikan `22012`.
- Filtering batch hanya mempertahankan baris dengan hasil `TRUE`; vektor seleksi yang sudah ada diinterseksi secara bitwise.
