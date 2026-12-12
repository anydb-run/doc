# anydb_expr

Ядро чисто обчислювальних скалярних виразів anydb.

Вирази компілюються у плоский слайс `ExprIr`; той самий IR одночасно керує обчисленням без виділення пам'яті для одного рядка та колоночним мікропакетним обчисленням на основі `fearless_simd`. Вбудовані функції охоплюють поширені скаляри PostgreSQL 19, розширені цілі типи та JSONB.

Не залежить від парсера, каталогу чи рушія зберігання; може працювати автономно без підключення до БД.

## Використання

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константний вираз: 2 + 3, безпосередньо розміщується у сегменті лише для читання.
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

// Згортання констант завершується на етапі компіляції.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Обчислення для одного рядка: значення стовпців надаються контекстом обчислення.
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

// Колоночне обчислення: той самий IR фільтрує мікропакет і оновлює вектор вибірки.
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

Повний приклад див. у `examples/expr.rs`.

## Можливості

За замовчуванням жодна діалектна можливість не вмикається; компілюються лише незалежні від діалекту скалярні ядра та семантика PostgreSQL.

- `pg`: семантика PostgreSQL і визначення можливості спуску.
- `mariadb`: арифметика MariaDB, `ENUM`/`SET`, `YEAR`, перетворення векторного тексту, JSON і модуль `MATCH AGAINST`.
- `oracle`: спеціальні функції Oracle, зокрема `NVL`, `DECODE`, `TO_CHAR`, робота з датами та регулярні вирази.

Кожен вищий crate вмикає лише той діалект, який фактично використовує для обчислень, тому Valkey і компоненти керування не компілюють вирази SQL-діалектів.

## Інтерфейси

- `ExprIr`, `ExprId`, `ExprNode`: плоске дерево виразів, у якому вузли та параметри зберігаються в окремих слайсах; підтримуються константи `'static const` і згортання на етапі компіляції.
- `EvalCtx`, `eval_row`: обчислення для одного рядка з ітераційним виконанням за фіксованих стекових кадрів; арифметика та порівняння не виділяють пам'яті.
- `eval_batch`, `eval_batch_project`: колоночне мікропакетне обчислення; фільтрація та проєкція з арифметикою `int4` використовують SIMD, оновлюють `SelVec`; результат збігається з результатом обчислення для одного рядка.
- `can_cast`, `type_class`: матриця перетворень на етапі компіляції, що розрізняє неявні, присвоювальні та явні перетворення.
- `FuncId`, `FUNC_BY_NAME`: реєстр вбудованих функцій із ідеальним хешуванням `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: визначення семантики спуску для TiKV із мемоїзацією спільних підвиразів `ExprIr`; складність — `O(V + E)`.
- `SchemaHint`, `ColumnHint`: статичні типи стовпців і параметрів, точність `numeric` і правила сортування тексту.

## Вбудовані функції

- Рядки: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; пошук підрядків базується на `memchr::memmem`.
- Регулярні вирази: лише користувацькі оператори регулярних виразів та функції `regexp_*` використовують `regex` і `fancy-regex`.
- Час і UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, а також `uuidv4` і `uuidv7`.
- JSONB: функції, що відповідають `->`, `->>`, `#>`, `#>>`, `@>` і `?`, реалізовані на основі `sonic-rs`.
- Математика та хешування: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` тощо.
- Вектори: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; мікроядра сумісні з `VectorFloat32` у TiKV.
- Перевірки переповнення та ділення на нуль для розширених цілих типів від `i8` до `u128` делеговані `anydb_int`.

## Спуск у TiKV

- `ExactPushable`: оператори з повністю еквівалентною семантикою, зокрема тризначна логіка, `IS NULL`, порівняння цілих і фіксованої довжини двійкових даних, `vec_l2_norm` та `vec_dims`.
- `GuardPushable`: можуть бути спущені лише після підтвердження умов на рівні виконання. Для операторів із числами з плаваючою крапкою операнди й результат мають бути скінченними; для ділення цілих чисел дільник не повинен бути нулем, а частка — не переповнюватися; для векторних відстаней накопичення `f32` не повинно переповнюватися; для косинусної відстані також потрібні ненульові вектори; для `numeric` точність не повинна перевищувати 38.
- `LocalOnly`: оператори й дані, які не можуть узгоджуватися з TiKV, зокрема перетворення чисел з плаваючою крапкою на цілі, необмежені або понад 38-розрядні значення `numeric`, регулярні вирази `~`/`~*`, сортування не за правилами C, `JSONB` та `INET`, а також літерали `Int128`/`Uint128`/`Uuid` і незамінені параметри, які компілятор TiPB не може реалізувати.

## Семантика

- Тризначна логіка: коротке замикання в `AND` і `OR`; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` працюють так само, як у PostgreSQL.
- Переповнення повертає код `22003`, ділення на нуль — `22012`.
- Фільтрація пакетів зберігає лише рядки з результатом `TRUE`; наявний вектор вибірки об'єднується побітово.
