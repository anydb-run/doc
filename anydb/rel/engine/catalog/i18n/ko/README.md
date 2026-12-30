# anydb_catalog

anydb의 무제한 `u64` 디렉터리, 단일 트랙 `phys_table_id` 물리 레이아웃 및 밀리초 단위 무효화.

`OrgId -> DatabaseId -> SchemaId -> TableId` 4단계 네임스페이스에 상한이 없으며, 메타데이터는 `phys_table_id`가 `1..=1023`인 예약 시스템 테이블에 저장되고, 필요 시 단일 객체를 포인트 조회하며, 상주 메모리는 핫 테이블 수에만 비례한다.


## 사용

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

전역 식별자는 `anydb_autoid::SysIdAllocator`에서 통일적으로 할당하며, 디렉터리 레이어는 더 이상 로컬 할당기를 보유하지 않는다.

## 인터페이스

### 네임스페이스 및 시스템 테이블

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: `(org, database, schema, table)`로 포인트 조회 행을 조직한다.
- `SYS_META_OID`: `(org, database, oid) -> obj_key` 역방향 조회; `1..=16383`은 내장 부트스트랩 객체에 고정 배정되고, 사용자 객체는 `16384`부터 시작한다.
- CDC 메타데이터 구간은 `[SYS_META_DB, 64)`이며, 데이터베이스, 스키마, 객체, 역방향 OID, 역할 테이블 및 조직 시스템 테이블을 포함한다; `meta_stream_range`는 9바이트 테이블 접두사를 경계로 `_r` 행 공간과 `_i` 인덱스 공간을 동시에 커버한다.
- 조정 테이블은 `[64, 71]`에 위치: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; 고빈도 `SYS_SSI_EPOCH=72`. 이들은 모두 CDC 메타데이터 스트림에 진입하지 않는다.
- 비 CDC 시스템 구간 `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key`는 전체 구간을 커버하며, 키 인코딩/디코딩은 `org_id_be || db_id_be || ... || node_id`로 끝나고 락 없는 노드별 업데이트를 지원한다.
- `SYS_AUTOID`: 자동 증가 윈도우 수위, 키는 `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end`는 조직별 정리의 정확한 구간을 제공한다.
- `SYS_GC_LEASE`: Keyspace별 GC 조정자 리스. 소유자는 128비트 프로세스 고유 식별자이며, 만료 시간은 PD TSO 물리 밀리초를 사용; `Catalog::acquire_gc_lease`는 동일한 `start_ts`로 읽기, 만료 판정 및 CAS 쓰기를 수행하며, 레코드 부재 시 `Assertion::NotExist`를 따른다.
- `SYS_NODE_LEASE`: 노드 하트비트, 노드 번호, 리스 소유자, 적용된 스키마 버전 및 가장 오래된 활성 트랜잭션 `start_ts`를 기록.

모든 시스템 테이블은 `b't' || encode_i64(id) || b"_r"` 형식을 준수하며, TiKV 트랜잭션, Row v2 및 CDC를 직접 사용할 수 있다. 디렉터리와 자동 증가 레이어는 동일한 커밋 코어를 공유: 단일 리전이고 키 수가 상한을 초과하지 않으면 1단계 커밋을 시도; `already_committed_ts`에 도달하면 즉시 성공; 1단계 미결 시 읽기 전용으로 프라이머리 키 상태를 탐지; 2단계 진입 후 세컨더리 키에 롤백을 더 이상 발하지 않는다.

### 단일 트랙 `phys_table_id` 물리 레이아웃

- 물리 테이블, 스키마, 뷰, 시퀀스, OID, 행 번호, GIN 문서 번호, GC 작업 번호 및 DDL 작업 번호는 `anydb_autoid`의 무상태 단조 윈도우에서 통일적으로 할당되며, 모든 컴퓨트 노드가 동일한 수위 행을 공유한다.

### 캐시 및 무효화

- `BoundedLru`: `hio_slab::Slab` 슬롯 + 침입형 이중 연결 목록으로, 히트·삽입·폐기 모두 O(1); 슬롯 테이블과 인덱스는 필요에 따라 성장하며, 유휴 회수 시 트리밍하고 컨테이너를 해제한다.
- `CatalogCache`는 `Rc<TableMeta>`와 다이얼렉트 확장을 저장하며, 히트 시 제로 카피; `get_cached`는 공유 엔트리를 직접 반환.
- `CatalogInvalidation`: `u64` 다섯 개만 포함하는 `Copy` 메시지, `hio` 메쉬를 통해 코어 간 브로드캐스트 가능; `table_id == 0`은 전체 캐시 클리어를 의미하고 그 외는 대상 테이블만 폐기. `apply_invalidation`은 `&self`만 빌로우.
- `MetaStream::invalidation`: 9바이트 메타데이터 구간 내 CDC 이벤트를 무효화 메시지로 투영하고, 비메타데이터 키는 제로 할당으로 스킵.

### 메타데이터 모델

- `ColumnMeta`: `col_id >= 1`, `default_val`은 Row v2 제로 재작성 컬럼 추가를 지원하고, `attgenerated`는 일반·저장 생성·가상 생성 컬럼을 구별.
- `ConstraintMeta`：PostgreSQL 17+에서 1급 `NOT NULL` 제약(`contype = 'n'`)과 `conenforced`, `conperiod`를 지원합니다.
- `IndexMeta`：인덱스 표현식 바이트, `nulls_not_distinct`, `INCLUDE` 열, 온라인 상태를 저장합니다.
- `OrgMeta`：`timeout_ceiling`은 조직 최상위 권한이며, `max_conn`은 조직 연결 수를 제한(`0`은 무제한)하고, `require_tls`은 조직별로 TLS를 강제합니다.
- `DatabaseMeta`：데이터베이스 이름, 소유자, 정렬 정보 외에 `timeout_ceiling`과 `max_conn`을 추가하며, 쓰기 시 소속 조직보다 넓게 설정할 수 없습니다.
- `RoleMeta`：`(org_id, role_id)` 기준으로 저장하고, `(org_id, name)`으로 이름 인덱스를 구축합니다. `scope`, `allowed_db_id`, 로그인 및 DB 생성/역할 생성/감사/복제 플래그, `conn_limit`, `rolvaliduntil`, SCRAM 검증자, `timeout_ceiling`을 포함합니다. 서로 다른 조직은 각각 `app`, `readonly`와 같은 동명 역할을 가질 수 있습니다.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：쓰기 시 자식 계층이 조직보다 넓지 않은지 검증하며, 초과 시 SQLSTATE `42501`을 반환하고, 동일 조직 내 동명 역할은 `42710`을 반환합니다. 생성 및 이름 변경은 부재 단언으로 이름 인덱스 유일성을 보장하고, 삭제 및 이름 변경 시 이름 인덱스를 동기화하여 유지합니다.
- `TableMeta.tier_policy`：콜드/핫 계층화 및 쓰기 전략, 기본값은 `HOT_ONLY`.
- `DatabaseMeta`：`db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`을 보완합니다.
- 인코딩은 정규화된 컴팩트 포맷이 하나만 존재합니다. 고정된 핵심 필드 뒤에 선택적 다이얼렉트 TLV 트레일을 연결합니다. 배열 열은 구체적인 `*Array`와 `AnyArray + elem_type` 두 가지 표현을 동시에 유지하며, `elem_type`은 손실 없는 왕복을 보장합니다.
- 모든 복합 쓰기 연동작은 동일한 `start_ts` 내에서 읽기 검증과 사전 쓰기를 완료합니다. `register_table`은 쓰기 전 관찰된 만료 워터마크를 기록하고, 커밋 후 신선도에 따라 캐시를 갱신합니다.
