# anydb_expr

anydb의 순수 계산 스칼라 표현식 커널입니다.

표현식은 `ExprIr`의 플랫 슬라이스로 컴파일됩니다. 동일한 중간 표현은 제로 할당 단일 행 평가와 `fearless_simd` 기반의 열 기반 마이크로 배치 평가를 모두 구동합니다. 내장 함수는 일반적인 PostgreSQL 19 스칼라, 확장 정수 및 JSONB를 포함합니다.

파서, 디렉터리 또는 스토리지 엔진에 의존하지 않으므로 데이터베이스 연결 없이 오프라인으로 실행할 수 있습니다.

## 사용법

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 상수 표현식: 2 + 3. 읽기 전용 섹션에 직접 상주합니다.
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

// 상수 접기는 컴파일 시에 완료됩니다.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 단일 행 평가: 열 값은 평가 컨텍스트에 의해 제공됩니다.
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

// 열 기반 평가: 동일한 중간 표현으로 마이크로 배치를 필터링하고 선택 벡터를 업데이트합니다.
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

전체 예시는 `examples/expr.rs`를 참조하십시오.

## 기능

기본적으로 어떤 방언 기능도 활성화되지 않으며, 방언과 무관한 스칼라 커널 및 PostgreSQL 의미론만 컴파일됩니다.

- `pg`: PostgreSQL 의미론 및 푸시다운 판정.
- `mariadb`: MariaDB 산술, `ENUM`/`SET`, `YEAR`, 벡터 텍스트 변환, JSON 및 `MATCH AGAINST` 모듈.
- `oracle`: Oracle 전용 함수. `NVL`, `DECODE`, `TO_CHAR`, 날짜 및 정규 표현식 분기를 포함합니다.

각 업스트림 crate는 실제로 평가하는 방언만 활성화합니다. 따라서 Valkey 및 제어 평면 빌드는 SQL 방언 표현식을 컴파일하지 않습니다.

## 인터페이스

- `ExprIr`, `ExprId`, `ExprNode`: 노드와 매개변수가 두 개의 독립적인 슬라이스에 저장되는 플랫한 표현식 트리입니다. `'static const` 상수 및 컴파일 시 접기를 지원합니다.
- `EvalCtx`, `eval_row`: 고정된 스택 프레임 위에서 반복적으로 실행되는 단일 행 평가입니다. 산술 및 비교 연산은 메모리를 할당하지 않습니다.
- `eval_batch`, `eval_batch_project`: 열 기반 마이크로 배치 평가입니다. 필터링 및 `int4` 산술 투영에는 SIMD를 사용하며, `SelVec`을 업데이트하고 단일 행 평가와 일치하는 결과를 생성합니다.
- `can_cast`, `type_class`: 암시적 변환, 할당 변환 및 명시적 변환을 구별하는 컴파일 시 변환 행렬입니다.
- `FuncId`, `FUNC_BY_NAME`: `phf` 퍼펙트 해시를 사용하는 내장 함수 등록부입니다.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV 푸시다운 의미론 판정기입니다. `ExprIr`의 공통 부분 표현식에 대해 메모화하며, 복잡도는 `O(V + E)`입니다.
- `SchemaHint`, `ColumnHint`: 열 및 매개변수의 정적 타입, `numeric` 정밀도 및 텍스트 정렬 규칙입니다.

## 내장 함수

- 문자열: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`. 부분 문자열 검색은 `memchr::memmem`을 지원합니다.
- 정규 표현식: 사용자 정의 regex 연산자 및 `regexp_*` 함수만 `regex`와 `fancy-regex`를 사용합니다.
- 시간 및 UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` 및 `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`에 해당하는 함수. `sonic-rs`를 지원합니다.
- 수학 및 해시: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` 등.
- 벡터: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`. 마이크로 커널은 TiKV의 `VectorFloat32`와 일치합니다.
- `i8`부터 `u128`까지의 확장 정수에 대한 오버플로우 및 0으로 나누기 검사는 `anydb_int`에 위임됩니다.

## TiKV 푸시다운

- `ExactPushable`: TiKV와 의미론적으로 완전히 동일한 연산자. 삼값 논리, `IS NULL`, 정수 및 고정 길이 바이너리 비교, `vec_l2_norm`, `vec_dims`를 포함합니다.
- `GuardPushable`: 실행 계층에서 필요한 조건이 충족됨이 증명된 경우에만 푸시다운할 수 있습니다. 부동 소수점 연산자는 피연산자와 결과가 모두 유한해야 합니다. 정수 나눗셈은 제수가 0이 아니고 몫이 오버플로우되지 않아야 합니다. 벡터 거리 연산자는 `f32` 누적 값이 오버플로우되지 않아야 합니다. 코사인 거리는 벡터가 0이 아니어야 합니다. `numeric`는 정밀도가 38비를 초과하지 않아야 합니다.
- `LocalOnly`: TiKV와 의미론적으로 일치할 수 없는 연산자. 부동 소수점을 정수로 변환, 경계가 없거나 38비를 초과하는 `numeric` 값, 정규 표현식 `~`/`~*`, C 정렬 규칙이 아닌 경우, `JSONB` 및 `INET`, 그리고 TiPB 컴파일러가 생성할 수 없는 `Int128`/`Uint128`/`Uuid` 리터럴 및 대체되지 않은 매개변수 등이 포함됩니다.

## 의미론

- 삼값 논리: `AND`와 `OR`은 단락 평가를 지원합니다. `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF`는 PostgreSQL 의미론을 따릅니다.
- 오버플로우는 `22003`을 반환하고, 0으로 나누기는 `22012`를 반환합니다.
- 배치 필터링은 결과가 `TRUE`인 행만 유지하며, 기존 선택 벡터는 비트 단위 AND 연산을 수행합니다.
