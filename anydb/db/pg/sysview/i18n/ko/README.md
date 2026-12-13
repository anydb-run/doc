# anydb_sysview

PostgreSQL 19의 가상 시스템 디렉터리: `pg_catalog`과 `information_schema`를 실시간으로 합성하며, 디스크에 기록하거나, 복제하거나, 동기화를 기다리지 않습니다.

다중 테넌트 환경에서 시스템 테이블 팽창 문제를 해결합니다. 테이블이 백만 개 있어도 물리적 디렉터리에 백만 개의 행이 생성되지 않으며, 클라이언트가 보는 객체는 항상 현재 디렉터리와 일치합니다.

## 스캔

`VirtualSysTableScan`은 블록 단위로 행을 스트리밍 출력합니다. 열거 시 메모리 사용량이 일정하게 유지됩니다. 술어 `oid = X`, `attrelid = X` 또는 `(relnamespace, relname)`은 `SYS_META_OID` 단일 조회로 파싱되며, 네임스페이스 전체를 순회하지 않습니다.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth`의 `RoleScope`가 물리적 가시 범위를 결정합니다. 데이터베이스 수준 역할은 현재 데이터베이스만 읽을 수 있고, 테넌트 관리자는 테넌트 전체를 읽을 수 있으며, 클러스터 슈퍼사용자는 테넌트를 넘나들 수 있습니다. 테넌트 간 격리는 SQL `WHERE`에 의존하지 않습니다.

정적 딕셔너리는 컴파일 시점에 생성됩니다. `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` 등이 포함되며, 조회 시 힙 메모리를 할당하지 않습니다.

## 디렉터리 커버리지

- 핵심 디렉터리에는 PG 17/18/19의 열 진화 사항이 포함됩니다. `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`(테이블의 행 보안 스위치 반영), `pg_attribute.attgenerated` 및 암시적 `tableoid`, `xmin` 등이 있습니다.
- 시퀀스, 제약 조건, 기본값, 정책 및 트리거의 OID는 동일한 스냅샷 수준 할당 테이블에서 고정된 순서로 생성됩니다. FNV-1a 시드와 선형 탐색을 사용하며, 기존에 저장된 OID를 먼저 보존하여 여러 객체의 OID가 중복되지 않도록 보장합니다.
- `pg_roles`, `pg_user`, `pg_authid` 및 `pg_db_role_setting`은 테넌트 역할 디렉터리에서 합성됩니다. 연결 제한, 유효 기간 및 권한 플래그는 역할 메타데이터에서 가져오며, 데이터베이스와 역할의 시간 초과 한도는 각각 설정 행으로 투영됩니다. 소스에서 역할 메타데이터가 제공되지 않으면 세션 자체의 역할로 대체됩니다.
- `pg_database.datconnlimit`은 데이터베이스의 연결 제한을 반영하며, `0`(상속/제한 없음)은 `-1`로 매핑됩니다.
- 모니터링 뷰는 pgAdmin 4 대시보드와 객체 트리를 덮어씁니다. `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` 등이 포함됩니다. `rolbypassrls`는 역할의 실제 `BYPASSRLS` 속성을 반영하며, 슈퍼사용자의 경우 `true`로 대체됩니다.
- `information_schema` 전체 세트: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` 등이 포함됩니다.
- `pg_trigger`는 외래 키를 기반으로 내부 트리거 행을 생성하고, `pg_policy`/`pg_policies`는 정책 명령, 완화 또는 제한 모드 및 역할 목록을 투영하며, `pg_policies.schemaname`은 테이블이 속한 스키마에서 파싱됩니다. `information_schema.triggers`와 `information_schema.sequences`는 테이블 및 시퀀스 디렉터리에서 실시간으로 합성됩니다.

## 과금 뷰

`pg_stat_tenant_usage`(9001)부터 `pg_billing_current`(9005)까지의 뷰는 읽기 전용 가상 뷰이며, 테넌트당 저장 공간을 전혀 사용하지 않습니다.

`storage_byte_sec`은 `u128`과 지연 이전을 사용합니다. 유휴 데이터베이스는 빈 버킷을 기록하지 않으며, 읽을 때는 현재 논리 크기에 경과된 초를 곱합니다. `pg_stat_tenant_usage`는 동일한 테넌트의 모든 가시적 데이터베이스를 한 행으로 집계합니다. `pg_billing_current`의 `storage_gb_month`와 `storage_gib_month` 역시 이전된 바이트-초를 기반으로 계산됩니다.

## 시스템 함수

`SysFuncEval`은 `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` 및 권한과 설명 관련 함수 등을 평가합니다. 트리거, 규칙 및 파티션 설명자는 `MetaSource`의 선택적 메서드를 통해 OID로 조회하며, 인덱스 및 제약 조건 조회는 세션의 가시적 범위(테넌트 관리자 및 클러스터 슈퍼사용자는 데이터베이스를 넘나들 수 있음)를 포함합니다. 해당 정보가 없으면 '찾을 수 없음' 오류를 반환합니다. `pg_get_viewdef`는 뷰 OID도 인자로 받을 수 있으며, `pg_database_size`는 현재 가시적 데이터베이스에서 크기를 조회하고 인덱스 바이트까지 포함합니다. `set_config`로 적용된 변경 사항은 동일한 세션 내에서 반영됩니다.
