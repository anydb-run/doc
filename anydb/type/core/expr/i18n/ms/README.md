# anydb_expr

Kernel ungkapan skalar pengiraan tulen bagi anydb.

Ungkapan dikompilasi kepada hirisan rata `ExprIr`; perwakilan antara yang sama memacu penilaian sebaris tanpa peruntukan dan penilaian mikropasukan berorientasikan lajur berasaskan `fearless_simd`. Fungsi terbina dalam merangkumi skalar PostgreSQL 19 yang lazim, integer lanjutan, serta JSONB.

Ia tidak bergantung pada penghurai, direktori atau enjin storan, dan boleh dijalankan luar talian tanpa sambungan pangkalan data.

## Penggunaan

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Ungkapan malar: 2 + 3, disimpan terus dalam segmen baca sahaja.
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

// Lipatan malar diselesaikan semasa kompilasi.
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

// Penilaian berorientasikan lajur: perwakilan antara yang sama menapis mikropasukan dan mengemas kini vektor pilihan.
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

Untuk contoh lengkap, rujuk `examples/expr.rs`.

## Ciri-ciri

Secara lalai, tiada ciri dialek diaktifkan; hanya teras skalar yang tidak bergantung pada dialek dan semantik PostgreSQL yang dikompilasi.

- `pg`: Semantik PostgreSQL dan penentuan penolakan ke bawah.
- `mariadb`: Aritmetik MariaDB, `ENUM`/`SET`, `YEAR`, penukaran teks vektor, JSON, serta modul `MATCH AGAINST`.
- `oracle`: Fungsi khusus Oracle, termasuk `NVL`, `DECODE`, `TO_CHAR`, tarikh, serta cabang ungkapan nalar.

Setiap crate hulu hanya mengaktifkan dialek yang benar-benar digunakan untuk penilaian; oleh itu, binaan Valkey dan permukaan kawalan tidak mengkompilasi ungkapan dialek SQL.

## Antara muka

- `ExprIr`、`ExprId`、`ExprNode`: sebatang pepohon ekspresi rata, dengan nod dan argumen disimpan dalam dua hirisan berasingan, menyokong pemalar `'static const` dan lipatan masa kompilasi.
- `EvalCtx`、`eval_row`: penilaian sebaris yang dilaksanakan secara lelaran pada bingkai stack tetap; operasi aritmetik dan perbandingan tidak memperuntukkan memori.
- `eval_batch`、`eval_batch_project`: penilaian mikro-batch secara lajur; penapisan dan unjuran aritmetik `int4` menggunakan SIMD, mengemas kini `SelVec`, dan menghasilkan output yang konsisten dengan penilaian sebaris.
- `can_cast`、`type_class`: matriks penukaran masa kompilasi untuk membezakan antara penukaran tersirat, penukaran penugasan, dan penukaran tersurat.
- `FuncId`、`FUNC_BY_NAME`: daftar fungsi terbina dalam yang menggunakan penstriman sempurna `phf`.
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`: penentu semantik tolakan ke bawah TiKV, dengan memoisasi bagi subekspresi sepunya dalam `ExprIr`, berkerumitan `O(V + E)`.
- `SchemaHint`、`ColumnHint`: jenis statik lajur dan argumen, kejituan `numeric`, serta peraturan susunan teks.

## Fungsi terbina dalam

- Rentetan: `lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`; carian subrentetan disokong oleh `memchr::memmem`.
- Ekspresi nalar: hanya operator regex yang ditakrifkan pengguna dan fungsi `regexp_*` yang menggunakan `regex` dan `fancy-regex`.
- Masa dan UUID: `now`、`date_trunc`、`extract`、`age`、`timezone`, serta `uuidv4` dan `uuidv7`.
- JSONB: fungsi yang sepadan dengan `->`、`->>`、`#>`、`#>>`、`@>` dan `?`, disokong oleh `sonic-rs`.
- Matematik dan cincangan: `abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` dan lain-lain.
- Vektor: `vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`; mikrokernel selaras dengan `VectorFloat32` TiKV.
- Pemeriksaan limpahan dan pembahagian dengan sifar untuk integer lanjutan (`i8` hingga `u128`) diserahkan kepada `anydb_int`.

## Tolakan ke bawah TiKV

- `ExactPushable`: operator yang semantiknya setara sepenuhnya dengan TiKV, termasuk logik tiga nilai, `IS NULL`, perbandingan integer dan binari panjang tetap, `vec_l2_norm` serta `vec_dims`.
- `GuardPushable`: hanya boleh ditolak ke bawah selepas lapisan pelaksanaan membuktikan syarat yang diperlukan dipenuhi. Operator titik apung memerlukan operand dan hasil kedua-duanya bernilai terhingga; pembahagian integer memerlukan pembahagi bukan sifar dan hasil bahagi tidak melimpah; operator jarak vektor memerlukan pengumpulan `f32` tidak melimpah; jarak kosinus juga memerlukan vektor bukan sifar; `numeric` memerlukan kejituan tidak melebihi 38 digit.
- `LocalOnly`: operator yang tidak dapat mengekalkan kesetaraan semantik dengan TiKV, seperti penukaran titik apung kepada integer, nilai `numeric` tanpa had atau melebihi 38 digit, ekspresi nalar `~`/`~*`, peraturan susunan bukan C, `JSONB` dan `INET`, serta literal `Int128`/`Uint128`/`Uuid` dan parameter yang tidak digantikan yang tidak dapat dijana oleh pengkompil TiPB.

## Semantik

- Logik tiga nilai: `AND` dan `OR` menyokong penilaian pintas; `NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE` dan `NULLIF` mengikut semantik PostgreSQL.
- Limpahan mengembalikan `22003`; pembahagian dengan sifar mengembalikan `22012`.
- Penapisan kelompok hanya mengekalkan baris yang hasilnya `TRUE`; vektor pilihan sedia ada akan menjalani operasi AND bit demi bit.
