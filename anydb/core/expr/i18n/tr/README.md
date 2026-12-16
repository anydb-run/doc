# anydb_expr

anydb'nin saf hesaplama skaler ifade çekirdeği.

İfadeler, düz bir `ExprIr` dilimi halinde derlenir; aynı IR hem sıfır bellek tahsisli tek satırlı değerlendirmeyi hem de `fearless_simd` tabanlı sütunsal mikro-özel-toplu değerlendirmeyi yönetir. Yerleşik işlevler yaygın PostgreSQL 19 skalerlerini, genişletilmiş tamsayıları ve JSONB'yi kapsar.

Yorumlayıcıya, kataloga veya depolama motoruna bağımlılığı yoktur ve veritabanı bağlantısı olmadan çevrimdışı çalışabilir.

## Kullanım

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifade: 2 + 3, doğrudan salt okunur segmentte yer alır.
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

// Sabit katlaması derleme zamanında tamamlanır.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Tek satırlı değerlendirme: sütun değerleri değerlendirme bağlamı tarafından sağlanır.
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

// Sütunsal değerlendirme: aynı IR bir mikro-özel-topluyu filtreler ve seçim vektörünü günceller.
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

Tam bir örnek için `examples/expr.rs` dosyasına bakın.

## Özellikler

Varsayılan olarak hiçbir diyalekt özelliği etkinleştirilmemiştir; yalnızca diyalekttan bağımsız skaler çekirdek ve PostgreSQL anlambilimi derlenir.

- `pg`: PostgreSQL anlambilimi ve itme-belirleme.
- `mariadb`: MariaDB aritmetiği, `ENUM`/`SET`, `YEAR`, vektör metin dönüştürme, JSON ve `MATCH AGAINST` modülü.
- `oracle`: `NVL`, `DECODE`, `TO_CHAR`, tarih ve düzenli ifade dalları da dahil olmak üzere Oracle'a özgü işlevler.

Her bir upstream crate, yalnızca fiilen değerlendirdiği diyalektleri etkinleştirir; bu nedenle Valkey ve kontrol düzlemi derlemeleri SQL diyalekt ifadelerini derlemez.

## Arayüzler

- `ExprIr`, `ExprId`, `ExprNode`: düğümlerin ve argümanların iki ayrı dilimde saklandığı, `'static const` sabitlerini ve derleme zamanı katlamayı destekleyen düz bir ifade ağacı.
- `EvalCtx`, `eval_row`: sabit bir yığın çerçevesi üzerinde yinelemeli olarak yürütülen tek satırlı değerlendirme; aritmetik ve karşılaştırmalar hiçbir bellek tahsisi yapmaz.
- `eval_batch`, `eval_batch_project`: sütun tabanlı mikro-batch değerlendirme; filtreleme ve `int4` aritmetik projeksiyonları SIMD kullanır, `SelVec`'i günceller ve tek satırlı değerlendirmeyle tutarlı sonuçlar üretir.
- `can_cast`, `type_class`: örtük, atama ve açık cast'leri ayırt eden derleme zamanı bir cast matrisi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükemmel karmaşama kullanan yerleşik bir işlev kaydı.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV itme semantiğinin belirlenmesi; `ExprIr` içindeki ortak alt ifadeler üzerinden `O(V + E)` karmaşıklığıyla önbelleğe alınır.
- `SchemaHint`, `ColumnHint`: sütunlar ve parametreler için statik tür, `numeric` hassasiyeti ve metin sıralaması.

## Yerleşik işlevler

- Metinler: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt dize arama işlemi `memchr::memmem` tarafından desteklenir.
- Düzenli ifadeler: yalnızca kullanıcı tanımlı regex operatörleri ve `regexp_*` işlevleri `regex` ve `fancy-regex` kullanır.
- Zaman ve UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ile birlikte `uuidv4` ve `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` işlevlerine karşılık gelen ve `sonic-rs` tarafından desteklenen işlevler.
- Matematik ve karmaşama: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ve daha fazlası.
- Vektörler: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro çekirdek, TiKV'nin `VectorFloat32`'iyle tutarlıdır.
- Genişletilmiş tamsayılar (`i8` ila `u128`) için taşma ve sıfıra bölme denetimleri `anydb_int`'e devredilmiştir.

## TiKV itme

- `ExactPushable`: semantiği TiKV ile tamamen eşdeğer olan operatörler; buna üç değerli mantık, `IS NULL`, tamsayı ve sabit uzunluklu ikili karşılaştırmalar, `vec_l2_norm` ve `vec_dims` dahildir.
- `GuardPushable`: yalnızca yürütme katmanı gerekli koşulları kanıtladıktan sonra itilebilir. Kayan noktalı operatörler, operantların ve sonuçların sonlu olmasını gerektirir; tamsayı bölme işlemi sıfır olmayan bir bölen ve taşma yapmayan bir bölüm gerektirir; vektör-uzaklık operatörleri `f32` birikiminin taşmamasını gerektirir; kosinüs uzaklığı ayrıca sıfır olmayan vektörler gerektirir; `numeric` ise 38 basamağı aşmayan bir hassasiyet gerektirir.
- `LocalOnly`: TiKV ile tutarlı tutulamayan operatörler; örneğin kayan noktalı sayıdan tamsayıya dönüştürme, sınırsız veya 38 basamağı aşan `numeric` değerler, regex `~`/`~*`, C dışı sıralamalar, `JSONB` ve `INET` ile `Int128`/`Uint128`/`Uuid` literalleri ve TiPB derleyicisinin üretemediği değiştirilmemiş parametreler.

## Semantik

- Üç değerli mantık: `AND` ve `OR` kısa devre yapar; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ve `NULLIF` PostgreSQL semantiğini takip eder.
- Taşma `22003` döndürür; sıfıra bölme `22012` döndürür.
- Toplu filtreleme yalnızca sonucu `TRUE` olan satırları tutar; mevcut bir seçim vektörü ile bit düzeyinde kesişim yapılır.
