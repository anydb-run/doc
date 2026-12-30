# anydb_partition

anydb의 선언적 파티션 계층.

`RANGE`, `LIST`, `HASH` 및 다중 하위 파티션이 동일한 파티션 디렉터리를 공유합니다. 각 파티션은 독립적인 `phys_table_id`를 가지므로 `DROP PARTITION`은 물리적 구간 하나만 소거하면 되며, 소요 시간은 과거 행 수와 무관합니다.

파티션 트림은 TiKV에서 아직 구현되지 않은 `TypePartitionTableScan`에 의존하지 않습니다. 플래너가 먼저 술어에 따라 트림한 후, 일치하는 파티션을 유계 동시성의 `Append`로 확장합니다. 범위 라우팅은 연속 경계 위의 이진 탐색이고, 목록 라우팅은 정규화된 튜플 탐색 한 번, 해시 라우팅은 모듈로 탐색 한 번입니다.

파티션 간 `UPDATE`에서 소스/대상 물리 테이블이 다를 경우 1단계 커밋을 금지하고, 단일 Percolator 트랜잭션을 통해 처리합니다. 매테리얼라이즈드 뷰 리프레시 및 CDC 증분 관리는 `anydb_ddl`를 참조하세요.

## 사용

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // 파티션 하나에 일치할 경우 스캔을 한 번만 발동하며, 수만 개 파티션에 일치하더라도 윈도우가 예산을 초과하지 않습니다.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## 인터페이스

### 파티션 디렉터리

- `SchemeCfg`, `PartitionScheme::new`: 파티션 키, 전략 및 루트 테이블 신원을 선언합니다. 생성 시 경계 너비, 유형 및 중복을 검증합니다.
- `PartitionMeta`: 파티션 이름, 로직 테이블 번호, 물리 테이블 번호, 선택적 `TierPolicy` 오버라이드 및 수명 주기 상태.
- `PartitionDirectory::route`: 각 계층의 파티션 키로 리프 파티션에 라우팅하며, `INSERT`/`UPDATE`에서 사용합니다.
- `PartitionDirectory::prune`: `PartPred`에 따라 트림하여 범위 순서로 정렬된 리프 목록을 반환합니다. `Detached` 파티션은 자동으로 제외됩니다.
- `PartitionDirectory::attach`, `create_default`: 새 파티션을 추가하기 전에 `DEFAULT` 파티션의 기존 행을 스캔하고, 새 경계나 명시적 파티션에 일치하면 거부합니다.
- `PartitionDirectory::set_tier_policy`: 파티션별로 테이블 수준 정책을 오버라이드합니다. `Hash` 파티션은 범위 기반 자동 티어링을 거부합니다.
- `begin_detach`, `poll_detach`, `drop_partition`: 2단계 디태치. 먼저 새 쓰기를 거부하고 해당 파티션 및 그 서브트리 내 모든 리프 물리 테이블의 기존 트랜잭션이 소진되기를 기다린 후, 해당 물리 테이블을 소거합니다. 실패 시 반복 호출이 가능합니다.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root`가 true이면 로직 테이블 번호는 루트 테이블을 사용하고, 물리 테이블 번호는 항상 리프 파티션을 가리킵니다.

### 팬아웃 및 정렬된 조기 종료

- `FanoutBudget`: `kv/flow`의 적응형 윈도우를 래프하며, `max_in_flight`가 단일 윈도우의 동시성 상한을 결정합니다.
- `AppendPlan::execute`: 윈도우 단위로 스캔을 제출하고, 호스트가 윈도우 내에서 동시 실행합니다. 윈도우 수는 파티션 수에 따라 선형적으로 증가하지만, 동시 진행 중인 스캔 수는 유계로 유지됩니다.
- `AppendPlan::execute_stream`: 페이지 하나를 완료할 때마다 호출자에게 전달하여 소비하게 하며, 이전 파티션 행은 보관하지 않습니다. 콜백이 `ControlFlow::Break`를 반환하면 즉시 중단하고 후속 파티션을 더 이상 스캔하지 않으며, 매 윈도우 시작 시 문장 예산을 확인합니다.
- `OrderedAppendPlan`: `ORDER BY`가 완전한 범위 파티션 키로 시작하고 잔여 필터 술어가 없을 경우, 파티션 순서대로 스캔하고 조기에 종료합니다. 기본 파티션, 비범위 전략 또는 정렬이 일치하지 않으면 자동으로 일반 `Append`로 회귀합니다. 짧은 페이지가 소진되지 않으면 호스트 위반으로 간주됩니다.

### 파티션 간 행 이동

- `MovePlan`: 소스/대상 경로, 두 계층의 파티션 키, 기존 행과 새 행 및 해당 인덱스 항목, 재검사가 필요한 고유성 제약.
- `move_row`: 기존 행을 잠그고 그 값이 계획된 기존 행과 일치하는지 검증한 후, 기존 행과 인덱스를 삭제합니다. 대상 경계와 고유성 제약을 검증한 후 새 행과 인덱스를 삽입하며, PostgreSQL 순서에 따라 `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` 및 `RETURNING`을 트리거합니다. `BEFORE UPDATE` 이벤트에는 OLD와 NEW 값이 모두 포함됩니다. 잠긴 값이 일치하지 않으면 `40001`을 반환하여 동시 수정된 행의 이동을 방지합니다.
- 소스/대상 물리 테이블이 다를 경우 `MoveTxnReq::forbid_one_pc`는 항상 true입니다. 백엔드는 1단계 커밋 시 여전히 오류를 반환합니다.
- `MoveHost`: 트랜잭션 내 잠금, 행 및 인덱스 읽기/쓰기, 고유성 탐지, 트리거 처리를 담당하는 `!Send` 호스트 역할.
