# anydb_expr

anydb-in sırf hesablama skalyar ifadə nüvəsi.

İfadələr `ExprIr`-in düz dilinə kompilyasiya olunur; eyni aralıq təmsil həm sıfır ayırma ilə tək sətirli qiymətləndirməni, həm də `fearless_simd` əsaslı sütunlu mikro-batç qiymətləndirməsini idarə edir. Daxili funksiyalar PostgreSQL 19-un ümumi skalyarlarını, genişləndirilmiş tam ədədləri və JSONB-ni əhatə edir.

O, parser, kataloq və ya saxlama mühərrikindən asılı deyil və verilənlər bazası bağlantısı olmadan oflayn işləyə bilər.

## İstifadə

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Sabit ifadə: 2 + 3, birbaşa yalnız-oxunma segmentində yerləşir.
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

// Sabit qatlaşdırma kompilyasiya zamanı tamamlanır.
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

// Sütunlu qiymətləndirmə: eyni aralıq təmsil mikro-batçdan sızma edir və seçim vektorunu yeniləyir.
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

Standart olaraq, heç bir dialekt xüsusiyyəti aktivləşdirilmir; yalnız dialektdən asılı olmayan skalyar nüvə və PostgreSQL semantikaləri kompilyasiya olunur.

- `pg`: PostgreSQL semantikaləri və pushdown müəyyənləşdirməsi.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektor mətn çevirməsi, JSON və `MATCH AGAINST` modulu.
- `oracle`: Oracle-a xas funksiyalar, o cümlədən `NVL`, `DECODE`, `TO_CHAR`, tarix və regular ifadə baxımları.

Hər bir yuxarı axın crate yalnız faktiki olaraq qiymətləndirdiyi dialektləri aktivləşdirir; Valkey və idarəetmə müstəvisi quruluşları buna görə SQL dialekt ifadələrini kompilyasiya etmir.

## Arayüzlər

- `ExprIr`, `ExprId`, `ExprNode`: düyünlərin və arqumentlərin iki ayrı siyahıda saxlandığı, `'static const` sabitlərini və kompilyasiya zamanı qatlamanı dəstəkləyən yastı ifadə ağacı.
- `EvalCtx`, `eval_row`: sabit yığın çərçivəsində iterativ şəkildə icra olunan bir sətirli qiymətləndirmə; əməliyyatlar və müqayisələr heç bir ayırmayı icra etmir.
- `eval_batch`, `eval_batch_project`: sütunlu mikro-çoxluq qiymətləndirməsi; filtrləmə və `int4` ədədi proyeksiyalar SIMD-dən istifadə edir, `SelVec`-i yeniləyir və bir sətirli qiymətləndirmə ilə uyğun nəticələr yaradır.
- `can_cast`, `type_class`: gizli, təyinetmə və açıq çevirmələri fərqləndirən kompilyasiya zamanı çevirmə matrisi.
- `FuncId`, `FUNC_BY_NAME`: `phf` mükəmməl qıfıllama texnologiyasından istifadə edən daxili funksiyalar reyestri.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantikasının müəyyənləşdirilməsi; `ExprIr`-dəki ümumi altifadələr üzrə `O(V + E)` mürəkkəbliyi ilə yaddaşda saxlanılır.
- `SchemaHint`, `ColumnHint`: sütunlar və parametrlər üçün statik tip, `numeric` dəqiqliyi və mətn kollasiyası.

## Daxili funksiyalar

- Sətrlər: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; alt sətir axtarışı `memchr::memmem` ilə dəstəklənir.
- Düzgün ifadələr: yalnız istifadəçi tərəfindən müəyyən edilmiş regex operatorları və `regexp_*` funksiyaları `regex` və `fancy-regex`-dən istifadə edir.
- Vaxt və UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, həmçinin `uuidv4` və `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` əməliyyatlarına uyğun funksiyalar; `sonic-rs` ilə dəstəklənir.
- Riyaziyyat və qıfıllama: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` və digərləri.
- Vektorlar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-çekirdek TiKV-nin `VectorFloat32`-i ilə uyğundur.
- Genişləndirilmiş tam ədədlər (`i8`-dən `u128`-ədək) üçün daşma və sıfıra bölünmə yoxlamaları `anydb_int`-ə həvalə olunur.

## TiKV pushdown

- `ExactPushable`: semantika TiKV ilə tam uyğun olan operatorlar; bunlara üçdəyərli məntiq, `IS NULL`, tam ədəd və sabit uzunluqlu binar müqayisələr, `vec_l2_norm` və `vec_dims` daxildir.
- `GuardPushable`: yalnızca icra qatı tələb olunan şərtləri sübut etdikdən sonra itələnməlidir. Sıfırdan fərqli nöqtəli əməliyyatçılar operandların və nəticələrin sonlu olmasını tələb edir; tam ədəd bölməsi sıfırdan fərqli bölməni və daşma yaradan olmayan xarici hissəni tələb edir; vektor-məsafə əməliyyatçılar `f32` yığımının daşmamasını tələb edir; kosinus məsafəsi əlavə olaraq sıfırdan fərqli vektorları tələb edir; `numeric` 38 rəqəmdən artıq dəqiqlik tələb etmir.
- `LocalOnly`: TiKV ilə uyğunluğunu qoruya bilməyən əməliyyatçılar, məsələn, nöqtəli ədəddən tam ədədə çevirmə, limitsiz və ya 38 rəqəmdən çox `numeric` qiymətlər, regex `~`/`~*`, C-dan fərqli kollasiyalar, `JSONB` və `INET`, həmçinin `Int128`/`Uint128`/`Uuid` literalı və TiPB kompilyatorunun çıxış verə bilmədiyi əvəz edilməmiş parametrlər.

## Semantika

- Üç qiymətli məntiq: `AND` və `OR` qısa dövrə edir; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` və `NULLIF` PostgreSQL semantikasına uyğun işləyir.
- Daşma `22003` qaytarır; sıfıra bölmə `22012` qaytarır.
- Toplu filtr yalnız nəticəsi `TRUE` olan sətirləri saxlayır; mövcud seçim vektoru bitlərlə kəsişdirilir.
