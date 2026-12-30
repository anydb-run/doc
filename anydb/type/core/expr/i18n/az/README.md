# anydb_expr

anydb-in sırf hesablama skalyar ifadə nüvəsi.

İfadələr `ExprIr`-in yassı dilimlərinə kompilyasiya olunur; eyni aralıq təmsil həm sıfır yaddaş ayırması ilə bir sətirlik qiymətləndirməni, həm də `fearless_simd` əsaslı sütunlu mikro-bənd qiymətləndirməsini idarə edir. Daxili funksiyalar PostgreSQL 19-un ümumi skalyar, genişləndirilmiş tam ədəd və JSONB funksiyalarını əhatə edir.

O, parserə, kataloqa və ya yaddaş mühərrikinə arxalanmır, verilənlər bazası bağlantısı olmadan oflayn rejimdə işləyə bilir.

## İstifadə

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifadə: 2 + 3, birbaşa yalnız-oxunur hissədə yerləşir.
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

// Sabitlərin yığılması kompilyasiya zamanı həyata keçirilir.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Tək sətirli qiymətləndirmə: sütun qiymətləri qiymətləndirmə konteksti tərəfindən təmin edilir.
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

// Sütunlu qiymətləndirmə: eyni aralıq təmsil mikro-bəndləri süzür və seçim vektorunu yeniləyir.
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

Tam nümunə üçün `examples/expr.rs` faylına baxın.

## Xüsusiyyətlər

Standart olaraq heç bir dialekt xüsusiyyəti aktivləşdirilmir; yalnız dialektdən asılı olmayan skalyar nüvələr və PostgreSQL semantikasi kompiliya olunur.

- `pg`: PostgreSQL semantikasi və aşağı ötürmə müəyyən etməsi.
- `mariadb`: MariaDB aritmetikasi, `ENUM`/`SET`, `YEAR`, vektor-mətn çevirmələri, JSON və `MATCH AGAINST` modulu.
- `oracle`: `NVL`, `DECODE`, `TO_CHAR`, tarix və düzgün

Hər bir yuxarı axın crate yalnız faktiki qiymətləndirilən dialektini aktivləşdirir; buna görə də Valkey və idarəetmə səthi quruluşları SQL dialekt ifadələrini kompilə etmir.

## Arayüzlər

- `ExprIr`, `ExprId`, `ExprNode`: düyünlərin və parametrlərin iki müstəqil kəsintidə saxlandığı düz ifadə ağacı; `'static const` sabitləri və kompilasiya zamanı yığılma dəstəklənir.
- `EvalCtx`, `eval_row`: sabit yığın çərçivəsində dövri icra olunan tək-sətirli qiymətləndirmə; ədədi və müqayisə əməliyyatları yaddaş ayrılmır.
- `eval_batch`, `eval_batch_project`: sütun əsaslı mikro-bənd qiymətləndirməsi; filtrləmə və `int4` ədədi proyeksiyaları SIMD-dən istifadə edir, `SelVec`-i yeniləyir və tək-sətirli qiymətləndirmə ilə eyni nəticələri verir.
- `can_cast`, `type_class`: gizli çevirməni, təyinat çevirməsini və açıq çevirməni fərqləndirmək üçün kompilasiya zamanı çevirmə matrisi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükəmməl qıfıllamasından istifadə edən daxili funksiya qeydiyyatı.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV aşağı ötürmə semantikasının qərar vericiləri; `ExprIr`-dəki ümumi alt ifadələr üçün memoizasiya tətbiq olunur, mürəkkəblik `O(V + E)`-dir.
- `SchemaHint`, `ColumnHint`: sütunların və parametrlərin statik tipləri, `numeric` dəqiqliyi və mətn sıralanması qaydaları.

## Daxili funksiyalar

- Sətirlər: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt-sətir axtarışı `memchr::memmem` tərəfindən təmin olunur.
- Müntəzə ifadələr: yalnız istifadəçi tərəfindən müəyyən edilmiş regex operatorları və `regexp_*` funksiyaları `regex` və `fancy-regex`-dən istifadə edir.
- Vaxt və UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, eləcə də `uuidv4` və `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` və `?` operatorlarına uyğun funksiylar, `sonic-rs` tərəfindən təmin olunur.
- Riyaziyyat və qıfıllama: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` və s.
- Vektorlar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikroçecr TiKV-in `VectorFloat32` ilə uyğundur.
- Genişlənmiş tam ədədlərin (`i8`-dən `u128`-ə qədər) daşma və sıfıra bölmə yoxlamaları `anydb_int`-ə həvalə olunur.

## TiKV pushdown

- `ExactPushable`: TiKV ilə semantik baxımından tam ekvivalent olan operatorlar; üç qiymətli məntiq, `IS NULL`, tam ədəd və sabit uzunluqlu ikilik müqayisələr, `vec_l2_norm` və `vec_dims` daxildir.
- `GuardPushable`: yalnız icra qatında tələb olunan şərtlərin ödənilməsi sübut edildikdən sonra aşağı ötürməyə icazə verilir. Sürətli ədəd operatorları əməliyyatçıların və nəticənin sonlu qiymət olmasını tələb edir; tam ədəd bölməsi bölenin sıfırdan fərqli və hasilin daşmamasını tələb edir; vektor məsafə operatorları `f32` cəminin daşmamasını tələb edir; kosinus məsafəsi əlavə olaraq vektorun sıfırdan fərqli olmasını tələb edir; `numeric` dəqiqliyin 38 rəqəmdən artıq olmamasını tələb edir.
- `LocalOnly`: TiKV ilə semantik uyğunluq qorunmaya bilən operatorlar, məs., sürətli ədəddən tam ədədə çevrilmə, sərhədsiz və ya 38 rəqəmdən çox `numeric` qiymətləri, müntəzə ifadə `~`/`~*`, C-dən fərqli sıralanma qaydaları, `JSONB` və `INET`, eləcə də TiPB kompilyatorunun yarada bilmədiyi `Int128`/`Uint128`/`Uuid` litaralları və əvəz edilməmiş parametrlər.

## Semantika

- Üç qiymətli məntiq: `AND` və `OR` qısa yol qiymətləndirməsini dəstəkləyir; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` və `NULLIF` PostgreSQL semantikasına uyğundur.
- Daşma `22003` qaytarır; sıfıra bölmə `22012` qaytarır.
- Toplu filtrləmə yalnız nəticəsi `TRUE` olan sətirləri saxlayır; mövcud seçim vektoruna bit üzrə VƏ əməliyyatı tətbiq olunur.
