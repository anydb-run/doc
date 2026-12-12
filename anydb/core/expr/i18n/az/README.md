# anydb_expr

anydb üçün sırf hesablama skalyar ifadə nüvəsi.

İfadələr yastı dilimlərə `ExprIr` kompilyasiya olunur; eyni IR həm sıfır ayrılma ilə bir sətirlik qiymətləndirməni, həm də `fearless_simd` əsaslı sütunlu mikro-bağlama qiymətləndirməsini idarə edir. Daxili funksiyalar PostgreSQL 19-da istifadə olunan skalyar, genişləndirilmiş tam ədəd və JSONB funksiyalarını əhatə edir.

Analizator, kataloq və saxlama mühərrikindən asılı deyil; verilənlər bazası bağlantısı olmadan oflayn işləyə bilər.

## İstifadə

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifadə: 2 + 3, birbaşa yalnız-oxunur hissədə yerləşdirilir.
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

// Sabitlərin yığılması kompilyasiya zamanı tamamlanır.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Bir sətirlik qiymətləndirmə: sütun qiymətləri qiymətləndirmə konteksti tərəfindən təmin olunur.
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

// Sütunlu qiymətləndirmə: eyni IR mikro-bağlamaları filtr edir və seçim vektorunu yeniləyir.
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

Varsayılan olaraq heç bir dialekt xüsusiyyəti aktivləşdirilmir; yalnız dialektdən asılı olmayan skalyar nüvə və PostgreSQL semantikasi kompilyasiya olunur.

- `pg`: PostgreSQL semantikasi və aşağıya ötürmə qərarı.
- `mariadb`: MariaDB aritmetikası, `ENUM`/`SET`, `YEAR`, vektorlu mətn çevirmələri, JSON və `MATCH AGAINST` modulu.
- `oracle`: Oracle-a xas funksiyalar, o cümlədən `NVL`, `DECODE`, `TO_CHAR`, tarix və düzgün ifadə budaqları.

Hər bir yuxarı səviyyə crate yalnız özünün həqiqətən qiymətləndirdiyi dialekti aktivləşdirir; buna görə Valkey və idarəetmə səthi SQL dialekt ifadələrini kompilyasiya etmir.

## Arayüz

- `ExprIr`, `ExprId`, `ExprNode`: yastı ifadə ağacı; düyünlər və parametrlər iki ayrı dilimdə saxlanılır, `'static const` sabitlərini və kompilyasiya zamanı yığılmanı dəstəkləyir.
- `EvalCtx`, `eval_row`: bir sətirlik qiymətləndirmə; sabit yığın çərçivəsindən istifadə edərək iterativ icra olunur, aritmetika və müqayisələr heç nə ayırmır.
- `eval_batch`, `eval_batch_project`: sütunlu mikro-bağlama qiymətləndirməsi; filtr və `int4` aritmetika proyeksiyası SIMD-dən istifadə edir, `SelVec`-i yeniləyir, nəticə bir sətirlik qiymətləndirmə ilə eynidir.
- `can_cast`, `type_class`: kompilyasiya zamanı çevirmə matrisi; gizli, təyin və aşkar çevirmələri fərqləndirir.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükəmməl qəlpələməli daxili funksiyalar reyestri.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-də aşağıya ötürmə semantikasının müəyyənləşdirilməsi; `ExprIr`-in ortaq altifadələri üzrə yaddaşlaşdırılır, mürəkkəbliyi `O(V + E)`-dir.
- `SchemaHint`, `ColumnHint`: sütunların və parametrlərin statik tipləri, `numeric` dəqiqliyi və mətn sıralama qaydaları.

## Daxili funksiyalar

- Sətrlər: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt sətr axtarışı `memchr::memmem` əsasında həyata keçirilir.
- Düzgün ifadələr: yalnız istifadəçi düzgün ifadə operatorları və `regexp_*` funksiyaları `regex` və `fancy-regex` istifadə edir.
- Vaxt və UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, həmçinin `uuidv4` və `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` funksiyaları; `sonic-rs` əsasında.
- Riyaziyyat və qəlpələmə: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` və s.
- Vektorlar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-çekirdek TiKV-in `VectorFloat32` strukturu ilə uyğundur.
- `i8`-dən `u128`-ədək genişləndirilmiş tam ədədlər üçün daşma və sıfıra bölünmə yoxlamaları `anydb_int`-ə həvalə olunur.

## TiKV-də aşağıya ötürmə

- `ExactPushable`: üçdəyərli məntiq, `IS NULL`, tam ədəd və sabit uzunluqlu binar müqayisələr, `vec_l2_norm` və `vec_dims` kimi semantiki tam ekvivalent operatorlar.
- `GuardPushable`: yalnız icra qatı şərti sübut etdikdən sonra aşağıya ötürülə bilər. Sıyrılmış nöqtəli operatorlar operandların və nəticənin sonlu olmasını tələb edir; tam ədəd bölməsi bölenin sıfırdan fərqli olmasını və hasilin daşmamasını tələb edir; vektor məsafələri `f32` yığılmasının daşmamasını tələb edir; kosinus məsafəsi həmçinin sıfırdan fərqli vektor tələb edir; `numeric` isə dəqiqliyin 38-i keçməməsini tələb edir.
- `LocalOnly`: sıraya nöqtəli ədədlərin tam ədədlərə çevrilməsi, limitsiz və ya 38 rəqəmdən çox `numeric`, düzgün ifadə `~`/`~*`, C-dən fərqli sıralama qaydaları, TiKV ilə uyğunluğunu qoruya bilməyən `JSONB` və `INET` operatorları, həmçinin TiPB kompilyatorunun yerinə yetirə bilmədiyi `Int128`/`Uint128`/`Uuid` literal və əvəz edilməmiş parametrlər.

## Semantika

- Üçdəyərli məntiq: `AND` və `OR` qısa qapanır; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL ilə eynidir.
- Daşma `22003`, sıfıra bölünmə isə `22012` qaytarır.
- Bağlama filtrleməsi yalnız nəticəsi `TRUE` olan sətirləri saxlayır; mövcud seçim vektoru ilə bit səviyyəsində kəsişmə aparılır.
