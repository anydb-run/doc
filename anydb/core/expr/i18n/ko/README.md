# anydb_expr

anydb의 순수 계산 스칼라 표현식 커널입니다.

표현식은 `ExprIr`의 플랫 슬라이스로 컴파일됩니다. 동일한 IR은 제로 할당 단일 행 평가와 `fearless_simd` 기반 열 기반 마이크로 배치 평가를 모두 구동합니다. 내장 함수는 일반적인 PostgreSQL 19 스칼라, 확장 정수, JSONB를 지원합니다.

파서, 카탈로그, 저장 엔진에 대한 의존성이 없으며 데이터베이스 연결 없이 오프라인으로 실행할 수 있습니다.

## 사용법

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// 상수 표현식: 2 + 3, 읽기 전용 세그먼트에 직접 위치합니다.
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

// 열 기반 평가: 동일한 IR이 마이크로 배치를 필터링하고 선택 벡터를 업데이트합니다.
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

기본적으로 다이얼렉트 기능은 활성화되지 않으며, 다이얼렉트 중립 스칼라 커널과 PostgreSQL 의미론만 컴파일됩니다.

- `pg`: PostgreSQL 의미론 및 푸시다운 결정.
- `mariadb`: MariaDB 산술, `ENUM`/`SET`, `YEAR`, 벡터 텍스트 변환, JSON, `MATCH AGAINST` 모듈.
- `oracle`: `NVL`, `DECODE`, `TO_CHAR`, 날짜 및 정규 표현식 분

각 업스트림 크레이트는 실제로 평가하는 다이얼렉트만 활성화하므로, Valkey 및 제어 평면 빌드는 SQL 다이얼렉트 표현식을 컴파일하지 않습니다.

## 인터페이스

- `ExprIr`, `ExprId`, `ExprNode`: 노드와 인수가 두 개의 별도 슬라이스에 저장되는 플랫한 표현식 트리로, `'static const` 상수 및 컴파일 타임 폴딩을 지원합니다.
- `EvalCtx`, `eval_row`: 고정된 스택 프레임에서 반복적으로 실행되는 단일 행 평가로, 산술 및 비교 연산 시 할당이 발생하지 않습니다.
- `eval_batch`, `eval_batch_project`: 열 기반 마이크로 배치 평가로, 필터링 및 `int4` 산술 프로젝션은 SIMD를 사용하고 `SelVec`을 업데이트하며 단일 행 평가와 일치하는 결과를 생성합니다.
- `can_cast`, `type_class`: 암시적, 할당 및 명시적 캐스트를 구별하는 컴파일 타임 캐스트 행렬입니다.
- `FuncId`, `FUNC_BY_NAME`: `phf` 퍼펙트 해싱을 사용하는 내장 함수 레지스트리입니다.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV 푸시다운 의미론 결정 로직으로, `ExprIr` 내의 공통 하위 표현식에 대해 `O(V + E)` 복잡도로 메모이제이션됩니다.
- `SchemaHint`, `ColumnHint`: 열 및 매개변수에 대한 정적 타입, `numeric` 정밀도 및 텍스트 정렬 규칙입니다.

## 내장 함수

- 문자열: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; 부분 문자열 검색은 `memchr::memmem`을 기반으로 합니다.
- 정규 표현식: 사용자 정의 regex 연산자 및 `regexp_*` 함수만 `regex`와 `fancy-regex`를 사용합니다.
- 시간 및 UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`과 `uuidv4`, `uuidv7`입니다.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`에 해당하는 함수들로, `sonic-rs`를 기반으로 합니다.
- 수학 및 해싱: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` 등.
- 벡터: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; 마이크로 커널은 TiKV의 `VectorFloat32`와 일치합니다.
- 확장 정수(`i8`부터 `u128`까지)에 대한 오버플로우 및 0 나누기 검사는 `anydb_int`에 위임됩니다.

## TiKV 푸시다운

- `ExactPushable`: 3값 논리, `IS NULL`, 정수 및 고정 길이 바이너리 비교, `vec_l2_norm`, `vec_dims`를 포함하여 의미론이 TiKV와 완전히 동일한 연산자입니다.
- `GuardPushable`: 실행 계층이 요구 조건을 충족함을 증명해야만 푸시 가능한 연산자입니다. 부동소수점 연산자는 피연산자와 결과가 유한해야 하며, 정수 나눗셈은 0이 아닌 제수와 오버플로우되지 않는 몫이 필요합니다. 벡터 거리 연산자는 `f32` 누적값이 오버플로우되지 않아야 하고, 코사인 거리는 추가로 0이 아닌 벡터를 요구합니다. `numeric`은 38자리를 초과하지 않는 정밀도를 요구합니다.
- `LocalOnly`: TiKV와 일관성을 유지할 수 없는 연산자입니다. 부동소수점-정수 변환, 무제한 또는 >38자리의 `numeric` 값, 정규식 `~`/`~*`, 비-C 정렬, `JSONB`, `INET` 및 TiPB 컴파일러가 출력할 수 없는 `Int128`/`Uint128`/`Uuid` 리터럴과 대체되지 않은 매개변수가 이에 해당합니다.

## 의미론

- 삼값 논리: `AND`와 `OR`은 단락 평가를 수행합니다. `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF`는 PostgreSQL 의미론을 따릅니다.
- 오버플로우는 `22003`을 반환하며, 0으로 나누기는 `22012`를 반환합니다.
- 배치 필터링은 결과가 `TRUE`인 행만 유지하고, 기존 선택 벡터는 비트 단위로 교집합을 취합니다.
