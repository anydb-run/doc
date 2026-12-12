# anydb_expr

Teras ekspresi skalar tulen pengiraan anydb.

Ekspresi dikompil kepada hirisan rata `ExprIr`; IR yang sama memacu kedua-dua penilaian sebaris tanpa peruntukan dan penilaian mikro-batch berorientasikan lajur berasaskan `fearless_simd`. Fungsi terbina dalam merangkumi skalar lazim PostgreSQL 19, integer lanjutan, dan JSONB.

Tidak bergantung pada penghurai, direktori, atau enjin storan; boleh dijalankan luar talian tanpa sambungan pangkalan data.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ekspresi malar: 2 + 3, ditempatkan terus dalam segmen baca sahaja.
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

// Lipatan malar diselesaikan semasa masa kompilasi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Penilaian sebaris: nilai lajur disediakan oleh konteks penilaian.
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

// Penilaian berorientasikan lajur: IR yang sama menapis mikro-batch dan mengemas kini vektor pilihan.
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

## Ciri

Secara lalai, tiada ciri dialek diaktifkan; hanya teras skalar bebas dialek dan semantik PostgreSQL dikompil.

- `pg`: Semantik PostgreSQL dan penentuan penolakan ke bawah.
- `mariadb`: Aritmetik MariaDB, `ENUM`/`SET`, `YEAR`, penukaran teks vektor, JSON, dan modul `MATCH AGAINST`.
- `oracle`: Fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, tarikh, dan cabang ekspresi nalar.

Setiap crate peringkat atas hanya mengaktifkan dialek yang benar-benar digunakannya untuk penilaian; oleh itu, binaan Valkey dan muka kawalan tidak mengompil ekspresi dialek SQL.

## Antara Muka

- `ExprIr`, `ExprId`, `ExprNode`: Pohon ekspresi rata dengan nod dan argumen disimpan dalam dua hirisan berasingan; menyokong malar `'static const` dan lipatan masa kompilasi.
- `EvalCtx`, `eval_row`: Penilaian sebaris menggunakan rangka tindanan tetap untuk pelaksanaan berulang; aritmetik dan perbandingan tidak membuat peruntukan.
- `eval_batch`, `eval_batch_project`: Penilaian mikro-batch berorientasikan lajur; penapisan dan unjuran aritmetik `int4` menggunakan SIMD, mengemas kini `SelVec`, dan hasil konsisten dengan penilaian sebaris.
- `can_cast`, `type_class`: Matriks penukaran masa kompilasi yang membezakan antara penukaran tersirat, penetapan, dan eksplisit.
- `FuncId`, `FUNC_BY_NAME`: Daftar fungsi terbina dalam dengan cincangan sempurna `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Penentuan semantik penolakan ke bawah TiKV; mengingati subekspresi umum `ExprIr` dengan kerumitan `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Jenis statik lajur dan argumen, kejituan `numeric`, serta peraturan pengisihan teks.

## Fungsi Terbina Dalam

- String: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; carian subrentetan berasaskan `memchr::memmem`.
- Ekspresi nalar: Hanya operator nalar pengguna dan fungsi `regexp_*` menggunakan `regex` dan `fancy-regex`.
- Masa dan UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: Fungsi sepadan untuk `->`, `->>`, `#>`, `#>>`, `@>`, dan `?`, berasaskan `sonic-rs`.
- Matematik dan cincangan: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, dan lain-lain.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroteras ini selaras dengan `VectorFloat32` TiKV.
- Pemeriksaan limpahan dan pembahagian sifar untuk integer lanjutan `i8` hingga `u128` diserahkan kepada `anydb_int`.

## Penolakan ke Bawah TiKV

- `ExactPushable`: Operator yang semantiknya setara sepenuhnya, termasuk logik tiga nilai, `IS NULL`, perbandingan integer dan binari panjang tetap, `vec_l2_norm`, dan `vec_dims`.
- `GuardPushable`: Hanya boleh ditolak ke bawah selepas lapisan pelaksanaan mengesahkan syaratnya. Operator titik apung memerlukan operand dan hasil terhingga; pembahagian integer memerlukan pembahagi bukan sifar dan hasil tidak melimpah; jarak vektor memerlukan penambahan `f32` tidak melimpah; jarak kosinus juga memerlukan vektor bukan sifar; `numeric` memerlukan kejituan tidak melebihi 38.
- `LocalOnly`: Operator yang tidak dapat dipadankan dengan TiKV, seperti penukaran titik apung kepada integer, `numeric` tanpa had atau melebihi 38 bit, ekspresi nalar `~`/`~*`, peraturan pengisihan bukan C, `JSONB`, dan `INET`, serta literal `Int128`/`Uint128`/`Uuid` dan parameter yang belum digantikan yang tidak dapat dilaksanakan oleh pengkompil TiPB.

## Semantik

- Logik tiga nilai: `AND` dan `OR` menggunakan pintasan; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` selaras dengan PostgreSQL.
- Limpahan mengembalikan `22003`, manakala pembahagian sifar mengembalikan `22012`.
- Penapisan batch hanya mengekalkan baris dengan hasil `TRUE`; vektor pilihan sedia ada disilangkan secara bit.
