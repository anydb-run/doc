# anydb_expr

anydb의 순수 계산 스칼라 표현식 커널.

표현식은 플랫 슬라이스 `ExprIr`로 컴파일되며, 동일한 IR이 할당 없는 단일 행 평가와 `fearless_simd` 기반 컬럼 마이크로배치 평가를 동시에 구동합니다. 내장 함수는 PostgreSQL 19의 일반적인 스칼라, 확장 정수 및 JSONB를 지원합니다.

파서, 디렉터리, 스토리지 엔진에 의존하지 않으므로 데이터베이스 연결 없이 오프라인에서 실행할 수 있습니다.

## 사용

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 상수 표현식: 2 + 3, 읽기 전용 영역에 직접 상주합니다.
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

// 상수 접힘은 컴파일 시점에 완료됩니다.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// 단일 행 평가: 컬럼 값은 평가 컨텍스트에서 제공합니다.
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

// 컬럼 기반 평가: 동일한 IR로 마이크로배치를 필터링하고 선택 벡터를 업데이트합니다.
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

전체 예시는 `examples/expr.rs`를 참조하세요.

## 기능

기본적으로 어떤 방언 기능도 활성화되지 않으며, 방언과 무관한 스칼라 커널과 PostgreSQL 의미론만 컴파일됩니다.

- `pg`: PostgreSQL 의미론 및 푸시다운 판정.
- `mariadb`: MariaDB 산술, `ENUM`/`SET`, `YEAR`, 벡터 텍스트 변환, JSON 및 `MATCH AGAINST` 모듈.
- `oracle`: Oracle 전용 함수. `NVL`, `DECODE`, `TO_CHAR`, 날짜 및 정규식 분기를 포함합니다.

각 상위 crate는 실제로 평가하는 방언만 활성화하므로, Valkey와 제어면 빌드는 SQL 방언 표현식을 컴파일하지 않습니다.

## 인터페이스

- `ExprIr`, `ExprId`, `ExprNode`: 플랫 표현식 트리. 노드와 매개변수를 두 개의 슬라이스로 분리하며, `'static const` 상수와 컴파일 시점 접힘을 지원합니다.
- `EvalCtx`, `eval_row`: 단일 행 평가. 고정 스택 프레임을 사용해 반복 실행하며, 산술 및 비교 시 할당이 발생하지 않습니다.
- `eval_batch`, `eval_batch_project`: 컬럼 기반 마이크로배치 평가. 필터링과 `int4` 산술 프로젝션은 SIMD를 사용하고 `SelVec`을 업데이트하며, 결과는 단일 행 평가와 일치합니다.
- `can_cast`, `type_class`: 컴파일 시점 변환 매트릭스. 암시적, 할당, 명시적 변환을 구분합니다.
- `FuncId`, `FUNC_BY_NAME`: `phf` 완벽 해시를 사용한 내장 함수 등록표.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV 푸시다운 의미론 판정. `ExprIr`의 공통 부분 표현식으로 메모이제이션하며, 복잡도는 `O(V + E)`입니다.
- `SchemaHint`, `ColumnHint`: 컬럼과 매개변수의 정적 타입, `numeric` 정밀도 및 텍스트 정렬 규칙.

## 내장 함수

- 문자열: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`. 부분 문자열 검색은 `memchr::memmem`을 기반으로 합니다.
- 정규식: 사용자 정규식 연산자와 `regexp_*` 함수만 `regex`와 `fancy-regex`를 사용합니다.
- 시간 및 UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` 및 `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`에 해당하는 함수. `sonic-rs`를 기반으로 합니다.
- 수학 및 해시: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` 등.
- 벡터: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`. 마이크로코어 및 TiKV의 `VectorFloat32`와 일치합니다.
- `i8`부터 `u128`까지의 확장 정수 오버플로우 및 0 나누기 검사는 `anydb_int`에 위임합니다.

## TiKV 푸시다운

- `ExactPushable`: 3값 논리, `IS NULL`, 정수 및 고정 길이 바이너리 비교, `vec_l2_norm` 및 `vec_dims` 등 의미론이 완전히 동일한 연산자.
- `GuardPushable`: 실행 계층에서 조건을 증명해야만 푸시다운할 수 있습니다. 부동소수점 연산자는 피연산자와 결과가 유한해야 합니다. 정수 나눗셈은 제수가 0이 아니고 몫이 오버플로우되지 않아야 합니다. 벡터 거리는 `f32` 누적 시 오버플로우가 없어야 합니다. 코사인 거리는 0이 아닌 벡터여야 합니다. `numeric`은 정밀도가 38을 초과하지 않아야 합니다.
- `LocalOnly`: 부동소수점을 정수로 변환하거나, 경계가 없거나 38비트를 초과하는 `numeric`, 정규식 `~`/`~*`, C 정렬 규칙이 아닌 경우, `JSONB` 및 `INET` 등 TiKV와 일관성을 유지할 수 없는 연산자. 또한 TiPB 컴파일러가 처리할 수 없는 `Int128`/`Uint128`/`Uuid` 리터럴 및 대체되지 않은 매개변수.

## 의미론

- 3값 논리: `AND`, `OR`은 단락 평가. `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF`는 PostgreSQL과 일치합니다.
- 오버플로우는 `22003`을, 0 나누기는 `22012`를 반환합니다.
- 배치 필터링 시 결과가 `TRUE`인 행만 유지하며, 기존 선택 벡터는 비트 단위 교집합을 수행합니다.
