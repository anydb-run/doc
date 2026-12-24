# anydb_fts

anydb의 세 가지 2차 기능: 전체 텍스트 검색, 행 수준 보안 및 클러스터 이벤트 알림.

세 하위 시스템은 서로 독립적이며 모두 단일 코어 소유권으로 설계되었습니다. 세션, 실행 계획 캐시 및 스토리지 핸들은 스레드 간에 공유되지 않으며, 코어 간에는 `hio_mesh`를 통해서만 메시지를 전달합니다.

## 전체 텍스트 검색

`TsVector`는 사전순으로 정렬된 토큰, 위치 및 가중치를 저장합니다. `TsQuery`는 `&`, `|`, `!` 및 `<->` 위치 구문을 지원합니다.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

영어 구성에서는 불용어를 제외하지만 위치 카운팅은 계속 진행되므로 불용어를 가로지르는 구문 간격이 PostgreSQL과 일치합니다. 분절은 ASCII 소문자 변환만 수행하며, 다중 바이트 문자는 원본 바이트 그대로 유지합니다.

역색인은 전체 posting list를 하나의 키에 넣지 않습니다. 모든 행은 `t{phys}_i{idx}{scope}` 접두사를 공유하며, `ShardedGin::with_prefix`를 사용하면 비 SQL 엔진이 `v{org}{db}V{ver}` 로직 접두사로 변경할 수 있습니다.

- `\x00 || 토큰 || \x01 || u48 샤드`: 압축된 샤드로, 값은 `roaring::RoaringBitmap`이며 각 샤드는 최대 `2^16`개의 문서 오프셋을 가집니다.
- `\x02 || doc_id`: 문서에서 핸들로 가는 압축된 행. `\x03 || 유형 || 핸들`: 핸들에서 문서 번호로 가는 정보.
- `\x04 || 토큰 || \x01 || doc_id`: 온라인 쓰기 시의 `+1` / `-1` 증분.
- `\x06 || doc_id`: 전체 `tsvector`로, 구문 또는 정렬 정확도 검증 시에만 읽습니다.
- `\x07 || doc_id`: BM25 통계 행으로, 문서 길이와 각 토큰의 빈도를 인코딩하여 정렬 시 전체 벡터를 다시 읽을 필요가 없습니다.

문서 번호는 `anydb_autoid`의 `GinDoc` 시퀀스에 의해 할당되며, 재시작, 삭제, 압축 시에도 되돌아가지 않습니다.

불리언 평가는 먼저 쿼리를 후위 표현식으로 컴파일한 다음 반복 실행하며, 각 노드마다 boxing된 future를 생성하지 않습니다. `Not`은 스트리밍 방식으로 문서 행의 여집합을 스캔하므로 모든 문서를 먼저 물질화할 필요가 없습니다. `And`의 부정 항은 이전 항의 결과에서 직접 차감합니다. 구문 부정 및 가중치 부정은 여전히 위치 또는 가중치에 따라 정밀하게 검증해야 하므로 전체 후보 집합을 유지하고, 테이블 조회 검증을 통해 좁힙니다. 테이블 조회 검증은 `SCAN_PAGE`에 따라 페이지 단위로 벡터와 핸들을 읽으므로, 광범위한 쿼리 시 모든 벡터가 동시에 상주하지 않습니다.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

운영 환경에서는 `TiKvGinStore`를 사용하여 `GinStore`를 현재 `SqlTxn`에 바인딩합니다. 모든 읽기/쓰기 메서드는 먼저 호출자의 `TimeoutBudget`을 확인하고 적용하며, 예산이 만료되면 일괄 요청을 보내기 전에 `Error::Timeout`을 반환합니다. `GinStore`의 나머지 구현은 임베딩 및 테스트에 사용할 수 있습니다.

## 행 수준 보안

`RlsPolicy`는 `pg_policy`의 한 행에 해당합니다. `RlsPlanner::compile`은 하나의 `RlsRequest`를 `using`, `check`, 보안 장벽 및 실행 계획 캐시 키로 컴파일합니다.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

조합 규칙은 PostgreSQL과 일치합니다. `PERMISSIVE` 정책은 먼저 `OR`을 수행하고, `RESTRICTIVE` 정책은 `AND`를 수행하며, 두 그룹 간에는 `AND`가 적용됩니다. 적용 가능한 완화 정책이 없을 경우 기본적으로 거부됩니다. 정책의 `role_li`가 비어 있으면 `PUBLIC`을 의미합니다.

`WITH CHECK`는 `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` 및 `COPY FROM`에 적용됩니다. 업데이트 문에 `WITH CHECK`가 지정되지 않은 경우 `USING`으로 되돌아갑니다. 검증 실패 시 `Error::RlsViolation`을 반환하며 SQLSTATE는 `42501`입니다. 오류 보고 시에는 `USING`에만 참여했거나 `SELECT`에만 사용된 정책이 아닌, `WITH CHECK` 표현식에 실제로 기여한 첫 번째 정책을 보고합니다.

`LEAKPROOF` 장벽은 정책 술어를 두 부분으로 분할합니다.

- `barrier.pushdown`은 leakproof 표현식만 포함하며, 스토리지나 인덱스로 안전하게 하향 밀어넣을 수 있습니다.
- `barrier.local`은 나머지 표현식을 포함하며, 장벽 위에서 반드시 평가되어야 합니다.

사용자가 제공한 비 leakproof 조건은 결코 정책 술어보다 먼저 실행되지 않으므로, `1 / (secret - 10)`은 정책에 의해 숨겨진 행을 볼 수 없습니다. `AND`는 항별로 분할되며, `OR` 중 하나라도 비 leakproof 분기가 있으면 전체 `OR`이 로컬에 유지됩니다.


실행 계획 캐시 키 `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }`에는 뷰 보안 컨텍스트를 해석한 후의 유효한 역할과 술어에 고정된 모드 A의 스코프가 포함됩니다. `SECURITY DEFINER` 뷰는 소유자 역할에 따라 정책을 일치시키며, `SecurityMode::definer`를 통해 소유자의 `bypass_rls`/`is_owner` 플래그를 명시적으로 전달합니다. 따라서 `BYPASSRLS` 또는 테이블 소유자 권한을 가진 호출자라도 해당 함수의 권한을 상승시킬 수 없습니다. `SECURITY INVOKER`는 호출자 자신의 플래그를 사용합니다.

`INSERT ... ON CONFLICT DO UPDATE` 및 `MERGE` 문은 하나의 문장으로 여러 분기를 실행할 수 있습니다. `RlsPlan::branch_check_li`와 `branch_using_li`는 각 동작마다 독립적인 술어를 유지합니다. `enforce_branch`와 `visible_branch`는 실제로 실행된 분기만 검증하며, `enforce`는 모든 분기의 보수적인 `AND`를 유지합니다.

`FilterPlan::barrier`는 정책 술어와 사용자 조건이 결합된 후에도 여전히 장벽이 필요한지를 나타냅니다. 정책이 모두 leakproof이더라도 사용자 조건이 leakproof하지 않으면 이 플래그는 여전히 true가 됩니다.

## 클러스터 알림

`NotifyBuffer`는 트랜잭션 내에서 `NOTIFY`를 일시적으로 저장합니다.

- 페이로드 최대 8000바이트, 채널명 최대 63바이트.
- 동일한 트랜잭션 내의 `(채널, 페이로드)`는 중복 제거됩니다.
- `SAVEPOINT`는 깊이를 기록하며, `RELEASE`는 내부 계층의 알림을 상위 계층으로 병합하고, `ROLLBACK TO`는 내부 계층만 폐기합니다.
- 호출 측에서 `COMMIT`을 수행할 때만 `commit_buffer`가 생존 알림을 동일한 트랜잭션의 `MutationOverlay`에 기록합니다.

`SYS_NOTIFY_LOG`의 키는 다음과 같습니다:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

모든 스캔 및 GC는 `(org_id, database_id)` 접두사부터 시작하며 조직 간에는 참조할 수 없습니다. 시간 버킷은 TSO 물리 밀리초 기준 60초 단위로 분할되며, GC는 전체 버킷만 삭제하고 현재 버킷에는 관여하지 않습니다.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub`는 생성 시 시작 `now_tso`를 받아 해당 타임스탬프부터 구독하며, 그 이전의 이력은 재생하지 않습니다. `poll`은 매번 해당 수위부터 다시 스캔하고 영속화 키 기준으로 중복을 제거합니다. 키는 `start_ts` 순서로 정렬되지만, 트랜잭션은 커밋 순서대로 표시되므로 키 순서를 수위로 사용하면 늦게 커밋된 장기 트랜잭션이 영구적으로 건너뛰어집니다. 중복 제거 집합이 바로 이 정확성을 보장하는 대가입니다. `advance_since_ts`는 수위를 GC 안전 커밋 경계까지 밀어 올리고 경계 이하의 모든 키를 정리하여 장기 구독 시 집합 크기를 유계로 유지합니다.

`poll`은 `'A'` 프레임을 대상 세션 큐에 넣고, `WakeMatrix`의 `CoreWakeGate`를 통해 해당 Worker Core를 깨웁니다. 실행 중인 코어는 시스템 콜을 발생시키지 않으며, 수면 엣지에서만 실제로 깨어납니다. `drain_core_frame_li`는 한 코어의 모든 전송 대기 프레임을 Infra Core에 전달하여 mesh를 통해 전송하게 합니다. 최종적으로 `SessionNotifyQueue`는 Worker Core가 직접 보유하며 `ready_for_query`를 호출하여 해제합니다.

각 세션의 프레임은 `ReadyForQuery('I')` 경계에서만 전송됩니다. `T` 또는 `E` 경계에서는 계속 캐시되므로, 알림이 여러 `DataRow` 중간에 끼어들지 않습니다.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## 사용 제약

- 인덱스 하나, 채널 구독 집합 하나는 코어 하나 소유이며, 작성자는 메모리를 공유하지 않고 코어 간 전달은 `hio_mesh`를 통해 이루어집니다.
- 문서 위치는 `u16`을 사용하며, 단일 문서로 16383개 토큰 위치를 표현할 수 있습니다.
- 분할은 ASCII 대소문자만 통합하며, 분할기는 어간 추출을 수행하지 않고 `english` 구성은 불용어만 필터링합니다.
- 위치 구문의 피연산자는 토큰 또는 구문 체인이어야 하며, 불리언 하위 표현식이 `<->`에 참여할 경우 위치 범위를 제공할 수 없습니다.
- `NotifyHub`는 Hub 수준 수위별로 구독하며, 키 중복 제거를 통해 늦게 커밋된 트랜잭션이 누락되지 않도록 보장합니다. 영속화 로그 자체는 커밋 순서 큐가 아닙니다.
- `drain_core_frame_li`는 코어 간 인수인계 지점입니다. 프레임은 Hub 매핑을 떠나 mesh를 통해 해당 세션을 소유한 Worker에 도달합니다.
- GC는 전체 시간 버킷을 단위로 수행하며, 현재 버킷은 미리 정리되지 않습니다.

## 테스트

`engine/fts/tests/`에서 다음을 다룹니다:

- 샤드 간 빈출 단어 교집합 및 압축 병합. 테스트는 샤드 경계 이전부터 문서 번호를 할당하여 자동 병합, 수동 증분 비우기, 그리고 병합 전후의 매칭 집합 일관성을 검증합니다;
- 구문 `<->` 및 거리 `<N>`, 톰스톤 및 재건;
- RLS 느슨/엄격 조합, 기본 거부, `WITH CHECK`의 `42501`, ON CONFLICT/`MERGE` 분기 검증, `LEAKPROOF` 배리어, 패턴 A 스코프 및 실행 계획 캐시 키;
- 알림 중복 제거, `SAVEPOINT` 롤백, 커밋/롤백 시 로그 기록, 조직 및 데이터베이스 격리, 시작 시 이력 비재생, 늦게 커밋된 트랜잭션, 코어 간 프레임 인수인계, 수면 코어 깨우기, `ReadyForQuery('I')` 프레임 경계.
