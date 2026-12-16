# anydb_expr

Kernel ungkapan skalar pengiraan tulen bagi anydb.

Ungkapan dikompilasi kepada hirisan rata `ExprIr`; IR yang sama memacu kedua-dua penilaian sebaris tanpa alokasi memori dan penilaian mikro kelompok berkolom berasaskan `fearless_simd`. Fungsi terbina dalam merangkumi skalar PostgreSQL 19 yang lazim, integer lanjutan, dan JSONB.

Ia tidak bergantung pada penghurai, katalog, atau enjin storan, dan boleh dijalankan secara luar talian tanpa sambungan pangkalan data.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ungkapan malar: 2 + 3, terletak terus dalam segmen baca sahaja.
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

// Penilaian sebaris: nilai lajur dibekalkan oleh konteks penilaian.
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

// Penilaian berkolom: IR yang sama menapis mikro kelompok dan mengemas kini vektor pemilihan.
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

## Ciri-ciri

Secara lalai, tiada ciri dialek diaktifkan; hanya kernel skalar bebas dialek dan semantik PostgreSQL yang dikompilasi.

- `pg`: Semantik PostgreSQL dan penentuan tolakan ke bawah.
- `mariadb`: Aritmetik MariaDB, `ENUM`/`SET`, `YEAR`, penukaran teks vektor, JSON, dan modul `MATCH AGAINST`.
- `oracle`: Fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, serta cabang tarikh dan ungkapan nalar.

Setiap crate huluan hanya mengaktifkan dialek yang benar-benar dinilai; justeru, binaan Valkey dan satah kawalan tidak menyusun ungkapan dialek SQL.

## Antara muka

- `ExprIr`, `ExprId`, `ExprNode`: pepohon ungkapan rata di mana nod dan argumen disimpan dalam dua hirisan berasingan, menyokong pemalar `'static const` dan lipatan masa kompilasi.
- `EvalCtx`, `eval_row`: penilaian sebaris yang dilaksanakan secara berulang pada rangka tindanan tetap; aritmetik dan perbandingan tidak membuat sebarang peruntukan memori.
- `eval_batch`, `eval_batch_project`: penilaian mikro kumpulan berkolom; penapisan dan unjuran aritmetik `int4` menggunakan SIMD, mengemas kini `SelVec`, dan menghasilkan keputusan yang konsisten dengan penilaian sebaris.
- `can_cast`, `type_class`: matriks penukaran jenis masa kompilasi yang membezakan antara penukaran tersirat, penugasan, dan eksplisit.
- `FuncId`, `FUNC_BY_NAME`: daftar fungsi terbina dalam yang menggunakan pencincangan sempurna `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: penentuan semantik tolakan ke bawah TiKV, diingati semula atas subungkapan lazim dalam `ExprIr` dengan kerumitan `O(V + E)`.
- `SchemaHint`, `ColumnHint`: jenis statik, ketepatan `numeric`, dan kolasi teks bagi lajur dan parameter.

## Fungsi terbina dalam

- Rentetan: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; carian subrentetan disokong oleh `memchr::memmem`.
- Pola nalar: hanya operator regex yang ditakrifkan pengguna dan fungsi `regexp_*` menggunakan `regex` dan `fancy-regex`.
- Masa dan UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: fungsi yang sepadan dengan `->`, `->>`, `#>`, `#>>`, `@>`, dan `?`, disokong oleh `sonic-rs`.
- Matematik dan pencincangan: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, dan lain-lain.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro teras ini konsisten dengan `VectorFloat32` TiKV.
- Semakan limpahan dan pembahagian dengan sifar bagi integer lanjutan (`i8` hingga `u128`) diserahkan kepada `anydb_int`.

## Tolakan ke bawah TiKV

- `ExactPushable`: operator yang semantiknya setara sepenuhnya dengan TiKV, termasuk logik tiga nilai, `IS NULL`, perbandingan integer dan binari berpanjang tetap, `vec_l2_norm`, dan `vec_dims`.
- `GuardPushable`: boleh ditolak hanya setelah lapisan pelaksanaan membuktikan syarat-syarat yang diperlukan. Pengoperasi titik apung memerlukan operand dan hasil yang terhingga; pembahagian integer memerlukan pembahagi bukan sifar dan hasil bahagi yang tidak melimpah; pengoperasi jarak vektor memerlukan pengumpulan `f32` tidak melimpah; jarak kosinus memerlukan vektor bukan sifar; `numeric` memerlukan ketepatan tidak melebihi 38 digit.
- `LocalOnly`: pengoperasi yang tidak dapat dikekalkan selaras dengan TiKV, seperti penukaran apung-ke-integer, nilai `numeric` tanpa had atau >38 digit, regex `~`/`~*`, penyesuaian bukan-C, `JSONB`, dan `INET`, serta literal `Int128`/`Uint128`/`Uuid` dan parameter yang belum digantikan yang tidak dapat dijana oleh pengkompil TiPB.

## Semantik

- Logik tiga nilai: `AND` dan `OR` melakukan litar pintas; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, dan `NULLIF` mengikut semantik PostgreSQL.
- Melimpah mengembalikan `22003`; pembahagian dengan sifar mengembalikan `22012`.
- Penapisan kelompok hanya mengekalkan baris yang hasilnya `TRUE`; vektor pemilihan sedia ada disilangkan secara bit.
