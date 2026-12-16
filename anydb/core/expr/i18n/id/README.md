# anydb_expr

Kernel ekspresi skalar komputasi murni dari anydb.

Ekspresi dikompilasi menjadi irisan datar `ExprIr`; IR yang sama menggerakkan evaluasi satu baris tanpa alokasi maupun evaluasi mikro-batch kolom berbasis `fearless_simd`. Fungsi bawaan mencakup skalar umum PostgreSQL 19, bilangan bulat yang diperluas, dan JSONB.

Kode ini tidak bergantung pada parser, katalog, atau mesin penyimpanan, dan dapat dijalankan secara luring tanpa koneksi basis data.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ekspresi konstan: 2 + 3, tersimpan langsung di segmen baca-saja.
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

// Lipatan konstan diselesaikan saat kompilasi.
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

// Evaluasi kolom: IR yang sama menyaring mikro-batch dan memperbarui vektor seleksi.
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

Secara default, tidak ada fitur dialek yang diaktifkan; hanya kernel skalar agnostik-dialek dan semantik PostgreSQL yang dikompilasi.

- `pg`: Semantik PostgreSQL dan penentuan pushdown.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konversi teks vektor, JSON, dan modul `MATCH AGAINST`.
- `oracle`: Fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, serta cabang tanggal dan ekspresi reguler.

Setiap crate upstream hanya mengaktifkan dialek yang benar-benar dievaluasi; oleh karena itu, build Valkey dan control-plane tidak mengompilasi ekspresi dialek SQL.

## Antarmuka

- `ExprIr`, `ExprId`, `ExprNode`: pohon ekspresi datar di mana node dan argumen disimpan dalam dua slice terpisah, mendukung konstanta `'static const` dan folding pada saat kompilasi.
- `EvalCtx`, `eval_row`: evaluasi satu baris yang dieksekusi secara iteratif pada frame stack tetap; operasi aritmatika dan perbandingan tidak melakukan alokasi.
- `eval_batch`, `eval_batch_project`: evaluasi mikro-batch berbasis kolom; pemfilteran dan proyeksi aritmatika `int4` menggunakan SIMD, memperbarui `SelVec`, dan menghasilkan keluaran yang konsisten dengan evaluasi satu baris.
- `can_cast`, `type_class`: matriks cast pada saat kompilasi yang membedakan cast implisit, assignment, dan eksplisit.
- `FuncId`, `FUNC_BY_NAME`: registri fungsi bawaan yang menggunakan hashing sempurna `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: penentuan semantik pushdown TiKV, yang di-memoize berdasarkan subekspresi umum dalam `ExprIr` dengan kompleksitas `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipe statis, presisi `numeric`, dan kolasi teks untuk kolom dan parameter.

## Fungsi bawaan

- String: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pencarian substring didukung oleh `memchr::memmem`.
- Ekspresi reguler: hanya operator regex yang didefinisikan pengguna dan fungsi `regexp_*` yang menggunakan `regex` dan `fancy-regex`.
- Waktu dan UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: fungsi yang sesuai dengan `->`, `->>`, `#>`, `#>>`, `@>`, dan `?`, didukung oleh `sonic-rs`.
- Matematika dan hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, dan lainnya.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-kernelnya konsisten dengan `VectorFloat32` milik TiKV.
- Pemeriksaan overflow dan pembagian dengan nol untuk integer yang diperluas (`i8` hingga `u128`) didelegasikan ke `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operator yang semantiknya sepenuhnya setara dengan TiKV, termasuk logika tiga nilai, `IS NULL`, perbandingan integer dan biner berpanjang tetap, `vec_l2_norm`, dan `vec_dims`.
- `GuardPushable`: dapat didorong hanya setelah lapisan eksekusi membuktikan kondisi yang diperlukan. Operator bilangan titik mengambang memerlukan operand dan hasil yang terbatas; pembagian bilangan bulat memerlukan pembagi yang bukan nol dan hasil bagi yang tidak meluap; operator jarak vektor memerlukan akumulasi `f32` tidak meluap; jarak kosinus secara tambahan memerlukan vektor yang bukan nol; `numeric` memerlukan presisi yang tidak melebihi 38 digit.
- `LocalOnly`: operator yang tidak dapat dijaga konsistensinya dengan TiKV, seperti konversi float-ke-bilangan-bulat, nilai `numeric` yang tidak terbatas atau >38 digit, regex `~`/`~*`, kolasi non-C, `JSONB`, dan `INET`, serta literal `Int128`/`Uint128`/`Uuid` dan parameter yang belum diganti yang tidak dapat dikeluarkan oleh kompilator TiPB.

## Semantik

- Logika tiga nilai: `AND` dan `OR` melakukan pintasan; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, dan `NULLIF` mengikuti semantik PostgreSQL.
- Luapan mengembalikan `22003`; pembagian dengan nol mengembalikan `22012`.
- Penyaringan batch hanya mempertahankan baris yang hasilnya `TRUE`; vektor seleksi yang ada diinterseksi secara bitwise.
