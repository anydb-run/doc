# anydb_pg_repl

표준 PostgreSQL 19와 TiKV 간의 양방향 논리 복제.

아웃바운드 방향은 TiKV CDC를 `pgoutput` v1–v4로 변환하며, 변경되지 않은 PostgreSQL 19 보조 인스턴스에서 `anydb`에 대해 직접 `CREATE SUBSCRIPTION`을 실행할 수 있습니다.

인바운드 방향은 표준 마스터 인스턴스의 데이터를 소비하고, 변경되지 않은 TOAST 열을 보존하며, 모든 쓰기 작업에 태그를 붙여 아웃바운드 CDC가 해당 쓰기를 마스터 인스턴스로 다시 반송하는 것을 방지합니다.

## 아웃바운드

`LsnTsoCodec`은 TiKV 커밋 타임스탬프 하나를 PostgreSQL 위치 세 개로 매핑합니다.

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

이 매핑은 TSO 하위 59비트에서 전순서를 구성합니다. 시작 시 `assert_commit_ts`로 윈도우를 벗어난 타임스탬프를 거부합니다.

`PrimaryKeepalive.wal_end`는 `(min_unflushed_commit_ts - 1) << 1`을 초과하지 않으며, 하트비트는 아직 보조 인스턴스에 전달되지 않은 트랜잭션을 확인하지 않습니다.

`ReplHandlerSpi`는 `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` 및 `START_REPLICATION ... LOGICAL`을 처리합니다. `systemid`는 `hash64(pd_cluster_id, keyspace_id)`를 사용하며 PD 식별자를 노출하지 않습니다.

`START_REPLICATION`의 `streaming`, `two_phase`, `messages` 옵션은 그대로 `StreamSetup`과 게시 스트림으로 전달됩니다. `streaming`은 `proto_version`이 최소 2여야 하며, `two_phase`는 최소 3이고 슬롯 생성 시 `two_phase`가 활성화되어 있어야 합니다. 그렇지 않으면 프로토콜 오류가 반환됩니다.

슬롯 상태는 `SYS_REPL_SLOT`에 기록되며, 임대 epoch는 단조 증가합니다. 획득, 확인, 해제는 모두 이미 읽은 행에 대한 compare-and-put 쓰기로 이루어지므로 두 worker가 동일한 epoch를 동시에 획득할 수 없습니다. 기존 worker는 `LeaseFenced`를 받게 되며 이미 확인된 위치를 덮어쓰지 않습니다. 매 `StandbyStatusUpdate` 시 `confirmed_commit_ts - 1`로 PD `SetGCBarrier`를 호출하여 GC Barrier를 설치하며, 식별자는 키스페이스 접두사가 붙은 `anydb_ks{id}_slot_{id}`입니다.

`SYS_REPL_SNAPSHOT`은 클러스터 수준에서 `SNAPSHOT 'export' | 'use' | 'nothing'` 기록을 저장하며, 어떤 코어의 `tablesync` worker든 동일한 `snapshot_ts`를 읽을 수 있습니다. 스냅샷을 내보낼 때는 PD 서비스 안전점도 등록하여 초기 `COPY` 완료 전에 GC에 의해 회수되는 것을 방지합니다.

## 프레임

`ResolvedHeap`은 데이터 스트림과 `SYS_META_OBJ` / `SYS_DDL_JOB` 이벤트를 `(commit_ts, start_ts)` 기준으로 하나의 순서로 병합합니다.

- 모드 A의 `TRUNCATE`는 자체 커밋 타임스탬프에서 `Truncate ('T')`를 발행하고, 문장의 `CASCADE` 및 `RESTART IDENTITY` 옵션 비트를 함께 전달하며, 은퇴한 기존 스코프를 등록하고 `old_scope_id`의 지연 삭제 키를 차단합니다.
- 확장 유형(`i8..u128`, `vector`)은 이를 참조하는 첫 번째 `Relation ('R')` 이전에 `Type ('Y')`를 전송합니다.
- `Relation`은 `0x01` 기본 키 플래그만 설정하며, `NOT NULL` 및 기본값은 보조 인스턴스 카탈로그에서 제공합니다.
- 콜드 미스된 `OldValue`는 `commit_ts - 1` 시점에 다시 조회합니다. 여전히 존재하지 않으면 오류를 발생시키며, 업데이트를 절대로 삽입으로 처리하지 않습니다.
- v4 중단 기록에는 24바이트의 `abort_lsn` / `abort_time`이 포함됩니다.
- 트랜잭션은 행별로 생성되며, 행 사이마다 전송 큐를 비웁니다. 단일 스트림은 최대 64 MiB(`ReplConfig::max_buffer_len`)까지 버퍼링합니다.

## 인바운드

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode`는 `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`을 허용합니다.

`PgReplSubscriber`는 `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, 초기 `COPY`, `START_REPLICATION ... (origin 'none', proto_version '4')`를 순차적으로 실행합니다. `applied_lsn`은 마지막으로 디스크에 기록된 커밋 위치를 제공하며, 호출 측에서 이를 영구 저장한 뒤 재연결 시 `resume_from`으로 전달할 수 있습니다.

`InboundState`는 수신된 메시지를 `InboundSink`에 적용합니다. `Origin`은 최신 업스트림 소스 위치를 기록하고 소비하며, `Message`는 소비되지만 상태를 변경하지 않고, `BeginPrepare`는 2단계 트랜잭션을 시작하고, `Prepare`는 `InboundSink::prepare`로 전달합니다. `'u'` 열을 만나면 먼저 TiKV 현재 행을 읽은 뒤 원값을 다시 쓰며, 절대로 `NULL`로 쓰지 않습니다.

디스크 기록 후크가 동시에 `session_replication_role = replica`를 받으면, 엔진은 모든 트랜잭션에 `REPL_INBOUND_SOURCE = 1` 태그를 붙여 아웃바운드 `filter_loop`와 함께 양방향 제로 루프를 형성합니다.

## 백엔드 경계

`ReplBackend`는 유일한 스토리지 계약입니다. 배포 계층은 키스페이스 클라이언트, 카탈로그 캐시, PD 클라이언트로 이를 구현합니다. `pg/repl`은 `pg/server` 아래에 위치하며 `pg/spi`에만 의존합니다.

`PgReplService`는 `ReplHandlerSpi`를 구현하며, 연결은 여전히 서버 측에서 유지합니다. 서버 측이 PostgreSQL 19 `tablesync` 요구 사항에 따라 SQL과 복제 명령을 혼합 라우팅합니다.

## 제한 사항

- 물리적 복제 명령(`BASE_BACKUP`, `UPLOAD_MANIFEST`)을 거부합니다.
- `REPLICA IDENTITY NOTHING`이 설정된 테이블에서 `DELETE`는 거부됩니다: `pgoutput`이 키 튜플을 제공할 수 없기 때문입니다.
- `prefer`는 먼저 TLS를 시도하며, 서버가 업그레이드를 거부할 경우에만 평문으로 회귀합니다. `allow`는 먼저 평문을 시도하며, 서버가 평문을 거부하면 TLS로 전환해 재시도합니다. 인증 실패 시에는 재시도하지 않습니다.
- 엔진과 백엔드는 분리되어 있습니다. TiKV 어댑터와 PostgreSQL 19 컨테이너의 엔드투엔드 테스트는 배포 및 통합 계층에 속합니다.
