# anydb_expr

anydb'nin saf hesaplama skaler ifade çekirdeği.

İfadeler, düzleştirilmiş `ExprIr` dilimleri halinde derlenir; aynı IR, hem sıfır tahsisli tek satırlı değerleme hem de `fearless_simd` tabanlı sütunlu mikro-batch değerlemeyi aynı anda yönetir. Yerleşik fonksiyonlar, PostgreSQL 19'da yaygın olarak kullanılan skaler fonksiyonları, genişletilmiş tamsayıları ve JSONB'yi kapsar.

Ayrıştırıcıya, dizine veya depolama motoruna bağlı değildir; veritabanı bağlantısı olmaksızın çevrimdışı çalışabilir.

## Kullanım

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifade: 2 + 3, doğrudan salt okunur alanda kalır.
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

// Sabit katlama derleme zamanında tamamlanır.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Tek satırlı değerleme: sütun değerleri değerleme bağlamı tarafından sağlanır.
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

// Sütunlu değerleme: aynı IR, mikro-batch'leri filtreler ve seçim vektörünü günceller.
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

- `pg`: PostgreSQL semantiği ve alttaki itme kararı.
- `mariadb`: MariaDB aritmetiği, `ENUM`/`SET`, `YEAR`, vektörel metin dönüşümü, JSON ve `MATCH AGAINST` modülü.
- `oracle`: Oracle'a özgü fonksiyonlar; `NVL`, `DECODE`, `TO_CHAR`, tarih ve düzenli ifade dallanmaları dahil.

Her üst katman crate'i yalnızca kendi fiili değerlemesi için gereken lehçeyi etkinleştirir; bu nedenle Valkey ve kontrol yüzeyi derlemeleri SQL lehçesi ifadelerini derlemez.

## Arayüzler

- `ExprIr`, `ExprId`, `ExprNode`: düzleştirilmiş ifade ağacı; düğümler ve parametreler iki ayrı dilimde saklanır, `'static const` sabitlerini ve derleme zamanı katlamayı destekler.
- `EvalCtx`, `eval_row`: tek satırlı değerleme; sabit yığın çerçevesiyle yinelemeli yürütme, aritmetik ve karşılaştırmalarda tahsis yapılmaz.
- `eval_batch`, `eval_batch_project`: sütunlu mikro-batch değerleme; filtreleme ve `int4` aritmetik projeksiyonu SIMD kullanır, `SelVec`'i günceller ve sonuçlar tek satırlı değerleme ile tutarlıdır.
- `can_cast`, `type_class`: derleme zamanı dönüşüm matrisi; örtük, atama ve açık dönüşümleri ayırır.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükemmel karma ile oluşturulmuş yerleşik fonksiyon kaydı.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV alttaki itme semantiği kararı; `ExprIr` ortak alt ifadeleri için memoizasyon kullanır, karmaşıklığı `O(V + E)`'dir.
- `SchemaHint`, `ColumnHint`: sütunların ve parametrelerin statik türleri, `numeric` hassasiyeti ve metin sıralama kuralları.

## Yerleşik fonksiyonlar

- Metin: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt dize arama `memchr::memmem` tabanlıdır.
- Düzenli ifadeler: yalnızca kullanıcı tanımlı düzenli ifade operatörleri ve `regexp_*` fonksiyonları `regex` ve `fancy-regex` kullanır.
- Tarih ve UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ile `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` operatörlerine karşılık gelen fonksiyonlar; `sonic-rs` tabanlıdır.
- Matematik ve karma: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` vb.
- Vektörler: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroçekirdekler TiKV `VectorFloat32` ile uyumludur.
- `i8` ile `u128` arasındaki genişletilmiş tamsayılar için taşma ve sıfıra bölme denetimleri `anydb_int`'e devredilir.

## TiKV alttaki itme

- `ExactPushable`: üç değerli mantık, `IS NULL`, tamsayı ve sabit uzunluklu ikili karşılaştırmalar, `vec_l2_norm` ve `vec_dims` gibi semantik olarak tamamen eşdeğer operatörler.
- `GuardPushable`: alttaki itme için yürütme katmanından koşul kanıtı gerektirir. Kayan nokta operatörleri için operantların ve sonuçların sonlu olması gerekir; tamsayı bölme için bölenin sıfır olmaması ve bölümün taşmaması gerekir; vektör mesafeleri için `f32` toplamasının taşmaması gerekir; kosinüs mesafesi için ayrıca sıfır olmayan vektörler gerekir; `numeric` için hassasiyetin 38'i geçmemesi gerekir.
- `LocalOnly`: kayan noktadan tamsayıya dönüşüm, sınırsız veya 38 basamağı aşan `numeric`, düzenli ifadelerdeki `~`/`~*`, C dışı sıralama kuralları, `JSONB` ve `INET` gibi TiKV ile tutarlılık sağlanamayan operatörler; ayrıca TiPB derleyicisinin uygulayamadığı `Int128`/`Uint128`/`Uuid` literal'leri ve değiştirilmemiş parametreler.

## Semantik

- Üç değerli mantık: `AND` ve `OR` kısa devre yapar; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL ile tutarlıdır.
- Taşma durumunda `22003`, sıfıra bölme durumunda `22012` döndürülür.
- Batch filtreleme yalnızca sonucu `TRUE` olan satırları tutar; mevcut seçim vektörleri ile bit düzeyinde kesişim alınır.
