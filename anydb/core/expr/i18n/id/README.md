# anydb_expr

Kernel ekspresi skalar komputasi murni dari anydb.

Ekspresi dikompilasi menjadi slice datar dari `ExprIr`; representasi menengah yang sama menggerakkan evaluasi baris tunggal tanpa alokasi dan evaluasi micro-batch kolom berbasis `fearless_simd`. Fungsi bawaan mencakup skalar PostgreSQL 19 yang umum, integer diperluas, dan JSONB.

Komponen ini tidak bergantung pada parser, katalog, atau mesin penyimpanan, dan dapat berjalan offline tanpa koneksi database.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ekspresi konstan: 2 + 3, langsung berada di segmen baca-saja.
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

// Lipatan konstan dilakukan saat kompilasi.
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

// Evaluasi kolom: representasi menengah yang sama memfilter micro-batch dan memperbarui vektor seleksi.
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

Lihat `examples/expr.rs` untuk contoh lengkap.

## Fitur

Tidak ada fitur dialek yang diaktifkan secara default; hanya kernel skalar bebas dialek dan semantik PostgreSQL yang dikompilasi.

- `pg`: semantik PostgreSQL dan penentuan pushdown.
- `mariadb`: aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konversi teks vektor, JSON, dan modul `MATCH AGAINST`.
- `oracle`: fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, serta cabang tanggal dan ekspresi reguler.

Setiap crate hulu hanya mengaktifkan dialek yang benar-benar dievaluasi; sehingga build Valkey dan control plane tidak akan mengompilasi ekspresi dialek SQL.

## Antarmuka

- `ExprIr`, `ExprId`, `ExprNode`: sebuah pohon ekspresi datar, di mana node dan parameter disimpan dalam dua slice terpisah, mendukung konstanta `'static const` dan lipatan saat kompilasi.
- `EvalCtx`, `eval_row`: evaluasi baris tunggal yang dieksekusi secara iteratif pada frame stack tetap; operasi aritmetika dan perbandingan tidak mengalokasikan memori.
- `eval_batch`, `eval_batch_project`: evaluasi micro-batch kolom; penfilteran dan proyeksi aritmetika `int4` menggunakan SIMD, memperbarui `SelVec`, dan menghasilkan nilai yang konsisten dengan evaluasi baris tunggal.
- `can_cast`, `type_class`: matriks konversi saat kompilasi untuk membedakan konversi implisit, konversi penugasan, dan konversi eksplisit.
- `FuncId`, `FUNC_BY_NAME`: registry fungsi bawaan yang menggunakan hash sempurna `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: penentu semantik pushdown TiKV, dengan memoisasi untuk sub-ekspresi umum di dalam `ExprIr`, kompleksitas `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipe statis kolom dan parameter, presisi `numeric`, serta aturan kolasi teks.

## Fungsi bawaan

- String: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pencarian substrat didukung oleh `memchr::memmem`.
- Ekspresi reguler: hanya operator regex yang ditentukan pengguna dan fungsi `regexp_*` yang menggunakan `regex` dan `fancy-regex`.
- Waktu dan UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: fungsi yang berkorespondensi dengan `->`, `->>`, `#>`, `#>>`, `@>`, dan `?`, didukung oleh `sonic-rs`.
- Matematika dan hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, dan lain-lain.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernel konsisten dengan `VectorFloat32` TiKV.
- Pemeriksaan overflow dan pembagian dengan nol untuk integer diperluas (`i8` hingga `u128`) didelegasikan ke `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operator yang semantiknya sepenuhnya setara dengan TiKV, termasuk logika tiga nilai, `IS NULL`, perbandingan integer dan biner berpanjang tetap, `vec_l2_norm`, serta `vec_dims`.
- `GuardPushable`: hanya dapat didorong ke bawah setelah lapisan eksekusi membuktikan bahwa syarat yang diperlukan terpenuhi. Operator floating-point mengharuskan operand dan hasilnya bernilai terbatas; pembagian integer mengharuskan pembagi tidak nol dan hasil bagi tidak overflow; operator jarak vektor mengharuskan akumulasi `f32` tidak overflow; jarak kosinus juga mengharuskan vektor tidak nol; `numeric` mengharuskan presisinya tidak melebihi 38 digit.
- `LocalOnly`: operator yang semantiknya tidak dapat diselaraskan dengan TiKV, seperti konversi floating-point ke integer, nilai `numeric` tanpa batas atau melebihi 38 digit, ekspresi reguler `~`/`~*`, aturan pengurutan non-C, `JSONB` dan `INET`, serta literal `Int128`/`Uint128`/`Uuid` dan parameter yang belum diganti yang tidak dapat dihasilkan oleh kompiler TiPB.

## Semantik

- Logika tiga nilai: `AND` dan `OR` mendukung evaluasi pintas; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, dan `NULLIF` mengikuti semantik PostgreSQL.
- Overflow mengembalikan `22003`; pembagian dengan nol mengembalikan `22012`.
- Filter massal hanya mempertahankan baris yang hasilnya `TRUE`; vektor seleksi yang sudah ada akan dioperasikan dengan AND bitwise.
