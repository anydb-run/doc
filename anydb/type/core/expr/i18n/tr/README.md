# anydb_expr

anydb'nin saf hesaplama skaler ifade çekirdeği.

İfade, `ExprIr` türünde düzleştirilmiş bir dilim olarak derlenir; aynı ara temsil hem sıfır tahsisli tek satırlı değerlendirmeyi hem de `fearless_simd` tabanlı sütunlu mikro grup değerlendirmesini yönlendirir. Yerleşik işlevler, yaygın PostgreSQL 19 skalerlerini, genişletilmiş tamsayıları ve JSONB'yi kapsar.

Ayrıştırıcıya, dizine veya depolama motoruna bağlı değildir; veritabanı bağlantısı olmaksızın çevrimdışı çalışabilir.

## Kullanım

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifade: 2 + 3, doğrudan salt okunur bölümde yer alır.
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

// Sabit katlama derleme zamanında gerçekleştirilir.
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

// Sütunlu değerlendirme: Aynı ara temsil, mikro grupları filtreler ve seçim vektörünü günceller.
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

Tam örnek için `examples/expr.rs` dosyasına bakın.

## Özellikler

Varsayılan olarak hiçbir lehçe özelliği etkinleştirilmez; yalnızca lehçeden bağımsız skaler çekirdekler ve PostgreSQL semantiği derlenir.

- `pg`: PostgreSQL semantiği ve alt itme kararı.
- `mariadb`: MariaDB aritmetiği, `ENUM`/`SET`, `YEAR`, vektörel metin dönüşümü, JSON ve `MATCH AGAINST` modülü.
- `oracle`: `NVL`, `DECODE`, `TO_CHAR`, tarih ve düzenli ifade dalları da dahil olmak üzere Oracle'a özgü işlevler.

Her bir üst akış crate'i yalnızca fiilen değerlendirdiği lehçeyi etkinleştirir; bu nedenle Valkey ve kontrol düzlemi derlemeleri SQL lehçesi ifadelerini derlemez.

## Arayüzler

- `ExprIr`, `ExprId`, `ExprNode`: Düğümlerin ve parametrelerin iki ayrı dilimde depolandığı, `'static const` sabitlerini ve derleme zamanı katlamasını destekleyen düzleştirilmiş bir ifade ağacı.
- `EvalCtx`, `eval_row`: Sabit yığın çerçevesi üzerinde yinelemeli olarak yürütülen tek satırlı değerlendirme; aritmetik ve karşılaştırma işlemleri bellek tahsis etmez.
- `eval_batch`, `eval_batch_project`: Sütunlu mikro grup değerlendirmesi; filtreleme ve `int4` aritmetik projeksiyonu SIMD kullanır, `SelVec`'i günceller ve tek satırlı değerlendirmeye tutarlı sonuçlar üretir.
- `can_cast`, `type_class`: Gizli dönüşümleri, atama dönüşümlerini ve açık dönüşümleri ayırt etmek için derleme zamanında kullanılan bir dönüşüm matrisi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükemmel karma kullanan yerleşik işlev kayıt defteri.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: `ExprIr` içindeki ortak alt ifadeleri `O(V + E)` karmaşıklıkla hafızaya alan TiKV alt itme semantiği belirleyicileri.
- `SchemaHint`, `ColumnHint`: Sütunların ve parametrelerin statik türleri, `numeric` hassasiyeti ve metin sıralama kuralları.

## Yerleşik işlevler

- Metin: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt dize araması `memchr::memmem` tarafından desteklenir.
- Düzenli ifadeler: Yalnızca kullanıcı tanımlı regex operatörleri ve `regexp_*` işlevleri `regex` ve `fancy-regex` kullanır.
- Tarih ve UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ile `uuidv4` ve `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` ve `?` operatörlerine karşılık gelen ve `sonic-rs` tarafından desteklenen işlevler.
- Matematik ve karma: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` vb.
- Vektör: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro çekirdek TiKV'nin `VectorFloat32` türüyle uyumludur.
- `i8` ila `u128` arası genişletilmiş tamsayıların taşma ve sıfıra bölme denetimleri `anydb_int`'e devredilir.

## TiKV itme

- `ExactPushable`: TiKV ile semantik olarak tamamen eşdeğer olan operatörler; üç değerli mantık, `IS NULL`, tamsayı ve sabit uzunluklu ikili karşılaştırmalar, `vec_l2_norm` ve `vec_dims` dahildir.
- `GuardPushable`: Yalnızca yürütme katmanında gerekli koşulların karşılandığı kanıtlandıktan sonra alt itilebilen operatörler. Kayan nokta operatörleri operantların ve sonucun sonlu değerler olmasını gerektirir; tamsayı bölme, bölenin sıfır olmamasını ve bölümün taşmamasını gerektirir; vektör mesafe operatörleri `f32` toplamının taşmamasını gerektirir; kosinüs mesafesi ayrıca vektörün sıfır vektör olmamasını gerektirir; `numeric` ise hassasiyetin 38 basamağı geçmemesini gerektirir.
- `LocalOnly`: TiKV ile semantik tutarlılığı koruyamayan operatörler; örneğin kayan noktadan tamsayıya dönüşüm, sınırsız veya 38 basamağı aşan `numeric` değerler, `~`/`~*` düzenli ifade operatörleri, C dışı sıralama kuralları, `JSONB` ve `INET` ile TiPB derleyicisinin oluşturamadığı `Int128`/`Uint128`/`Uuid` literal'leri ve değiştirilmemiş parametreler.

## Semantik

- Üç değerli mantık: `AND` ve `OR` kısa devre değerlendirmesini destekler; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ve `NULLIF` PostgreSQL semantiğini takip eder.
- Taşma durumunda `22003` döndürülür; sıfıra bölme durumunda `22012` döndürülür.
- Toplu filtreleme yalnızca sonucu `TRUE` olan satırları tutar; mevcut seçim vektörü ile bit düzeyinde VE işlemi yapılır.
